CVars (configuration variables) are the SDK's runtime configuration system. They provide type-safe global settings that can be set from code, command-line arguments, config files, and environment variables.

Header: `<rex/cvar.h>`

## Defining CVars

Define a cvar in exactly one `.cpp` file using the `REXCVAR_DEFINE_*` macros:

```cpp
#include <rex/cvar.h>

REXCVAR_DEFINE_BOOL(audio_mute, false, "Audio", "Mute audio output");
REXCVAR_DEFINE_INT32(texture_cache_limit, 384, "GPU", "Texture cache limit (MB)");
REXCVAR_DEFINE_STRING(log_level, "info", "Log", "Global log level");
```

Each macro takes four arguments:

| Argument | Description |
|----------|-------------|
| `name` | Identifier for the cvar. Creates a global `FLAGS_<name>`. |
| `default_val` | Default value, used until overridden. |
| `category` | Grouping string for UI/query filtering. Use `/` for hierarchy (e.g. `"GPU/D3D12"`). |
| `desc` | Human-readable description. |

### Available Types

| Macro | C++ type | Parsing |
|-------|----------|---------|
| `REXCVAR_DEFINE_BOOL` | `bool` | `"true"`, `"1"`, `"yes"` are true; anything else is false |
| `REXCVAR_DEFINE_INT32` | `int32_t` | `std::from_chars` |
| `REXCVAR_DEFINE_INT64` | `int64_t` | `std::from_chars` |
| `REXCVAR_DEFINE_UINT32` | `uint32_t` | `std::from_chars` |
| `REXCVAR_DEFINE_UINT64` | `uint64_t` | `std::from_chars` |
| `REXCVAR_DEFINE_DOUBLE` | `double` | `std::strtod` |
| `REXCVAR_DEFINE_STRING` | `std::string` | Direct assignment |

### Declaring CVars

To access a cvar defined in another translation unit, declare it with `REXCVAR_DECLARE`:

```cpp
// In a header or another .cpp file
REXCVAR_DECLARE(bool, audio_mute);
REXCVAR_DECLARE(int32_t, texture_cache_limit);
REXCVAR_DECLARE(std::string, log_level);
```

The first argument must match the C++ type from the define macro.

## Reading and Writing Values

### Type-safe access (preferred)

```cpp
// Read
bool muted = REXCVAR_GET(audio_mute);
int32_t limit = REXCVAR_GET(texture_cache_limit);

// Write
REXCVAR_SET(audio_mute, true);
REXCVAR_SET(texture_cache_limit, 512);
```

These expand to direct reads/writes of the underlying `FLAGS_<name>` global. Zero overhead.

### String-based access (dynamic lookup)

For consoles, config UIs, or any context where the cvar name is only known at runtime:

```cpp
std::string val = rex::cvar::GetFlagByName("audio_mute");
bool ok = rex::cvar::SetFlagByName("audio_mute", "true");
```

`SetFlagByName` parses the string, validates constraints, enforces lifecycle rules, and fires change callbacks. Returns `false` if the name is unknown or validation fails.

## Metadata

Chain metadata methods after the define macro to add constraints and lifecycle rules:

```cpp
REXCVAR_DEFINE_INT32(scale, 1, "GPU", "Resolution scale")
    .range(1, 8)
    .lifecycle(rex::cvar::Lifecycle::kRequiresRestart);

REXCVAR_DEFINE_STRING(backend, "d3d12", "GPU", "Render backend")
    .allowed({"d3d12", "vulkan"})
    .lifecycle(rex::cvar::Lifecycle::kInitOnly);

REXCVAR_DEFINE_DOUBLE(volume, 0.8, "Audio", "Master volume")
    .range(0.0, 1.0)
    .validator([](std::string_view v) { return v != "nan"; });

REXCVAR_DEFINE_BOOL(debug_overlay, false, "Debug", "Show debug overlay")
    .debug_only();
```

### Chain Methods

| Method | Description |
|--------|-------------|
| `.range(min, max)` | Numeric bounds. Rejects values outside `[min, max]`. |
| `.allowed({...})` | String whitelist. Rejects values not in the set. |
| `.lifecycle(lc)` | When the cvar can be modified (see below). |
| `.debug_only()` | Marks the cvar for filtering in release UIs. |
| `.validator(fn)` | Custom `bool(std::string_view)` validation function. |

## Lifecycle Modes

| Lifecycle | Description |
|-----------|-------------|
| `kHotReload` | **Default.** Can be changed at any time with immediate effect. |
| `kRequiresRestart` | Can be changed, but the new value only takes effect after restart. |
| `kInitOnly` | Locked after `FinalizeInit()`. Attempts to modify are rejected. |

## Initialization and Precedence

CVars are initialized in stages during application startup. [[ReXApp|ReXApp & Project Template]] handles this automatically; only use the raw API if you are bypassing `ReXApp`.

```
Static init         REXCVAR_DEFINE_* macros register flags
     |
Init(argc, argv)    Parse command-line arguments (via CLI11)
     |
LoadConfig(path)    Load TOML config file
     |
ApplyEnvironment()  Apply REX_* environment variables
     |
FinalizeInit()      Lock kInitOnly flags
```

Later sources override earlier ones: environment variables take precedence over the config file, which takes precedence over CLI args, which take precedence over compiled defaults.

### Command-line arguments

`Init()` registers every defined cvar as a CLI11 option. Flags are passed with `--` prefix:

```
myapp --audio_mute true --texture_cache_limit 512 --log_level debug
```

Unrecognized arguments are returned as a `std::vector<std::string>` for the application to handle.

### Config file (TOML)

`LoadConfig()` reads a TOML file. Keys map directly to cvar names:

```toml
audio_mute = true
texture_cache_limit = 512
log_level = "debug"
```

`SaveConfig()` and `SerializeToTOML()` write only modified (non-default) cvars back to TOML.

### Environment variables

`ApplyEnvironment()` checks for environment variables matching the pattern `REX_<UPPER_NAME>`:

| CVar name | Environment variable |
|-----------|---------------------|
| `audio_mute` | `REX_AUDIO_MUTE` |
| `log_level` | `REX_LOG_LEVEL` |
| `d3d12_tiled_shared_memory` | `REX_D3D12_TILED_SHARED_MEMORY` |

## Change Callbacks

Register a callback to react when a cvar's value changes through `SetFlagByName`:

```cpp
rex::cvar::RegisterChangeCallback("audio_mute", [](std::string_view name,
                                                    std::string_view new_value) {
    // Called immediately after the value is set
    UpdateAudioState(new_value == "true");
});

// Remove all callbacks for a cvar
rex::cvar::UnregisterChangeCallbacks("audio_mute");
```

Callbacks are invoked synchronously from the thread that calls `SetFlagByName`.

## Querying CVars

```cpp
// List all registered cvars (sorted by name)
auto all = rex::cvar::ListFlags();

// Filter by category (exact match)
auto gpu = rex::cvar::ListFlagsByCategory("GPU");

// Filter by lifecycle
auto init_only = rex::cvar::ListFlagsByLifecycle(rex::cvar::Lifecycle::kInitOnly);

// Get metadata for a specific cvar
const rex::cvar::FlagEntry* info = rex::cvar::GetFlagInfo("audio_mute");
if (info) {
    // info->name, info->type, info->category, info->description
    // info->lifecycle, info->constraints, info->default_value, info->is_debug_only
}

// List cvars with non-default values
auto modified = rex::cvar::ListModifiedFlags();

// List cvars pending restart
auto pending = rex::cvar::GetPendingRestartFlags();
```

## Resetting CVars

```cpp
// Reset a single cvar to its compiled default
rex::cvar::ResetToDefault("audio_mute");

// Reset all cvars to defaults
rex::cvar::ResetAllToDefaults();

// Check if a cvar has been modified
bool changed = rex::cvar::HasNonDefaultValue("audio_mute");
```

## Built-in UI

[[ReXApp|ReXApp & Project Template]] provides two built-in overlays for interacting with cvars at runtime:

| Overlay | Hotkey | Header | Description |
|---------|--------|--------|-------------|
| Settings | F4 | `<rex/ui/overlay/settings_overlay.h>` | Visual cvar editor with search, category filtering, and save-to-config |
| Console | `` ` `` | `<rex/ui/overlay/console_overlay.h>` | Log viewer with cvar command input |

## Testing Utilities

The `rex::cvar::testing` namespace provides helpers for unit tests:

```cpp
#include <rex/cvar.h>

// Temporarily bypass kInitOnly restrictions
{
    rex::cvar::testing::ScopedLifecycleOverride override;
    rex::cvar::SetFlagByName("backend", "vulkan");  // Would normally be rejected
}  // Restrictions restored on scope exit

// Reset all cvars to defaults and clear finalization state
rex::cvar::testing::ResetAllForTesting();
```

---

## Full CVar Registry

Complete list of all CVars defined in the SDK, organized by category.

**Legend:**
- Lifecycle markers:
   - **init-only** = locked after startup
   - **restart** = change takes effect after restart
   - **unmarked** = hot-reloadable.
- Range constraints shown in parentheses where applicable.

### Audio

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `audio_mute` | bool | `false` | Mute audio output |
| `ffmpeg_verbose` | bool | `false` | Verbose FFmpeg output (debug and above) |

### Clock

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `clock_no_scaling` | bool | `false` | Disable clock scaling (false = scaling enabled) |
| `clock_source_raw` | bool | `false` | Use raw clock source without scaling |

### Filesystem

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `dump_source` | string | `""` | Specifies the file to dump from |
| `dump_path` | string | `""` | Specifies the directory to dump files to |

### GPU

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `vsync` | bool | `true` | Enable vertical sync |
| `native_2x_msaa` | bool | `true` | Enable native 2x MSAA |
| `half_pixel_offset` | bool | `true` | Enable half pixel offset |
| `native_stencil_value_output` | bool | `true` | Enable native stencil value output |
| `gamma_render_target_as_unorm16` | bool | `true` | Use R16G16B16A16_UNORM for gamma render targets (more accurate than sRGB) |
| `non_seamless_cube_map` | bool | `false` | Use non-seamless cube map sampling |
| `gpu_allow_invalid_fetch_constants` | bool | `false` | Allow invalid fetch constants |
| `depth_float24_round` | bool | `false` | Round float24 depth values |
| `depth_float24_convert_in_pixel_shader` | bool | `false` | Convert float24 depth in pixel shader |
| `depth_transfer_not_equal_test` | bool | `false` | Use not-equal test for depth transfer |
| `resolve_resolution_scale_fill_half_pixel_offset` | bool | `false` | Fill half pixel offset during resolution scale resolve |
| `mrt_edram_used_range_clamp_to_min` | bool | `false` | Clamp MRT EDRAM used range to minimum |
| `execute_unclipped_draw_vs_on_cpu` | bool | `false` | Execute unclipped draw vertex shader on CPU |
| `execute_unclipped_draw_vs_on_cpu_with_scissor` | bool | `false` | Execute unclipped draw VS on CPU with scissor |
| `execute_unclipped_draw_vs_on_cpu_for_psi_render_backend` | bool | `false` | Execute unclipped draw VS on CPU for PSI render backend |
| `snorm16_render_target_full_range` | bool | `false` | Use full range for SNORM16 render targets |
| `force_convert_line_loops_to_strips` | bool | `false` | Force convert line loops to strips |
| `force_convert_quad_lists_to_triangle_lists` | bool | `false` | Force convert quad lists to triangle lists |
| `force_convert_triangle_fans_to_lists` | bool | `false` | Force convert triangle fans to lists |
| `trace_gpu_stream` | bool | `false` | Enable GPU trace streaming |
| `dump_shaders` | string | `""` | Path to dump shaders to |
| `trace_gpu_prefix` | string | `""` | GPU trace file prefix |
| `query_occlusion_fake_sample_count` | int32 | `1000` | Fake sample count for occlusion queries (1 -- 100000) |
| `primitive_processor_cache_min_indices` | int32 | `0` | Minimum indices for primitive processor cache (0 -- 1000000) |
| `draw_resolution_scale_x` | int32 | `1` | Draw resolution scale X, 1 = no scaling (1 -- 8) **restart** |
| `draw_resolution_scale_y` | int32 | `1` | Draw resolution scale Y, 1 = no scaling (1 -- 8) **restart** |
| `texture_cache_memory_limit_soft` | int32 | `384` | Soft texture cache memory limit in MB (64 -- 4096) **restart** |
| `texture_cache_memory_limit_hard` | int32 | `768` | Hard texture cache memory limit in MB (128 -- 8192) **restart** |
| `texture_cache_memory_limit_render_to_texture` | int32 | `24` | Texture cache memory limit for render-to-texture in MB (1 -- 256) **restart** |
| `texture_cache_memory_limit_soft_lifetime` | int32 | `30` | Soft texture cache memory limit lifetime in seconds (1 -- 3600) |

### GPU/D3D12

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `d3d12_bindless` | bool | `true` | Use bindless resources where available **restart** |
| `d3d12_tiled_shared_memory` | bool | `true` | Use tiled shared memory on D3D12 **restart** |
| `d3d12_submit_on_primary_buffer_end` | bool | `true` | Submit command list when PM4 primary buffer ends |
| `d3d12_readback_memexport` | bool | `false` | Read data written by memory export in shaders on the CPU |
| `d3d12_readback_resolve` | bool | `false` | Read render-to-texture results on the CPU |
| `d3d12_dxbc_disasm` | bool | `false` | Dump DXBC disassembly |
| `d3d12_dxbc_disasm_dxilconv` | bool | `false` | Dump DXIL conversion disassembly |
| `d3d12_tessellation_wireframe` | bool | `false` | Render tessellation as wireframe |
| `native_stencil_value_output_d3d12_intel` | bool | `false` | Native stencil value output for Intel D3D12 |
| `render_target_path_d3d12` | string | `""` | D3D12 render target implementation path **init-only** |
| `d3d12_pipeline_creation_threads` | int32 | `-1` | Number of pipeline creation threads, -1 = auto (-1 -- 32) **restart** |

### GPU/Shader

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `dxbc_switch` | bool | `true` | Use switch statements in DXBC |
| `dxbc_source_map` | bool | `false` | Generate source maps for DXBC |
| `draw_resolution_scaled_texture_offsets` | bool | `true` | Scale texture offsets with draw resolution |

### GPU/Vulkan

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `vulkan_sparse_shared_memory` | bool | `true` | Use sparse shared memory on Vulkan **restart** |
| `render_target_path_vulkan` | string | `""` | Vulkan render target implementation path **init-only** |

### Input

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `guide_button` | bool | `false` | Enable guide button pass-through |
| `hid_mappings_file` | string | `"gamecontrollerdb.txt"` | Path to SDL gamecontroller mappings file |

### Kernel

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `xex_apply_patches` | bool | `true` | Apply XEX patches |
| `headless` | bool | `false` | Don't display any UI, using defaults for prompts as needed |
| `ignore_thread_priorities` | bool | `true` | Ignore game-specified thread priorities |
| `ignore_thread_affinities` | bool | `true` | Ignore game-specified thread affinities |
| `cl` | string | `""` | Additional command-line provided to guest |
| `user_language` | uint32 | `1` | User's language ID |
| `user_country` | uint32 | `103` | User's country ID |
| `license_mask` | uint32 | `0` | License mask for activated content |

### Log

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `log_level` | string | `"info"` | Global log level. Allowed: `trace`, `debug`, `info`, `warn`, `error`, `critical`, `off` |
| `log_file` | string | `""` | Log file path (empty = no file logging) **init-only** |
| `log_verbose` | bool | `false` | Enable verbose logging (sets level to trace). *Debug-only.* |

### Memory

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `writable_executable_memory` | bool | `true` | Allow executable memory to be writable **restart** |
| `protect_zero` | bool | `true` | Protect the zero page from reads and writes **restart** |
| `protect_on_release` | bool | `false` | Protect released memory to prevent accesses |
| `scribble_heap` | bool | `false` | Scribble 0xCD into all allocated heap memory |

### Runtime

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `disable_global_lock` | bool | `false` | Disable global threading lock |
| `user_data_root` | string | `""` | Override user data path |
| `update_data_root` | string | `""` | Override update data path |

### UI/D3D12

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `d3d12_debug` | bool | `false` | Enable Direct3D 12 and DXGI debug layer **init-only** |
| `d3d12_break_on_error` | bool | `false` | Break on Direct3D 12 validation errors |
| `d3d12_break_on_warning` | bool | `false` | Break on Direct3D 12 validation warnings |
| `d3d12_allow_variable_refresh_rate_and_tearing` | bool | `true` | Allow variable refresh rate and tearing |
| `d3d12_adapter` | int32 | `-1` | DXGI adapter index (-1 = any physical, -2 = WARP) **init-only** |
| `d3d12_queue_priority` | int32 | `1` | Graphics command queue priority: 0 = normal, 1 = high, 2 = realtime (0 -- 2) |

### UI/Presenter

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `host_present_from_non_ui_thread` | bool | `true` | Allow presentation from non-UI thread |
| `present_letterbox` | bool | `true` | Enable letterboxing for non-native aspect ratios |
| `present_render_pass_clear` | bool | `true` | Clear render pass during presentation |
| `present_safe_area_x` | int32 | `90` | Horizontal safe area percentage (0 -- 100) |
| `present_safe_area_y` | int32 | `90` | Vertical safe area percentage (0 -- 100) |

### UI/Vulkan

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `vulkan_log_debug_messages` | bool | `true` | Log Vulkan debug messages |
| `vulkan_allow_present_mode_immediate` | bool | `true` | Allow immediate present mode (no vsync) |
| `vulkan_allow_present_mode_mailbox` | bool | `true` | Allow mailbox present mode (triple buffering) |
| `vulkan_allow_present_mode_fifo_relaxed` | bool | `true` | Allow FIFO relaxed present mode |
| `vulkan_validation_enabled` | bool | `false` | Enable Vulkan validation layers **init-only** |
| `vulkan_device` | int32 | `-1` | Vulkan device index (-1 = auto selection) **init-only** |

### UI/Window

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `enable_console` | bool | `true` | Enable console window on Windows |

---

### rexglue CLI CVars

These CVars are used by the `rexglue` command-line tool, not the runtime SDK.

> [!IMPORTANT]
> All Codegen cvars are **init-only**.

#### Codegen - General

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `force` | bool | `false` | Generate output even if validation errors occur |
| `enable_exception_handlers` | bool | `false` | Enable generation of SEH exception handler code |

#### Codegen - Output

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `functions_per_file` | uint32 | `500` | Functions per generated .cpp file (1 -- 100000) |
| `progress_log_frequency` | uint32 | `100` | Log progress every N functions (1 -- 100000) |

#### Codegen - Analysis

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `max_discovery_iterations` | uint32 | `1000` | Max iterations for function discovery convergence (1 -- 100000) |
| `max_vtable_iterations` | uint32 | `100` | Max iterations for vtable discovery (1 -- 100000) |
| `max_resolve_iterations` | uint32 | `100` | Max iterations for call target resolution (1 -- 100000) |
| `max_eh_states` | uint32 | `100` | Max C++ EH states before rejecting handler (1 -- 100000) |
| `max_eh_try_blocks` | uint32 | `50` | Max try blocks before rejecting handler (1 -- 100000) |
| `max_eh_ip_map_entries` | uint32 | `200` | Max IP-to-state map entries (1 -- 100000) |
| `max_seh_scope_entries` | uint32 | `100` | Max SEH scope table entries (1 -- 100000) |

#### Codegen - Discovery

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `backward_scan_limit` | uint32 | `64` | Max instructions to scan backward for jump table patterns (1 -- 10000) |
| `max_jump_table_entries` | uint32 | `512` | Max entries per detected jump table (1 -- 100000) |
| `max_blocks_per_function` | uint32 | `10000` | Safety limit on blocks per function (1 -- 1000000) |

#### Init

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `app_name` | string | `""` | Project name for init command |
| `app_root` | string | `""` | Project root directory for init command |
| `app_desc` | string | `""` | Project description (optional) |
| `app_author` | string | `""` | Project author (optional) |

#### RecompileTests

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `bin_dir` | string | `""` | Directory containing linked .bin and .map files |
| `asm_dir` | string | `""` | Directory containing .s assembly source files |
| `output` | string | `""` | Output path for recompile-tests |
