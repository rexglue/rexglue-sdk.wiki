The `Runtime` class (`rex::Runtime`) is the central owner of the guest execution environment and its injected host translation layers. It initializes dependencies in a defined order, wires the contracts together, and provides typed access to each owned service.

The subsystem hierarchy, kernel object model, memory layout, and threading primitives originate from [Xenia](https://xenia.jp), reworked to remove JIT dependencies and support static linking of pre-compiled game code. See [[Home]] for the full comparison of execution models.

## Subsystem Diagram

```
Runtime
+-- Memory              - 4 GB guest virtual address space + physical memory
+-- ExportResolver      - Ordinal-to-name mapping + variable export registry
+-- FunctionDispatcher  - Guest-to-host function dispatch table
+-- VirtualFileSystem   - Guest path to host path mapping
+-- KernelState         - Xbox 360 kernel objects (threads, events, modules, ...)
+-- IGraphicsSystem*    - optional graphics translation implementation
+-- IAudioSystem*       - injected guest-audio translation endpoint
+-- IInputSystem*       - injected guest-input translation endpoint
```

Subsystems marked with `*` are selected or constructed through `RuntimeConfig`, then owned by `Runtime`. `ReXApp` supplies the standard [[SDL audio|Audio]] and [[SDL input|Input]] factories and may load a [[ReXGPU implementation|Graphics Translation Layer]]. Consumers may replace any factory, inject another `IGraphicsSystem`, or omit guest graphics entirely for [[Native Rendering]].

## Translation Boundaries

The runtime owns guest-visible semantics; it does not require a particular host library. The standard application scaffold composes three SDL translation layers around it:

- [[Windowing Layer]] translates the SDL event loop, native windows, DPI, and presentation surfaces;
- [[Audio]] translates guest channel layout and pacing into an SDL audio stream; and
- [[Input]] translates SDL controllers plus keyboard/mouse state into Xbox user/device semantics.

Graphics is a separate translation boundary because projects may choose generic Xenos emulation, an injected implementation, or title-specific hooks. Optional implementations are described in [[Vendored Plugins]]. This separation permits host integration to evolve without embedding SDL or a particular renderer into `KernelState` and guest execution.

## Initialization Sequence

`Runtime::Setup()` brings subsystems up in strict dependency order. Every later subsystem may allocate from earlier ones.

| Step | Action | Notes |
|------|--------|-------|
| 1 | Initialize SEH exception support | Platform-specific hardware exception handling |
| 2 | Initialize clock | Guest tick frequency: 50 MHz |
| 3 | Enable threading affinity | Host thread pinning configuration |
| 4 | Create [[Memory]] | Must be first; all other subsystems allocate from it |
| 5 | Create ExportResolver | Ordinal registry, populated later by kernel modules |
| 6 | Create FunctionDispatcher | Receives Memory + ExportResolver pointers |
| 7 | Create [[Virtual File System]] | Empty device list |
| 8 | Create [[Kernel State & Objects]] | Sets the global singleton; owns object table, processes |
| 9 | Initialize [[Input]] system | From injected `input_factory` |
| 10 | Load kernel modules | `RuntimeConfig::kernel_init` callback registers xboxkrnl/xam exports |
| 11 | Initialize [[Audio]] system | From injected `audio_factory`; receives FunctionDispatcher pointer |
| 12 | Setup VFS mounts | `game:`, `d:`, `update:`, NullDevice for cache partitions |
| 13 | Initialize the [[Graphics Translation Layer]] | Optional; skipped in `tool_mode` or native-rendering mode |
| 14 | Register recompiled function mappings | Extended `Setup(PPCImageInfo, ...)` overload only; populates the table from the `PPCFuncMapping` array (see [[Generated Code Structure]]) |

The base `Setup(RuntimeConfig)` performs steps 1–13. It publishes `Runtime::instance_` before subsystem construction so initialization callbacks can resolve the active runtime; any failed setup and orderly shutdown clear it. The extended `Setup(PPCImageInfo, RuntimeConfig)` then initializes the entrypoint module's guest-memory function table and registers every supplied `PPCFuncMapping`.

`Runtime::Shutdown()` uses a dependency-aware order: graphics, audio, input, kernel state, function dispatch, export resolution, VFS, and memory. This describes orderly teardown; the standard `ReXApp` window-close path deliberately terminates the process without invoking it. Natural guest completion does proceed through `ReXApp::OnDestroy()` and orderly runtime shutdown. See [[ReXApp#shutdown]].

## Guest Code Execution

All game code is pre-compiled to native C++ and linked at build time. There is no JIT, no code cache, and no instruction decoding at runtime. `FunctionDispatcher` is a thin dispatch layer that maps guest addresses to host function pointers.

Recompiled functions are native C++ functions with a standardized signature:

```cpp
void sub_XXXXXXXX(PPCContext& ctx, uint8_t* membase);
```

- `PPCContext` carries the full PPC register file (GPRs, FPRs, CR, LR, CTR, XER, vector registers).
- `membase` is the host base pointer for the 4 GB guest virtual address space.

Execution flow:

1. `KernelState::LaunchModule()` creates an `XThread` for the executable module's entry point.
2. The thread calls `FunctionDispatcher::Execute()`, which looks up the host function pointer in the dispatch table.
3. The looked-up function is called directly as a native C++ function call.
4. Before calling the entry point, the runtime sets up the guest stack: `r1` is adjusted by 64 + 112 bytes of padding, matching the Xbox 360 PPC ABI stack frame convention.
5. Indirect calls within recompiled code use `REX_CALL_INDIRECT_FUNC` / `REX_LOOKUP_FUNC` macros. An in-range target uses the caller module's guest-memory table directly; a cross-module or empty slot falls back to the globally bound dispatcher.

## FunctionDispatcher

`FunctionDispatcher` (`rex::runtime::FunctionDispatcher`) maps guest PPC addresses to host C++ function pointers. It is the runtime's only path from a guest address to executable code.

The entrypoint table is populated by the extended `Runtime::Setup(PPCImageInfo, ...)` overload from the `PPCFuncMappings[]` array in [[Generated Code Structure]]. Recompiled guest DLLs may register additional per-module tables later:

- `InitializeFunctionTable(code_base, code_size, image_base, image_size)` allocates the table in guest memory.
- `SetFunction(guest_addr, host_func)` registers a mapping.
- `GetFunction(guest_addr)` retrieves a host function pointer.
- `Execute(thread_state, address, args[], arg_count)` invokes a guest function from host code, setting up the stack frame and link register.
- `AllocateThunk(func, caller_address)` returns a guest address that calls a host function, used for dynamically resolved imports such as `XexGetProcedureAddress`. A zero caller selects the designated entrypoint pool; a non-zero caller must fall within a registered module.

The host-call convenience overload marshals the first eight integer arguments into `r3`–`r10`. Its present stack-argument path truncates later arguments to 32 bits and does not model floating-point stack arguments; callers requiring those ABI cases must marshal the `PPCContext` and guest stack explicitly.

See [[Memory]] for the table's placement in the guest address space.

## ExportResolver

`ExportResolver` (`rex::runtime::ExportResolver`) holds kernel module export metadata: ordinal-to-name mapping and variable export bindings.

- **Ordinal-to-name lookup**: maps kernel module ordinals to their export names, used during XEX import resolution and diagnostic logging.
- **Variable export management**: `SetVariableMapping(module_name, ordinal, value)` binds variable exports to guest memory addresses. This is how kernel globals that game code reads directly (e.g., `KeTimeStampBundle`) are exposed.
- **Export table registry**: each kernel module registers its export table via `RegisterTable(module_name, exports)`. The resolver maintains per-module tables indexed by ordinal and a name-sorted view for lookup.

Shim dispatch is no longer routed through the resolver - kernel imports are linked statically as `REX_EXPORT` / `REX_HOOK` definitions.

## Global Access

The Runtime is accessible as a singleton via `Runtime::instance()`. Recompiled code normally reaches services through `KernelState`.

Two kernel access forms have distinct semantics:

- `rex::system::kernel_state()` returns the active global kernel instance.
- `REX_KERNEL_STATE()` resolves through the `ThreadState` bound to the current thread and is intended for guest/kernel execution contexts.

Host lifecycle code that may run without a bound guest `ThreadState` should use the runtime or global accessor explicitly. See [[Kernel State & Objects]].

## Subsystem References

- [[Graphics Translation Layer]] and [[Native Rendering]]
- [[Windowing Layer]], [[Audio]], and [[Input]]
- [[Achievements]]
- [[Vendored Plugins]]
