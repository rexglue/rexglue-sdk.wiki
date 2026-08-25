The `rexglue codegen` command produces a self-contained directory of C++ sources, declaration surfaces, dependency metadata, and build integration for each selected binary. See [[Codegen Pipeline Overview]] for the analysis that precedes emission.

## Output Directory Layout

Files are written to the binary's `out_directory_path` from the [[project manifest|rexglue CLI Configuration File]]. The manifest injects `[project].name` as the naming prefix. The writer removes recognized stale generated outputs while leaving unrelated consumer files intact.

```
output_dir/
  {project}_pch.h             # Stable configuration, PPC helpers, and function macros
  {project}_funcs.h           # Complete guest-function declaration surface
  {project}_funcs.N.h         # Minimal declarations required by partition N
  {project}_init.h            # Consumer-facing aggregate header
  {project}_init.cpp          # PPCImageInfo and PPCFuncMappings[]
  {project}_register.cpp      # Entrypoint or DLL registration exports
  {project}_recomp.N.cpp      # Partitioned recompiled function bodies
  sources.cmake               # Generated source list
  codegen.partition.json      # Stable size-based partition assignment
  codegen.stamp               # Per-binary input fingerprint and output inventory
```

The partitioner targets the `max_file_size_bytes` CVar and preserves prior assignments where practical, reducing gratuitous translation-unit churn. At the entrypoint output directory, project-level codegen also writes `codegen.d` and `codegen.build.stamp`; a multi-module manifest additionally emits `module_registry.cpp` and `dll_targets.cmake`.

## Generated headers

`{project}_pch.h` contains image constants, code-generation policy defines, common SDK dependencies, memory/dispatch helpers, and the function-definition macros. `{project}_funcs.h` declares the complete symbol surface. `{project}_init.h` aggregates those two headers for consumer code; each recompilation partition includes a smaller `{project}_funcs.N.h` so unrelated symbol renames do not invalidate the precompiled header.

Abridged `{project}_pch.h` content:

```cpp
#pragma once
#define REX_IMAGE_BASE 0x82000000ull
#define REX_IMAGE_SIZE 0x1A00000ull
#define REX_CODE_BASE  0x82020000ull
#define REX_CODE_SIZE  0x190E000ull
#define REXCRT_HEAP 1  // 1 if [rexcrt] contains heap functions, 0 otherwise

#include <rex/ppc.h>
#include <rex/image_info.h>

extern const rex::PPCImageInfo PPCImageConfig;
extern PPCFuncMapping PPCFuncMappings[];

// Macros used by every recompiled function below
#define DECLARE_REX_FUNC(name) \
  REX_EXTERN(name);            \
  REX_EXTERN(__imp__##name)

#define DEFINE_REX_FUNC(name)                                  \
  __attribute__((alias("__imp__" #name))) REX_WEAK_FUNC(name); \
  REX_EXTERN(__imp__##name)

```

`DECLARE_REX_FUNC(name)` declares the public symbol and its `__imp__`-prefixed generated implementation. Functions mapped through `[rexcrt]` use the `rexcrt_` prefix and resolve to SDK-native hooks rather than emitted guest bodies.

### Register locality flags

`#define` flags are emitted for each register locality option enabled in the [[TOML config|rexglue CLI Configuration File]]:

| Define | Corresponding Config Flag |
|---|---|
| `REX_CONFIG_SKIP_LR` | `skip_lr` |
| `REX_CONFIG_CTR_AS_LOCAL` | `ctr_as_local` |
| `REX_CONFIG_XER_AS_LOCAL` | `xer_as_local` |
| `REX_CONFIG_RESERVED_AS_LOCAL` | `reserved_as_local` |
| `REX_CONFIG_SKIP_MSR` | `skip_msr` |
| `REX_CONFIG_CR_AS_LOCAL` | `cr_as_local` |
| `REX_CONFIG_NON_ARGUMENT_AS_LOCAL` | `non_argument_as_local` |
| `REX_CONFIG_NON_VOLATILE_AS_LOCAL` | `non_volatile_as_local` |

## `{project}_init.cpp`

Defines `PPCImageConfig` (passed to the SDK runtime to establish the [[guest memory layout|Memory]] and function table) and `PPCFuncMappings[]` (the guest-to-host address table consumed by [[FunctionDispatcher|Runtime Architecture Overview]] during the extended `Runtime::Setup(PPCImageInfo, ...)` overload):

```cpp
#include "{project}_init.h"

const rex::PPCImageInfo PPCImageConfig = {
    .code_base = REX_CODE_BASE,
    .code_size = REX_CODE_SIZE,
    .image_base = REX_IMAGE_BASE,
    .image_size = REX_IMAGE_SIZE,
    .func_mappings = PPCFuncMappings,
    .rexcrt_heap = REXCRT_HEAP,
    .codegen_flags = {
        .skip_lr = true,
        .ctr_as_local = true,
        // ...remaining generated policy values...
    },
};

PPCFuncMapping PPCFuncMappings[] = {
    { 0x82020000, xstart },
    { 0x82003A40, sub_82003A40 },
    { 0x82010000, rexcrt_RtlAllocateHeap },
    // ... all recompiled functions
    { 0x82100000, __imp__NtAllocateVirtualMemory },  // import thunks
    { 0, nullptr }  // null terminator
};
```

The extended `Runtime::Setup(PPCImageInfo, ...)` overload walks `PPCFuncMappings[]` and calls `function_dispatcher->SetFunction(guest_addr, host_func_ptr)` for each entry. This populates the function dispatch table stored at `IMAGE_BASE + IMAGE_SIZE` in [[guest memory|Memory]], indexed by `(guest_addr - CODE_BASE) * 2` (8-byte function pointers). The base `Setup(...)` overload establishes the runtime subsystems but does not install this generated mapping surface.

## Recompiled Function Structure

Each recompiled function follows a consistent pattern. Here is a representative example showing the key structural elements:

```cpp
DEFINE_REX_FUNC(sub_82003A40) {
    REX_FUNC_PROLOGUE();

    // Local variable declarations (when register locality is enabled)
    PPCXERRegister xer{};
    PPCCRRegister cr0{};
    uint32_t ea{};

    // Block: 0x82003A40
    // stwu r1, -0x20(r1)
    ea = -32 + ctx.r1.u32;
    REX_STORE_U32(ea, ctx.r1.u32);
    ctx.r1.u32 = ea;
    // bl sub_82010000
    ctx.lr = 0x82003A50;
    sub_82010000(ctx, base);

    // Block: 0x82003A50
    // cmpwi cr0, r3, 0
    cr0.compare<int32_t>(ctx.r3.s32, 0, xer);
    // beq cr0, loc_82003A68
    if (cr0.eq) goto loc_82003A68;
    // bl __imp__DbgPrint
    ctx.lr = 0x82003A5C;
    __imp__DbgPrint(ctx, base);

loc_82003A68:
    // Block: 0x82003A68
    // addi r1, r1, 0x20
    ctx.r1.s64 = ctx.r1.s64 + 32;
    // blr
    return;
}
```

Key structural elements:

- **`DEFINE_REX_FUNC(name)`**: exposes a weak public symbol, defines the strong `__imp__name` implementation, and opens the standardized `void(PPCContext& ctx, uint8_t* base)` body. ELF/COFF uses an alias; Darwin emits a distinct weak `musttail` thunk because Mach-O/ld64 has no overridable alias. In either form, a strong consumer definition [[overrides the recompiled function|Function Overrides]].
- **`REX_FUNC_PROLOGUE()`**: per-function prologue. Currently asserts membase alignment and (when profiling is enabled) opens a Tracy zone.
- **Local variable declarations**: Only registers actually used in the function are declared, sized by the locality flags in [[rexglue CLI Configuration File]].
- **Block comments**: Each basic block is annotated with its guest address. The original PPC disassembly appears as comments alongside each emitted C++ statement.
- **Labels**: Internal branch targets use `loc_XXXXXXXX:` labels. Conditional branches emit `goto loc_XXXXXXXX;` for intra-function targets.
- **Function calls**: Set `ctx.lr` to the return address, then call the target directly.
- **Return**: `blr` translates to `return;`.

### SEH Exception Handling

Functions with SEH scope tables, when the binary configuration sets `generate_exception_handlers = true`, wrap their body in platform SEH macros:

```cpp
DEFINE_REX_FUNC(sub_82050000) {
    REX_FUNC_PROLOGUE();
    // ... local declarations ...
    SEH_TRY {
        // ... function body ...
    } SEH_CATCH_ALL {
        REXLOG_WARN("SEH exception caught in sub_82050000");
        // Run __finally handlers in reverse order
        sub_82050100(ctx, base);  // __finally handler
        __restgprlr_14(ctx, base);  // Restore caller registers
        SEH_RETHROW;
    } SEH_END
}
```

## Import Declarations

Functions imported from Xbox 360 kernel modules (xboxkrnl.exe, xam.xex) are declared in `{project}_init.h` and appear in the mapping table. The SDK runtime provides implementations for these through its [[kernel module|Kernel State & Objects]] system.

Import thunks are included in `PPCFuncMappings[]` so that indirect calls (via function pointers stored in guest memory) can resolve to the correct host implementation at the import's original thunk address.

## Unresolved Calls

When the [[analysis pipeline|Codegen Pipeline Overview]] cannot resolve a `bl` target to any function in the graph or import table, it reports a validation error:

```
UnresolvedCall (3):
  0x82100000 from 0x82003A48: bl 0x82100000 from 0x82003A48 - target not in any function
```

With `--force`, code generation proceeds and the unresolved call site emits a fatal abort:

```cpp
// FATAL: unresolved function 0x82100000
REX_FATAL("Unresolved call from 0x82003A48 to 0x82100000");
```

> [!WARNING]
> Unresolved calls will abort at runtime if reached. Always investigate them.

**Common causes and resolutions:**

| Cause | Resolution |
|---|---|
| Function not discovered by analysis | Add the address with `size` under `[functions]` in the [[rexglue CLI Configuration File]] (e.g., `0x82000000 = { size = 64 }`) |
| Target is in a data section | Verify the binary actually contains code at that address |
| Import not in the SDK's export tables | Implement the import in your project or add it to the SDK |
| Tail call to mid-function address | Specify the containing function with correct boundaries in config |

## ReXCRT Functions

The `[rexcrt]` section in the [[rexglue CLI Configuration File]] maps C runtime function names to guest addresses. These functions are renamed to `rexcrt_` prefixed names and excluded from recompilation; the SDK provides host-native implementations instead. See [[Memory]] for the ReXCRT allocator implementation.

```toml
[rexcrt]
RtlAllocateHeap = 0x820A0000
RtlFreeHeap = 0x820A0100
memcpy = 0x820B0000
```

In generated code, all call sites targeting these addresses emit the `rexcrt_` name:

```cpp
rexcrt_RtlAllocateHeap(ctx, base);  // instead of sub_820A0000
```

## Project Integration

`sources.cmake` defines `GENERATED_SOURCES`. Generated projects include it through `generated/rexglue.cmake`; `rexglue_setup_target()` creates the recompilation object library, applies the generated PCH and ABI-sensitive compile settings, and makes the host depend on `<project>_codegen`. A hand-assembled target must add the sources and call `rexglue_apply_recomp_settings()` itself, or its precompiled-header and exception-handling mode may diverge.

See [[Function Overrides]] for `REX_HOOK`, `REX_HOOK_RAW`, and the stub family, and [[Mid-ASM Hooks]] for in-function injection.

Mid-ASM hook configuration is documented in [[rexglue CLI Configuration File]].
