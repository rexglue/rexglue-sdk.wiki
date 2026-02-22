The `Runtime` class (`rex::Runtime`) is the central owner of all subsystems in a recompiled application. It initializes them in dependency order, wires them together, and provides typed accessors to each.

The runtime is derived from [Xenia](https://xenia.jp)'s emulator core, substantially restructured for ahead-of-time recompilation. The subsystem hierarchy, kernel object model, memory layout, and threading primitives originate from Xenia's codebase but have been reworked to remove JIT dependencies, simplify the execution model, and support static linking of pre-compiled game code.

## Subsystem Diagram

```
Runtime
├── Memory              — 4 GB guest virtual address space + physical memory
├── ExportResolver      — Ordinal-to-name mapping + variable export registry (legacy)
├── Processor           — IRQL levels, function dispatch, module tracking (legacy)
├── VirtualFileSystem   — Guest path to host path mapping
├── KernelState         — Xbox 360 kernel objects (threads, events, modules, ...)
├── IGraphicsSystem*    — GPU backend (injected, in-flux)
├── IAudioSystem*       — Audio backend (injected, in-flux)
└── IInputSystem*       — Input backend (injected, in-flux)
```

Subsystems marked with `*` are injected via `RuntimeConfig` and are not owned by the SDK core library. Graphics, audio, and input backends are provided by the caller (typically [[ReXApp|ReXApp & Project Template]]), keeping the runtime decoupled from concrete implementations.

## Initialization Sequence

`Runtime::Setup()` brings subsystems up in strict dependency order. Every later subsystem may allocate from earlier ones.

| Step | Action | Notes |
|------|--------|-------|
| 1 | Initialize SEH exception support | Platform-specific hardware exception handling |
| 2 | Initialize clock | Guest tick frequency: 50 MHz |
| 3 | Enable threading affinity | Host thread pinning configuration |
| 4 | Create [[Memory]] | Must be first; all other subsystems allocate from it |
| 5 | Create ExportResolver | Ordinal registry, populated later by kernel modules |
| 6 | Create Processor | Receives Memory + ExportResolver pointers |
| 7 | Create [[Virtual File System]] | Empty device list |
| 8 | Create [[Kernel State & Objects]] | Sets the global singleton; owns object table, processes |
| 9 | Initialize Input system | From injected `input_factory` |
| 10 | Load kernel modules | `RuntimeConfig::kernel_init` callback registers xboxkrnl/xam exports |
| 11 | Initialize Audio system | From injected `audio_factory`; receives Processor pointer |
| 12 | Setup VFS mounts | `game:`, `d:`, `update:`, NullDevice for cache partitions |
| 13 | Initialize Graphics system | Skipped in `tool_mode` |
| 14 | Register recompiled function mappings | Populates function dispatch table from `PPCFuncMapping` array (see [[Generated Code Structure]]) |

The extended `Setup()` overload additionally calls `Processor::InitializeFunctionTable()` to set up the guest-address-to-host-function dispatch table, then iterates the provided `PPCFuncMapping` array to register every recompiled function. After that, it sets `Runtime::instance_` for global access by recompiled code.

Shutdown runs in reverse order.

## Guest Code Execution

The Runtime shares structural DNA with [Xenia](https://xenia.jp)'s runtime: the same subsystem hierarchy (Memory, Processor, KernelState, VFS), the same `PPCContext` register model, and the same kernel object types. The fundamental difference is the execution model. Xenia's `Processor` owns a JIT backend that translates PPC instructions at runtime. ReXGlue's `Processor` is a thin dispatch layer; all game code is pre-compiled to native C++ and linked at build time. There is no JIT, no code cache, and no instruction decoding at runtime.

Recompiled functions are native C++ functions with a standardized signature:

```cpp
void sub_XXXXXXXX(PPCContext& ctx, uint8_t* membase);
```

- `PPCContext` carries the full PPC register file (GPRs, FPRs, CR, LR, CTR, XER, vector registers).
- `membase` is the host base pointer for the 4 GB guest virtual address space.

Execution flow:

1. `KernelState::LaunchModule()` creates an `XThread` for the executable module's entry point.
2. The thread calls `Processor::Execute(address)`, which looks up the host function pointer in the dispatch table.
3. The looked-up function is called directly as a native C++ function call.
4. Before calling the entry point, the runtime sets up the guest stack: `r1` is adjusted by 64 + 112 bytes of padding, matching the Xbox 360 PPC ABI stack frame convention.
5. Indirect calls within recompiled code use `PPC_CALL_INDIRECT_FUNC` / `PPC_LOOKUP_FUNC` macros that index the same dispatch table at runtime.

## Processor

> [!NOTE]
> `Processor` is largely non-functional legacy infrastructure carried over from Xenia's JIT-based architecture. In Xenia, the Processor owns the JIT backend, code cache, and per-thread execution contexts. In ReXGlue, the only meaningful functionality is the function dispatch table. The IRQL functions, module tracking, and remaining surface area are stubs or no-ops. These responsibilities are candidates for removal or redistribution in future releases.

The `Processor` class (`rex::runtime::Processor`) manages function dispatch, module tracking, and nominally models interrupt synchronization.

### Module Tracking

`Processor::AddModule()` / `GetModule()` / `GetModules()` track loaded `Module` instances (XEX modules, kernel modules). This is separate from [[KernelState|Kernel State & Objects]]'s object-level module tracking; the Processor tracks modules for export resolution and code dispatch purposes.

### Function Dispatch

The function table maps guest addresses to host function pointers:

- `InitializeFunctionTable(code_base, code_size, image_base, image_size)` allocates the table.
- `SetFunction(guest_addr, host_func)` registers a mapping.
- `GetFunction(guest_addr)` retrieves it.
- `AllocateThunk(func)` creates runtime thunks for dynamically resolved functions (e.g., `XexGetProcedureAddress`).

See [[Memory]] for the table's placement in the guest address space.

## ExportResolver

> [!NOTE]
> `ExportResolver` is legacy infrastructure scheduled for simplification. It currently serves as an ordinal manager and variable export registry. It previously handled shim dispatch, but that role has been removed.

The `ExportResolver` class (`rex::runtime::ExportResolver`) manages kernel module export metadata: ordinal-to-name mapping and variable export bindings.

### What It Does Now

- **Ordinal-to-name lookup**: Maps kernel module ordinals to their export names. Used during import resolution (when loading a XEX, each import ordinal is resolved to a named export) and for diagnostic logging.
- **Variable export management**: `SetVariableMapping(module_name, ordinal, value)` binds variable exports to guest memory addresses. This is how kernel globals that game code reads directly (e.g., `KeTimeStampBundle`) are exposed.
- **Export table registry**: Each kernel module registers its export table via `RegisterTable(module_name, exports)`. The resolver maintains per-module tables indexed by ordinal and name-sorted views for lookup.


> [!NOTE]
> The Runtime is currently a singleton accessed via `Runtime::instance()`. Planned decoupling (v0.5 to v0.8) will remove singleton dependencies, decouple the kernel from the graphics subsystem, and introduce per-subsystem locking to replace the current global mutex.
