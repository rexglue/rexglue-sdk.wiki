PSReX is a Windows-only PowerShell module that wraps the CMake/build/test/format/lint workflow into convenient `rex-*` commands. It lives at `scripts/PSReX/` in the SDK repository.

## Requirements

- **PowerShell 7+**
- **Windows** (the module auto-initializes the VS Developer Shell on import)
- **Visual Studio 2022** with the **Desktop development with C++** workload

## Import

```powershell
Import-Module ./scripts/PSReX
```

On import, the module automatically locates your Visual Studio installation via `vswhere` and initializes the VS Developer Shell environment. If `$env:VSCMD_VER` is already set (i.e. you launched from a Developer PowerShell prompt), this step is skipped.

## Command Reference

| Command | Alias | Description |
|---------|-------|-------------|
| `Invoke-ReXSetup` | `rex-setup` | One-time developer environment setup (hooks, VS profile, toolchain check) |
| `Invoke-ReXConfigure` | `rex-configure` | Run `cmake --preset` to configure the project |
| `Invoke-ReXBuild` | `rex-build` | Build the project (`cmake --build`) for a given configuration |
| `Invoke-ReXTest` | `rex-test` | Run tests via `ctest --preset` |
| `Invoke-ReXInstall` | `rex-install` | Install all three build configurations (Debug, Release, RelWithDebInfo) |
| `Invoke-ReXFormat` | `rex-format` | Format C/C++ files with `clang-format` (modified, all, or specific files) |
| `Invoke-ReXLint` | `rex-lint` | Run `clang-tidy` on source files using `compile_commands.json` |

## Setup

Run `rex-setup` once after cloning the repo. It performs three things:

1. **Pre-commit hook** -- installs `.git/hooks/pre-commit` pointing at `scripts/git/hook-pre-commit.ps1`
2. **VS Developer profile** -- copies `scripts/vs/rexglue-devprompt.ps1` into `.vs/`
3. **Toolchain verification** -- checks for required tools (`pwsh`, `clang++`, `clang-format`, `cmake`, `ninja`) and optional tools (`clang-tidy`, `cmake-format`), reporting versions and warnings

## Typical Workflow

```powershell
Import-Module ./scripts/PSReX

rex-setup                # one-time: hooks, profile, toolchain check
rex-configure            # cmake --preset (auto-detected)
rex-build                # build the project
rex-test                 # run tests
rex-format               # format changed files
```

## Environment Variables

| Variable | Purpose |
|----------|---------|
| `REXGLUE_ROOT` | Override repository root detection (default: `git rev-parse --show-toplevel`) |
| `REXGLUE_PRESET` | Override CMake preset selection (default: auto-detected as `win-amd64`, `win-arm64`, or `linux-amd64`) |
