`KernelState` implements the Xbox 360 kernel's object model, process structure, and threading semantics. It manages all kernel objects and provides the syscall-level API that recompiled game code depends on. It never interprets PowerPC instructions: executable addresses are resolved through `FunctionDispatcher` into precompiled host functions.

## Code vs Data Loading

The XEX binary is loaded at runtime, but only for its **data layout**: initialized globals, heap structures, TLS templates, and import tables. Code execution is handled entirely by the pre-built function tables that map guest addresses to native C++ function pointers. The kernel never sees PPC instructions; it provides the runtime environment that pre-compiled native code expects: guest memory layout, thread scheduling, object handles, and syscall implementations.

Practical consequences:

- **Function dispatch** is a set of static per-module tables, not a JIT cache lookup.
- **Module loading** maps XEX data sections; code sections are already compiled into the host binary (or a recompiled DLL library).
- **Kernel shims** are linked statically. The ExportResolver is just an ordinal registry.
- **Unimplemented imports** are reported at codegen time as unresolved calls, not at runtime when hit.

See [[Runtime Architecture Overview]] for the full initialization sequence, [[Memory]] for the function table layout, and [[Home]] for the broader Xenia comparison.

## KernelState Overview

`KernelState` (`rex::system::KernelState`, `<rex/system/kernel_state.h>`) is a global singleton set at construction. It is created during the [[Runtime::Setup()|Runtime Architecture Overview]] initialization sequence, after memory, export resolution, function dispatch, and VFS exist, and holds non-owning pointers to those services.

**Owns:**
- Object table (handles to all kernel objects) and thread registry
- Three `X_KPROCESS` structures (idle, system, title)
- Built-in kernel modules and loaded user modules, including dynamically loaded recompiled-DLL registrations
- Notification listeners and title-termination registrations
- Deferred overlapped-completion work (async I/O results)
- App manager, content manager, user profile
- The live `AchievementManager` and parsed title XDBF (see [[Achievements]])

**Accessors:**

| Accessor | Returns |
|----------|---------|
| `memory()` | `Memory*` (see [[Memory]]) |
| `function_dispatcher()` | `FunctionDispatcher*` (see [[Runtime Architecture Overview]]) |
| `file_system()` | `VirtualFileSystem*` (see [[Virtual File System]]) |
| `object_table()` | `ObjectTable*`: handle-to-object mapping |
| `app_manager()` | `AppManager*`: XAM application management |
| `content_manager()` | `ContentManager*`: content/DLC enumeration |
| `user_profile()` | `UserProfile*`: signed-in user data |
| `achievements()` | `AchievementManager*` (see [[Achievements]]) |

### Two Access Models

| Access | Resolution | Valid Context |
|--------|-----------|---------------|
| `rex::system::kernel_state()` | Process-global active instance | Host lifecycle, UI, renderer, and ordinary service code after runtime setup |
| `REX_KERNEL_STATE()` | Via the current thread's bound `ThreadState` | Guest execution and kernel-export entry functions |

`REX_KERNEL_MEMORY()`, `REX_KERNEL_OBJECTS()`, and `REX_KERNEL_FS()` derive from `REX_KERNEL_STATE()` and likewise require `ThreadState::Bind()` on the current host thread. UI callbacks and unrelated host workers should use the global accessor (or an explicit `Runtime*`) instead. Both paths return null outside the initialized lifetime, and title accessors like `title_id()` / `title_xdbf()` additionally require an executable module to be installed.

## Process Model

The kernel maintains three `X_KPROCESS` structures, matching the Xbox 360's process architecture:

| Process | Type Constant | Purpose | Notes |
|---------|---------------|---------|-------|
| Idle | `X_PROCTYPE_IDLE` (0) | System background | Quantum: 127 |
| Title | `X_PROCTYPE_USER` (1) | User-loaded game modules | Quantum 60; stack and TLS updated from the XEX header |
| System | `X_PROCTYPE_SYSTEM` (2) | Kernel modules | Quantum 60; 32 TLS slots reserved |

Each `X_KPROCESS` is a layout-checked 0x60-byte guest structure (big-endian fields via `rex::be<T>`) containing:

- `thread_list_spinlock` + `thread_list`: linked list of threads in this process
- `quantum`: scheduling time quantum
- `tls_static_data_address`, `tls_data_size`, `tls_raw_data_size`: thread-local storage layout
- `tls_slot_bitmap[8]`: 256 max TLS slots, tracked as a bit array
- `process_type`: identifies which process this is
- `is_terminating`: set during title termination

All three processes are allocated in guest memory as part of `KernelGuestGlobals`, which also holds the kernel's object type descriptors, global spinlocks, and compatibility globals referenced by Xbox kernel exports. The title process is initialized before XEX loading so early guest-facing workers can link threads into it; `SetExecutableModule()` then updates the existing process in place (stack size, TLS template and bitmap, `XexExecutableModuleHandle`, `ExLoadedImageName`) rather than reinitializing its list heads.

TLS slot allocation is per-process: `AllocateTLS()` / `FreeTLS()` manage the process's `tls_slot_bitmap` under a guest spinlock. Allocation resolves the process through the current guest thread, so it is not a host-thread utility.

## Kernel Object Model

All kernel objects derive from `XObject` with a type tag and are tracked in the `ObjectTable`. Handles are four-byte-spaced `uint32_t` values with a base offset of `0xF8000000`. The table also maintains case-insensitive name-to-handle mappings and validates the requested type during typed lookup.

Two reference-count systems coexist:

1. `object_ref<T>` manages the object's host pointer-reference count (retain/release).
2. `ObjectTable` entries manage guest **handle** reference counts. Duplicating a handle creates another slot; releasing a handle's last reference removes the slot and drops the table's pointer reference.

### Object Types

| Object | Class | Description |
|--------|-------|-------------|
| Thread | `XThread` | Host thread wrapper carrying a `PPCContext`. Maintains a guest `X_KTHREAD` structure in kernel memory. Supports waiting on events, mutants, and semaphores. |
| Event | `XEvent` | Manual-reset or auto-reset event. Signal state stored in the dispatch header. |
| Semaphore | `XSemaphore` | Counting semaphore with limit count and current count. |
| Mutant | `XMutant` | Recursive mutex with owner thread tracking. Maps to Xbox 360 `KMUTANT`. |
| Timer | `XTimer` | Waitable timer with optional APC delivery. |
| IoCompletion | `XIOCompletion` | Completion-port object for async I/O. |
| Module | `XModule` | Abstract base. `KernelModule` for built-in kernel exports, `UserModule` for loaded XEX images. |
| File | `XFile` | [[Virtual File System]] file reference with synchronous and async I/O, including completion port support. |

Further object types cover sockets, enumerators, sessions, symbolic links, and notify listeners. `XHostThread` wraps host-only worker threads in the same object model.

### Dispatch Header

Waitable objects share a common 0x10-byte `X_DISPATCH_HEADER` at the start of their guest-memory structure:

- Object type identifier
- Signal state (signaled / not signaled)
- Wait list head (linked list of waiting threads)

This matches the Xbox 360 kernel's `DISPATCHER_HEADER` layout and enables the multi-object wait implementation (`WaitForMultipleObjects` semantics).

The kernel-wide critical region protects registries and module collections; some components, including `ObjectTable`, also synchronize their own tables. Object-table snapshots retain objects during iteration, so removing an entry doesn't invalidate a traversal. Use the public operations rather than caching container pointers or assuming a compound sequence is atomic.

## Thread Management

| Function | Purpose |
|----------|---------|
| `RegisterThread(XThread*)` | Add thread to the kernel's thread registry |
| `UnregisterThread(XThread*)` | Remove thread from registry |
| `GetThreadByID(uint32_t)` | Look up thread by its guest thread ID |
| `OnThreadExecute(XThread*)` | Lifecycle hook called when thread begins execution |
| `OnThreadExit(XThread*)` | Lifecycle hook called when thread exits |

Each `XThread` owns a `PPCContext` with the full PPC register state, a guest `X_KTHREAD` structure, a `ThreadState` bound while guest code executes, and guest stack, TLS, APC, wait, priority, and affinity state. When a thread executes, the target guest address is resolved through the function table to a native C++ function pointer and called directly, passing the `PPCContext` by reference and the [[guest memory|Memory]] base pointer. There is no interpretation or JIT compilation.

Host-to-guest calls go through `FunctionDispatcher::Execute`, `ExecuteInterrupt`, or `ExecuteTrap`. The dispatcher binds the supplied thread state, sets up argument registers and the ABI stack frame, and invokes the resolved function. Trap execution saves and restores the full register file for APC-like delivery.

`Runtime::PrepareModuleLaunch()` creates the executable's main `XThread` suspended, so [[ReXApp]] can instrument it before `Resume()`. `LaunchModule()` is the convenience form that resumes immediately.

## Function Dispatch

The function tables map guest PPC addresses to host C++ function pointers. Each entry stores a `PPCFunc*`, a native function with the signature:

```cpp
void(PPCContext& ctx, uint8_t* base)
```

The mapping exists in two forms for different access patterns:

| Form | Storage | Used By |
|------|---------|---------|
| C++ `unordered_map` | `FunctionDispatcher::function_table_` | `FunctionDispatcher::Execute()`, `GetFunction()` |
| Guest memory array | `image_base + image_size`, per module | Indirect calls from recompiled code (`REX_CALL_INDIRECT_FUNC`) |

Each guest-memory table stores host function pointers indexed by `(guest_addr - code_base) * 2`, enabling recompiled code to resolve indirect calls (vtable dispatch, function pointers) without leaving native execution. See [[Memory]] for the table's placement in the guest address space.

Dispatch is **per-module**. The entrypoint's mappings are registered from `PPCImageInfo` during `Runtime::Setup()` (see [[Generated Code Structure]]). Recompiled guest **DLLs** get their own tables later: the kernel loads the recompiled host shared library, resolves its `ReXModule_Register` / `ReXModule_GetImageInfo` exports, validates the image layout against the guest XEX, and registers a second table. Overlapping code/table ranges are rejected. A 64 KiB guest-address range after each module's code serves dynamically allocated import thunks (`XexGetProcedureAddress`); logical DLL unload clears mappings but defers unloading the host library until kernel teardown, so a straggling guest thread can't return into unmapped pages.

## Module Loading

In ReXGlue, "module loading" sets up the guest memory environment. It does not load code for execution - the recompiled C++ functions are already linked into the host binary (or a recompiled DLL library).

The loading pipeline:

1. **`LoadUserModule(path)`**: Resolves the guest path through the [[VFS|Virtual File System]], parses the XEX, and maps its **data sections** into [[guest memory|Memory]] (initialized globals, heap structures, embedded resources). Resolves import ordinals against registered kernel modules via [[ExportResolver|Runtime Architecture Overview]]. Code sections may stay mapped for data-level compatibility (read-only), but execution always goes through the pre-built function tables. For DLL modules, the recompiled host library is bound here, and guest `DllMain(DLL_PROCESS_ATTACH)` runs when a guest thread context is available; attach failure rolls the load back.

2. **`SetExecutableModule(module)`**: Designates the main game module. Updates kernel globals with the module's stack size and TLS layout from the XEX header. Sets up `XexExecutableModuleHandle` and `ExLoadedImageName` for kernel export variables. Also triggers title metadata setup - XDBF parsing and the [[achievement catalog|Achievements]].

3. **`PrepareModuleLaunch(module)` / `LaunchModule(module)`**: Creates an `XThread` targeting the module's XEX entry point address (suspended or immediately resumed). The entry point resolves through the function table to its pre-compiled native C++ function.

Kernel modules (`xboxkrnl.exe`, `xam.xex`) are loaded via `LoadKernelModule<T>()`, which constructs the module and registers its export table with the `ExportResolver`. These provide the syscall implementations that recompiled code calls into.

## DPC System and Async Completion

Two related but separate mechanisms live here:

- **Deferred completion queue**: a host work queue serviced by a background `XHostThread` (started once the executable module is selected). It handles `CompleteOverlapped` / `CompleteOverlappedDeferred` for async I/O: filling result fields, signaling events, and running APC completion routines. See [[Virtual File System]] for how file I/O uses this path.
- **Guest DPC list**: `dpc_list_` stores queued guest `XDPC` entries from `KeInsertQueueDpc`, but actual DPC dispatch is not currently implemented - the completion worker does not drain this list. IRQL is modeled (`BeginDPCImpersonation` adjusts the guest PCR's IRQL and `dpc_active` state) but not enforced; there is no preemption boundary between IRQL levels in the host runtime.

## Title Metadata and Achievements

When the executable module becomes active, `KernelState` parses its XDBF with the configured language, builds the achievement catalog, layers `achievements.toml` overrides, and restores unlock state from `<user_data_root>/achievements/<title-id>.toml`. `achievements()` returns the authoritative manager; ordinary hook code can use the null-safe helpers in `<rex/system/achievements.h>` instead. See [[Achievements]].

## Title Termination

`TerminateTitle()` is **cooperative**, not forceful:

1. Publish the terminating flag (observed by kernel wait primitives).
2. Signal events and semaphores, release mutants where a guest context exists, cancel timers, and wake alertable waits.
3. Wait up to 200 ms for guest threads to exit on their own.
4. Unregister remaining guest threads without force-killing their host threads.
5. Self-terminate without returning if called from a guest thread.

Force-killing is avoided because terminating a host thread that owns a native lock can deadlock teardown - which means stragglers may remain alive. That's why [[ReXApp]]'s window-close path calls `TerminateTitle`, flushes logging, and hard-exits the process, leaving reclamation to the OS. Note that `TerminateTitle()` currently does not run registered title-termination notification routines or unload user modules; module unloading happens in orderly `KernelState` destruction, which the hard-exit path bypasses. A custom host that needs graceful in-process restart has to handle this itself. See [[ReXApp#shutdown]].

## Save and Restore

`KernelState::Save` serializes the object table, then guest threads (first, since saving them can touch guest-visible state), then other non-host objects. Host-only objects are omitted and reconstructed by the host. This is a partial component serializer, not a full checkpoint facility: restore handlers currently exist for events, files, modules, mutants, notification listeners, semaphores, symbolic links, and threads - not for enumerators, I/O-completion objects, sessions, sockets, or timers. Guest memory is serialized separately by [[Memory]], and achievement unlocks live in their own TOML store.
