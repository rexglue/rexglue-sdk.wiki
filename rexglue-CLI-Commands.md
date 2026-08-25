Reference for all `rexglue` subcommands and their flags.

```
rexglue [global-flags] <command> [command-flags]
```

## Global Flags

These flags apply to all commands.

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--version` | - | - | Print the full SDK version and exit |
| `--log-level <level>` | string | `info` | Log verbosity: `trace`, `debug`, `info`, `warn`, `error` |
| `--log-file <path>` | string | *(none)* | Append log output to a file |
| `-v`, `--verbose` | bool | `false` | Shorthand for `--log-level trace` |
| `-f`, `--force` | bool | `false` | `init`: overwrite protected scaffold files. `codegen`: bypass the up-to-date fingerprint and continue past recoverable validation failures. |

Registered [[CVars|CVar System]] also appear as options in `--help`. CVar-backed options keep their underscore spelling (e.g. `--max_file_size_bytes`), while command-owned flags use hyphens. CVars can also be set via `REX_<UPPER_NAME>` environment variables, e.g. `REX_MAX_FILE_SIZE_BYTES`. Option fallthrough is enabled, so global and CVar options may appear before or after the subcommand.

---

## `rexglue init`

Initialize a new ReXGlue recompiled project.

```
rexglue init --project-name <name> [flags]
```

### Required Flags

| Flag | Type | Description |
|------|------|-------------|
| `--project-name <name>` | string | Project name. Must start with a letter; may contain alphanumerics, spaces, underscores, and dashes. Automatically normalized to `snake_case`, `PascalCase`, and `UPPER_CASE` variants for use in generated code. |

### Optional Flags

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--xex-path <path>` | string | `assets/default.xex` under the project root | Entrypoint XEX. An explicit path must exist and be a regular file within the effective game root. |
| `--game-root <path>` | string | XEX's parent directory | Root of the title's asset tree |
| `--project-root <path>` | string | current directory | Directory to create the project in |
| `--scan-dll` | bool | `false` | Recursively discover `.dll` files under the game root and add one `[[modules]]` entry per file |
| `--with-config` | bool | `false` | Create a blank `config/<binary>.toml` for the entrypoint and each scanned module, wired into the manifest's `includes` |
| `--template-dir <path>` | string | *(none)* | Directory of project-template overrides |

### Behavior

When `--xex-path` is omitted, the manifest points at `assets/default.xex` and the project scaffolds even if that file doesn't exist yet - `assets/` is created, `--scan-dll` is skipped with a warning, and init reminds you to drop your game files in place before running `codegen` (which validates the binary when it runs). An explicit `--xex-path` that's missing is still a hard error.

### Generated Files

| File | Ownership on re-run |
|------|---------------------|
| `CMakeLists.txt` | Regenerated only with `--force` |
| `CMakePresets.json` | Regenerated only with `--force`. Windows/Linux/macOS presets for AMD64 and ARM64, in Debug, Release, and RelWithDebInfo variants |
| `<project>_manifest.toml` | Regenerated only with `--force` |
| `src/main.cpp` | Written on first init only; existing content preserved |
| `src/<project>_app.h` | Written on first init only; existing content preserved |
| `generated/rexglue.cmake` | Generator-owned; always regenerated |

See [[ReXApp]] for the generated project structure and [[rexglue CLI Configuration File]] for the manifest format.

---

## `rexglue init module`

Add DLL recompilation units to an existing project manifest.

```
rexglue init module <dll-path> [flags]
rexglue init module --scan [flags]
```

### Flags

| Flag | Type | Description |
|------|------|-------------|
| `<dll-path>` | positional | The DLL XEX to add (omit with `--scan`) |
| `--manifest <path>` | string | Project manifest TOML; auto-discovered in the cwd when omitted (same rules as `codegen`) |
| `--guest-path <path>` | string | Guest-visible name used by `XexLoadImage`; derived from the DLL's position under the game root when omitted |
| `--scan` | bool | Discover `.dll` files under the manifest's game root and add every missing entry |
| `--with-config` | bool | Create a blank `config/<module>.toml` for each module this run touches — plus one for the entrypoint — wired into the matching `includes` |

### Behavior

From the project root, the common case is a single argument: `rexglue init module assets/media/example.dll` — or `rexglue init module --scan` to pick up everything at once (useful after a scaffold-first `init`, where `--scan-dll` was skipped because `assets/` was empty). Guest paths are normalized for device prefixes, separators, case, and the project asset prefix; a DLL outside the game root requires an explicit `--guest-path`. Adding a file or guest path that already has a record is an idempotent no-op.

---

## `rexglue init achievements`

Extract achievement metadata and image resources from the project's entrypoint XEX.

```
rexglue init achievements [manifest] [output_dir] [--language <id>]
```

### Behavior

The manifest positional is auto-discovered in the cwd when omitted, so `rexglue init achievements` from the project root just works. Its `[entrypoint]` `file_path` (relative to the manifest directory) locates the XEX, and the manifest's `game_root` anchors the `game:` mount. Writes `achievements.toml`, unique achievement icons under `icons/<image-id>.png`, and the title image as `icons/title.png` when those XDBF resources exist. `output_dir` defaults to the XEX's directory. Language IDs are the Xbox language identifiers `1`-`12`; the default is English (`1`). See [[Achievements]].

---

## `rexglue codegen`

Analyze every selected binary in a project manifest and generate recompiled C++ code.

```
rexglue codegen [manifest] [flags]
```

### Arguments and Flags

| Argument / Flag | Description |
|-----------------|-------------|
| `[manifest]` | Path to a TOML manifest containing `[project]`. If omitted, discovery prefers a unique `*_manifest.toml` in the current directory, then a unique remaining `.toml`. |
| `--target <name>` | Generate only the named DLL target; repeat to select several. The entrypoint is always generated. Target names derive from DLL filename stems, with spaces and periods replaced by underscores. |
| `--ignore-stamp` | Bypass the input fingerprint and regenerate otherwise-current outputs, without changing validation policy. |

### Behavior

Before recompilation, `codegen` refreshes the generator-owned `generated/rexglue.cmake`. Each binary is fingerprinted against the manifest, layered config files, template overrides, relevant analysis CVars, embedded templates, and the SDK version, so unchanged binaries are skipped. `--force` also bypasses this up-to-date check and additionally relaxes recoverable validation failures. Successful generation updates `[project].sdk_version` and reports written, unchanged, deleted, and skipped outputs.

Pre-manifest flat configuration files are rejected and are not converted automatically. See [[rexglue CLI Configuration File]] for all TOML options and [[Codegen Pipeline Overview]] for the analysis stages.

---

## `rexglue recompile-tests`

Generate Catch2 unit tests from PPC assembly test specifications.

```
rexglue recompile-tests --bin-dir <path> --asm-dir <path> --output <path>
```

### Required Flags

| Flag | Type | Description |
|------|------|-------------|
| `--bin-dir <path>` | string | Directory containing linked `.bin` files and corresponding `.map` symbol files |
| `--asm-dir <path>` | string | Directory containing `.s` assembly source files with test specification directives |
| `--output <path>` | string | Output directory for generated C++ test files |

### Generated Files

| File | Description |
|------|-------------|
| `ppc_config.h` | Image constants for the test binaries |
| `ppc_test_decls.h` | Forward declarations for test functions |
| `ppc_test_functions.cpp` | Recompiled test function implementations |
| `ppc_test_cases.cpp` | Catch2 test cases with register/memory assertions |

---

## Upgrading Projects

There is no `migrate` subcommand in the current CLI. `rexglue codegen` refreshes `generated/rexglue.cmake`, but it does not rewrite the manifest, `CMakeLists.txt`, presets, `main.cpp`, or the application header. Upgrading those files is an explicit regenerate-and-review operation - use `init --force` only after preserving intentional project modifications.

## Exit Status

| Status | Meaning |
|--------|---------|
| `0` | Success |
| `1` | Configuration, validation, I/O, or generation failure |
| `2` | User declined a confirmation prompt |
