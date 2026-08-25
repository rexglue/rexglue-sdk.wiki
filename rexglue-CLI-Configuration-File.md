`rexglue codegen` consumes a **project manifest** - a TOML file describing the entrypoint XEX, any DLL modules, and per-binary codegen configuration. Running [[rexglue init|rexglue CLI Commands]] generates `<project>_manifest.toml` with the required fields populated. Pre-manifest flat single-binary configs are rejected and are not converted automatically.

See [[Codegen Pipeline Overview]] for how these options affect the analysis and recompilation phases, and [[Generated Code Structure]] for the output format.

## The Project Manifest

```toml
[project]
name = "foobar"
sdk_version = "0.10"
game_root = "assets"

[entrypoint]
file_path = "assets/default.xex"
out_directory_path = "generated/default"
includes = ["config/common.toml", "config/default.toml"]

[[modules]]
guest_path = "media/example.dll"
file_path = "assets/media/example.dll"
out_directory_path = "generated/example"
includes = ["config/common.toml", "config/example.toml"]
```

### `[project]`

| Key | Description |
|-----|-------------|
| `name` | C++ identifier used across all generated binaries. Letters, digits, and underscores; cannot start with a digit. Injected into every binary's config - don't repeat the legacy `project_name` key in include files. |
| `sdk_version` | SDK compatibility floor, recorded by codegen after a successful run. Generator-managed. |
| `game_root` | Runtime VFS root, relative to the manifest directory. Defaults to the entrypoint XEX's parent directory. The entrypoint and every DLL must resolve below it. |

### `[entrypoint]` and `[[modules]]`

| Key | Description |
|-----|-------------|
| `file_path` | Path to the XEX (or supported binary), resolved from the manifest directory. Required. |
| `out_directory_path` | Dedicated output directory for this binary's generated code. Binaries cannot share one - their generated metadata would collide. |
| `includes` | Layered per-binary config files; see below. |
| `template_dir` | Template override directory, resolved from the manifest directory. |
| `guest_path` | *(modules only, required)* Guest-visible DLL path used for dynamic image resolution. Device prefixes, separators, and case are normalized. |
| `is_dll` | Explicit DLL-mode override. Normally omit it - the manifest infers `false` for the entrypoint and `true` for modules. |

## Layered Configuration

Complex analysis directives are easiest to maintain in separate files listed in a binary's `includes` array. Included files use the per-binary schema directly:

```toml
# config/default.toml
generate_exception_handlers = true
non_volatile_as_local = true

[analysis]
max_jump_extension = 65536

[functions]
0x82001000 = { name = "GameUpdate", size = 128 }
```

`rexglue init --with-config` (and `init module --with-config`) creates a blank `config/<binary>.toml` for the entrypoint and each module, and wires it into that binary's `includes` automatically. Both commands are idempotent: an existing config file is never overwritten, and a config already named in an `includes` array is never added twice, so re-running either command is safe. `init module --with-config` also backfills modules that were added without the flag. Includes are evaluated depth-first, so the including file (or the inline manifest table) has final precedence. Paths inside an `includes` array resolve relative to the file that declares them; input, output, and template paths stay relative to the manifest directory. Circular includes and nesting beyond 32 levels are errors.

| Configuration form | Merge rule |
|--------------------|------------|
| Scalars and booleans | Last explicit value wins |
| `[functions]` and `[rexcrt]` | Entries accumulate; last value for an address/name wins |
| `[[invalid_instructions]]`, `[[switch_tables]]`, `[[midasm_hook]]` | Entries accumulate, deduplicated by address; last entry wins |
| `indirect_calls`, `analysis.exception_handler_funcs` | Values accumulate and are deduplicated |

For small configs, directives can be nested inline as `[entrypoint.analysis]`, `[entrypoint.functions]`, `[[entrypoint.midasm_hook]]`, etc. Module tables attach to the most recently declared `[[modules]]` record, so separate include files are less ambiguous for multi-module manifests.

## Code Generation Options

These per-binary options control how PPC registers and instructions are translated to C++. All default to `false`.

| Key | Default | Description |
|-----|---------|-------------|
| `skip_lr` | `false` | Skip link register saves/restores. Reduces generated code for leaf functions. |
| `skip_msr` | `false` | Skip MSR (Machine State Register) instructions. |
| `ctr_as_local` | `false` | Emit CTR (Count Register) as a local variable instead of reading/writing thread context. Reduces memory traffic in loops. |
| `xer_as_local` | `false` | Emit XER (Integer Exception Register) as a local variable. |
| `cr_as_local` | `false` | Emit CR (Condition Register) fields as local variables. Significant codegen improvement for branch-heavy code. |
| `reserved_as_local` | `false` | Emit reserved registers as local variables. |
| `non_argument_as_local` | `false` | Emit non-argument volatile registers (r11-r12) as local variables. |
| `non_volatile_as_local` | `false` | Emit non-volatile registers (r14-r31) as local variables. |
| `generate_exception_handlers` | `false` | Generate SEH exception handler wrappers and metadata for functions with discovered exception entries. |

> [!WARNING]
> These are ABI-sensitive transformation policies, not free optimization switches. Change them only with regression coverage for control flow, non-local jumps, and exception funclets.

## Special Addresses

```toml
setjmp_address = 0x82001000
longjmp_address = 0x82002000
```

| Key | Description |
|-----|-------------|
| `setjmp_address` | Address of the `setjmp` function in the binary. Replaced with the codegen's PPC-context-aware `setjmp` path; required for correct non-local jump handling. |
| `longjmp_address` | Address of the `longjmp` function. Replaced with the matching restoration path. |

## Analysis Tuning

These live under the `[analysis]` table.

```toml
[analysis]
max_jump_extension = 65536
data_region_threshold = 16
large_function_threshold = 1048576
exception_handler_funcs = []
```

| Key | Default | Description |
|-----|---------|-------------|
| `max_jump_extension` | `65536` | Maximum bytes to extend a function boundary when following jump table targets. |
| `data_region_threshold` | `16` | Consecutive invalid instructions before marking a region as embedded data. |
| `large_function_threshold` | `1048576` | Byte threshold (1 MB) for "large function" warnings during analysis. |
| `exception_handler_funcs` | `[]` | Array of addresses for exception handler functions beyond those detected automatically. |

Additional safety and iteration ceilings (discovery, vtable, resolution, jump-table, and block-count limits) are exposed as registered [[CVars|CVar System]] - check `rexglue --help` for your build's registry.

## Manual Overrides

### Functions

Define function boundaries, names, or parent-child relationships when auto-detection gets it wrong. Entries are keyed by hex address under the `[functions]` table.

```toml
[functions]
# Name a function
0x82000000 = { name = "MyFunction" }

# Explicit size in bytes
0x82000100 = { size = 64 }

# Explicit end address (exclusive)
0x82000200 = { end = 0x82000280 }

# Discontinuous chunk belonging to a parent function
0x82000300 = { parent = 0x82000000, size = 32 }

# Exception funclet sharing its owner's live registers
0x82000400 = { parent = 0x82000000, size = 24, share_registers = true }
```

| Field | Description |
|-------|-------------|
| `name` | Custom symbol name. If omitted, the function is named `sub_XXXXXXXX`. |
| `size` | Explicit size in bytes. Mutually exclusive with `end`. |
| `end` | End address (exclusive). Must be greater than the function address. Mutually exclusive with `size`. |
| `parent` | Address of the parent function. Makes this entry a discontinuous chunk belonging to another function rather than a standalone function. |
| `share_registers` | Keep non-volatiles in `PPCContext` for an exception funclet that consumes its owner's live register state. |

Standalone overrides may not overlap, and entry addresses are validated for PPC instruction alignment.

### Indirect Calls

```toml
indirect_calls = [0x82004000, 0x82004120]
```

Each value marks a `bctr` site known to be a computed call rather than a switch dispatch. Hints augment, not replace, automatic classification.

### Switch Tables

Manually define switch/jump tables when auto-detection fails. Uses TOML array-of-tables syntax.

```toml
[[switch_tables]]
address = 0x82005000
register = 11
labels = [0x82005100, 0x82005200, 0x82005300]
```

| Field | Required | Description |
|-------|----------|-------------|
| `address` | Yes | Address of the `bctr` instruction that dispatches the jump table. |
| `register` | Yes | GPR number used as the jump index. |
| `labels` | Yes | Array of branch target addresses (the jump table entries). |

### Invalid Instructions

Mark embedded-data regions that look like code but are not. Prevents false function discovery.

```toml
[[invalid_instructions]]
data = 0x82006000
size = 64
```

| Field | Required | Description |
|-------|----------|-------------|
| `data` | Yes | Guest address of the embedded-data region. |
| `size` | Yes | Size of the region in bytes. |

### Mid-ASM Hooks

Inject calls to native C++ functions at specific instruction addresses. Uses TOML array-of-tables syntax. See [[Mid-ASM Hooks]] for the full mechanism.

```toml
[[midasm_hook]]
address = 0x82007000
name = "ObserveState"
registers = ["r3", "r4"]
after_instruction = false
jump_address_on_true = 0x82007100
```

| Field | Required | Default | Description |
|-------|----------|---------|-------------|
| `address` | Yes | (required) | Address of the PPC instruction to hook. |
| `name` | Yes | (required) | Unqualified C++ hook function name emitted into generated code. |
| `registers` | No | `[]` | Register expressions passed in order. Recognized forms: `rN`, `fN`, `vN`, `crN`, `ctr`, `xer`, `reserved`, `fpscr`. |
| `after_instruction` | No | `false` | If `true`, the hook fires after the instruction executes; if `false`, before it. |
| `return` | No | `false` | Unconditionally return from the recompiled function after the hook. |
| `jump_address` | No | `0` | Unconditionally jump to this address after the hook. |
| `return_on_true` / `return_on_false` | No | `false` | Return if the hook returns `true` / `false`. |
| `jump_address_on_true` / `jump_address_on_false` | No | `0` | Jump to a local generated label if the hook returns `true` / `false`. |

> [!WARNING]
> You cannot combine `return` with `jump_address`, mix unconditional and conditional control flow, or pair a conditional return with a conditional jump on the same Boolean outcome. Codegen reports an error for conflicting options.

**Hook function signatures:**

Void hooks (no control flow - the hook fires as a side effect):
```cpp
void MyVoidHook() {
    // No return value, no control flow effect
}
```

Bool hooks (conditional control flow via `return_on_true`, `jump_address_on_true`, etc.):
```cpp
bool MyHook(PPCRegister& r3) {
    if (some_condition) {
        r3.u64 = 42;    // Modify register before jump
        return true;     // Triggers jump_address_on_true
    }
    return false;        // Continue normal execution
}
```

The hook declaration must accept the exact register-lvalue types emitted at the call site; the generated output is the authoritative signature check.

### ReXCRT

Map CRT function names to their guest addresses under the `[rexcrt]` table. Codegen emits `rexcrt_<Name>` symbols instead of generic `sub_XXXXXXXX` names, and the SDK's `REX_HOOK` registrations route calls to native host implementations that replace the original PPC code. See [[Memory]] for the ReXCRT allocator and [[Function Overrides]] for the hook mechanism.

```toml
[rexcrt]
RtlAllocateHeap = 0x82008000
RtlFreeHeap = 0x82008100
RtlSizeHeap = 0x82008200
RtlReAllocateHeap = 0x82008300
memcpy = 0x82008400
```

The SDK provides native implementations for the following function groups:

| Group | Functions |
|-------|-----------|
| Heap | `RtlAllocateHeap`, `RtlFreeHeap`, `RtlSizeHeap`, `RtlReAllocateHeap` |
| File I/O | `CreateFileA`, `ReadFile`, `WriteFile`, `SetFilePointer`, `SetFilePointerEx`, `GetFileSize`, `GetFileSizeEx`, `SetEndOfFile`, `FlushFileBuffers`, `DeleteFileA`, `CloseHandle`, `FindFirstFileA`, `FindNextFileA`, `FindClose`, `CreateDirectoryA`, `RemoveDirectoryA`, `MoveFileA`, `CopyFileA`, `SetFileAttributesA`, `GetFileAttributesA`, `GetFileAttributesExA`, `SetFileTime`, `CompareFileTime`, `GetFileType` |
| Memory | `memcpy`, `memmove`, `memset`, `memchr`, `XMemCpy`, `XMemSet`, `XMemSet128`, `memset_vmx`, `memcpy_s`, `memmove_s` |
| String | `strncmp`, `strncpy`, `strchr`, `strstr`, `strrchr`, `strtok`, `_stricmp`, `strcpy_s`, `lstrlenA`, `lstrcpyA`, `lstrcpynA`, `lstrcatA`, `lstrcmpiA` |
| Wide string | `wcslen`, `wcscmp`, `wcsncmp`, `wcscoll`, `wcschr`, `wcsrchr`, `wcsstr`, `wcscpy`, `wcsncpy`, `wcsncpy_s` |
| Fibers | `ConvertThreadToFiber`, `ConvertFiberToThread`, `CreateFiber`, `DeleteFiber`, `SwitchToFiber` |

> [!IMPORTANT]
> The **heap** group is validated as all-or-nothing: if you specify any of the four heap functions, you must specify all four. When the heap group is present, generated image metadata marks the binary so [[ReXApp]] initializes the ReXCRT allocator after loading the XEX image.

Any name mapped in `[rexcrt]` with a corresponding SDK `REX_HOOK` is handled natively. Names without SDK implementations are still renamed to `rexcrt_<Name>` but must be implemented in your project code. All addresses must be 4-byte aligned.

## Removed Legacy Keys

`patch_file_path`, `patched_file_path`, and `enable_exception_handlers` are no longer part of the schema. Use a pre-patched input image, and the renamed `generate_exception_handlers` option.
