ReXGlue treats graphics as a translation boundary between Xbox 360-visible behavior and a host rendering implementation. The runtime defines the ownership, lifecycle, presentation, and plugin contracts; a project selects the degree of translation appropriate to the title.

This distinction is fundamental. ReXGlue does not require every application to reproduce the complete Xenos command processor. A project may use the vendored generic implementation, inject another graphics system, or translate a title's rendering interface directly through hooks.

## Translation Models

| Model | `RuntimeConfig` | Translation boundary | Presentation owner |
|---|---|---|---|
| ReXGPU Xenos plugin | `gpu_plugin = "xenos"` | Generic guest GPU and command-stream emulation | SDK `Presenter` |
| Injected graphics system | `graphics = std::make_unique<MyGraphicsSystem>()` | Consumer-defined `IGraphicsSystem` | Consumer or SDK presenter objects |
| Native rendering | `graphics = nullptr`, empty `gpu_plugin` | Title API hooks translate directly to host graphics work | Application-owned swap chain and present loop |

`ReXApp::OnPreSetup(RuntimeConfig&)` is the selection point. `ReXApp` supplies standard host services before invoking the hook, allowing the consumer to replace the graphics policy without replacing the runtime.

```text
guest graphics behavior
    -> generic Xenos command translation
       or title-specific function hooks
    -> host resources, pipelines, and command submission
    -> SDK presenter or application-owned presentation
    -> optional ImmediateDrawer overlay translation
```

## `IGraphicsSystem`

`IGraphicsSystem` (`<rex/system/interfaces/graphics.h>`) is the graphics translation contract owned by `Runtime`.

| Method | Responsibility |
|---|---|
| `SetupPresentation(app_context)` | Create host facilities requiring the window system. May run before `Runtime` exists. |
| `SetupGuestGpu(dispatcher, kernel_state)` | Install guest MMIO, command processing, interrupts, and other GPU-facing services. |
| `has_presentation()` | Report whether presentation facilities exist. |
| `Shutdown()` | Stop graphics workers and release translated state. |

Optional capabilities expose a `GraphicsProvider`, `Presenter`, guest ring-buffer services, and persistent shader storage. Their defaults are null or no-op, allowing a specialized translation layer to implement only the facilities it owns.

When presentation is required, `SetupPresentation` must precede `SetupGuestGpu`. Some backends choose surface support during physical-device creation and cannot promote an already-created headless device into a presentable one.

## SDK Presentation Translation

When `graphics->presenter()` and `graphics->provider()` are available, `ReXApp`:

1. obtains an `ImmediateDrawer` from the graphics provider;
2. connects the drawer to the presenter;
3. creates the SDK ImGui drawer and overlays; and
4. attaches the presenter to the SDL windowing translation layer.

The presenter translates guest output into host composition, scaling, presentation effects, overlay batches, and present cadence. Native surface acquisition is described in [[Windowing Layer]].

## Native Translation

If both `RuntimeConfig::graphics` and `gpu_plugin` are empty, `ReXApp` enters detached mode. The application translates the title's rendering calls through [[Function Overrides]] and may return an `ImmediateDrawer` from `OnCreateImmediateDrawer()` when SDK overlays are desired.

In this mode the application owns device creation, swap-chain resources, synchronization, resize, presentation, and device-loss recovery. The drawer is presenter-less, and every UI frame must provide an `AppUIDrawContext` carrying the renderer-specific command context and target. See [[Native Rendering]] for the complete contract.

## ReXGPU Plugin Contract

ReXGPU packages an `IGraphicsSystem` translation implementation as a runtime-loaded shared library. The current SDK provides `rexgpu-xenos`, a vendored generic Xenos-emulation plugin. The public ABI is declared by `<rex/system/gpu_plugin.h>`.

```cpp
inline constexpr uint32_t kGpuPluginAbiVersion = 1;

struct GpuCreateInfo {
  uint32_t struct_size;
  const char* backend; // "d3d12", "vulkan", or "any"
};
```

Every ReXGPU plugin exports these unmangled symbols:

```cpp
extern "C" uint32_t rex_gpu_abi_version();

extern "C" rex::system::IGraphicsSystem* rex_gpu_create(
    uint32_t abi_version,
    const rex::system::GpuCreateInfo* info);
```

The host rejects the plugin when the library is absent, either symbol is missing, the ABI version differs, or the factory returns `nullptr`. `struct_size` permits compatible extension of `GpuCreateInfo`; an incompatible change to that structure or `IGraphicsSystem` requires incrementing `kGpuPluginAbiVersion`.

### Binary Names

Plugins are discovered beside the executable. Their postfix follows the SDK build configuration:

| Platform | Release | Debug | RelWithDebInfo |
|---|---|---|---|
| Windows | `rexgpu-NAME.dll` | `rexgpu-NAMEd.dll` | `rexgpu-NAMErd.dll` |
| Linux | `librexgpu-NAME.so` | `librexgpu-NAMEd.so` | `librexgpu-NAMErd.so` |
| macOS\* | `librexgpu-NAME.dylib` | `librexgpu-NAMEd.dylib` | `librexgpu-NAMErd.dylib` |

> [!CAUTION]
> **macOS**\* — ReXGPU rendering is experimental on both Apple Silicon and Intel/x86_64 Macs. The Xenos plugin reaches Metal through Vulkan and MoltenVK; successful construction is not a guarantee of acceptable compatibility, correctness, performance, or presentation fidelity on either architecture.

`LoadGpuPlugin("xenos")` resolves the configuration-appropriate `rexgpu-xenos` binary from that directory.

### Loading and Lifetime

`LoadGpuPlugin(name, backend)`:

1. constructs the platform/configuration-specific filename;
2. loads it with immediate symbol resolution;
3. resolves and validates the ABI functions;
4. invokes the factory with the requested backend;
5. retains the dynamic-library handle for the process lifetime; and
6. returns the graphics object as `std::unique_ptr<IGraphicsSystem>`.

Plugins are intentionally not unloaded. Guest workers may retain return addresses in plugin code during late shutdown, so releasing the library would invalidate executable pages.

### CMake Staging

Generated projects request a ReXGPU implementation through:

```cmake
rexglue_setup_target(my_game GPU_PLUGINS xenos)
```

An in-tree `rexgpu-NAME` target or installed `rex::gpu-NAME` target is accepted. The selected library is built and copied beside the executable because runtime-loaded plugins are not staged through an ordinary linker dependency.

### Compatibility Boundary

Only symbol discovery is a C ABI. The object returned by `rex_gpu_create` uses the C++ `IGraphicsSystem` virtual interface and is destroyed by the host. A plugin must therefore match the host's:

- ReXGlue API and ReXGPU ABI versions;
- target architecture and build configuration;
- C++ ABI, compiler, and standard library; and
- allocator and runtime-library model.

The contract currently has no separate destroy export, semantic-version range, capability-query table, or backward-compatible function table. The exact ReXGPU ABI version is authoritative.

## Configuration Surface

`<rex/ui/flags.h>` declares window, presenter, D3D12, and Vulkan CVars. These values configure the SDK presentation translation layer; despite the filename, they are CVar declarations rather than a C++ bit-flag taxonomy.

A native renderer may reuse these settings, translate them into application policy, or expose an independent configuration surface. Backend capability requirements must distinguish correctness from preference, especially when Vulkan is translated through MoltenVK.

## Failure and Ownership Policy

When `ReXApp` receives a non-empty `gpu_plugin`, load failure is fatal; it does not silently continue without graphics. Detached rendering must clear both `RuntimeConfig::graphics` and `gpu_plugin` so a user-provided plugin CVar cannot re-enable the generic path after `OnPreSetup`.

`Runtime` owns an injected or plugin-created `IGraphicsSystem` and shuts it down before kernel and memory services. A detached renderer remains application-owned and must coordinate guest workers, overlay textures, device idling, and window destruction explicitly.

The project direction favors a smaller, explicit, title-appropriate translation boundary and stronger hooking facilities over expanding the vendored Xenos emulator indiscriminately. See [[Vendored Plugins]] for the maintenance policy and [[Xenos Helpers]] for reusable hardware definitions that remain valuable outside the plugin.
