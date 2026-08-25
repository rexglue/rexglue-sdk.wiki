Native rendering replaces a title's guest graphics path with host API work specialized for that title. It is distinct from generic Xenos emulation: the renderer implements the observable behavior required by the recompiled application rather than consuming an arbitrary Xbox 360 command stream.

## Architectural Boundary

A native-rendering application configures detached graphics in `OnPreSetup`:

```cpp
void MyApp::OnPreSetup(rex::RuntimeConfig& config) {
  config.graphics = nullptr;
  config.gpu_plugin.clear();
}
```

`Runtime::Setup()` consequently omits `IGraphicsSystem::SetupGuestGpu`. The application creates its host device separately and uses [[Function Overrides]] to replace the guest rendering entry points.

## Typical Data Flow

```text
title D3D call
    -> REX_HOOK replacement
    -> mapped guest resource and state decoding
    -> Xenos-to-host enum/format translation
    -> native resource, pipeline, or draw command
    -> application-owned composition and presentation
    -> optional SDK ImGui overlay draw
```

This is high-level emulation at the title API boundary. It may still consume Xenos fetch constants, shader microcode, tiling rules, or render-state values, but it need not reproduce the complete command processor.

## Required Components

A practical native renderer normally supplies:

- guest D3D structure layouts using `rex::be<T>` and `rex::MappedPtr<T>`;
- hooks for device, resource, shader, state, draw, resolve, and presentation calls;
- guest-resource lifetime and reference-count tracking;
- Xenos-to-host format, sampler, blend, depth/stencil, and primitive conversion;
- shader translation or ahead-of-time shader recompilation;
- texture detiling, endian conversion, upload, invalidation, and mirroring;
- swap-chain resize, synchronization, presentation, and device-loss handling;
- a detached `ImmediateDrawer` if SDK overlays are retained.

The shared hardware definitions in `<rex/graphics/xenos.h>` and the texture conversion helpers remain useful even when `rexgpu-xenos` is absent. See [[Xenos Helpers]].

## Hook Selection

Typed `REX_HOOK` replacements are appropriate when the normal recompiled calling convention describes the target function. `REX_HOOK_RAW` is required when the hook must inspect or preserve the inherited `PPCContext` or manually control guest-stack behavior. A typed `REX_IMPORT` call may either receive that context and `base` explicitly or use its auto-isolating overload. The latter obtains the current `ThreadState`, copies the essential context, and reserves a `0x70`-byte guest frame. It consequently requires a host thread already bound to a live guest `ThreadState`; an arbitrary UI or background thread must marshal through an appropriate guest-bound path or invoke `FunctionDispatcher` with an explicit guest thread.

Title-specific stubs should be used only when the omitted operation has no observable effect for that title. A native renderer should log or fail cleanly for unsupported formats and states rather than silently inventing incompatible behavior.

## Detached Overlay Integration

`ReXApp::OnCreateImmediateDrawer()` connects SDK ImGui to an application-owned renderer. The implementation must:

1. derive an `ImmediateDrawer` that creates textures and emits draw batches;
2. return `nullptr` from texture creation until the host device exists;
3. provide a renderer-specific `AppUIDrawContext` for each overlay frame;
4. marshal drawing to the correct UI or render thread;
5. draw after game-frame composition and before transitioning the back buffer to present;
6. destroy overlay textures before the device is released.

The application remains responsible for screenshot placement, overlay inclusion policy, present pacing, and minimized or occluded windows.

<!-- ## ReBlue as a Reference Implementation (Lets dig into this)

ReBlue demonstrates this model with a Plume renderer targeting D3D12 on Windows and Vulkan elsewhere. It:

- clears `RuntimeConfig::graphics`;
- hooks Blue Dragon's D3D entry points;
- translates the title's Xenos-facing state directly into Plume objects;
- recompiles title shaders through XenosRecomp-derived tooling;
- mirrors guest textures and maintains native resource heaps;
- owns EDRAM-like surface aliasing, resolves, presentation, and device loss;
- supplies a Plume-backed `ImmediateDrawer` for SDK overlays.

This design is intentionally title-specific. It is an advanced integration model alongside—not an extension of—the generic [[Xenos translation plugin|Graphics Translation Layer]].

## Correctness and Shutdown

Native rendering crosses guest threads, a host render device, and the SDL UI thread. A bespoke host that promises graceful release must define an explicit shutdown order:

1. reject or defer the user close request;
2. stop new guest rendering work;
3. terminate and join guest execution;
4. drain queued UI/render callbacks;
5. release ImGui and other overlay resources;
6. idle and destroy the host device;
7. allow the SDL window to close.

Destroying the window or device while a guest thread is blocked on a synchronous UI draw creates a deadlock or use-after-free. Close-veto and UI-thread dispatch facilities are described in [[Windowing Layer]].

The stock `ReXApp` window-close path skips this sequence entirely and hard-exits (see [[ReXApp#shutdown]]), so a native-rendering application must choose explicitly between the OS-reclaimed hard exit and its own fully synchronized teardown.
