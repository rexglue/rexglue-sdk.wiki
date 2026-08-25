This page covers the shortest path from zero to a building ReXGlue recompiled template.

## Prerequisites

### All Platforms

| Host | Required toolchain and platform packages |
|---|---|
| Windows | LLVM Clang 18+; Visual Studio 2022 with Desktop development with C++ is the conventional SDK and linker environment. |
| Linux | LLVM Clang 18+; `pkg-config`, X11/XCB development files, and Wayland client development files. Generated consumer presets currently name `clang-20` and `clang++-20`. |
| macOS | Xcode 16+ / AppleClang 16+; Intel and Apple Silicon are supported. |

### Windows

- [**Visual Studio 2022 Community Edition**](https://visualstudio.microsoft.com/vs/community/) with the **Desktop development with C++** workload, including:
  - **C++ Clang Compiler for Windows** (20.x or newer)
  - **MSBuild support for LLVM (clang-cl) toolset**

### Linux

- **Clang 20+**
- GTK3 development headers (`libgtk-3-dev` on Debian/Ubuntu)

### macOS

- **Apple Clang 16+**
- `brew` to `install cmake` and `ninja`

See [[SDK Install Modes]] for detailed install and discovery options.

## Install the SDK

Clone and build the SDK, then install it to a local prefix:

```bash
git clone --recursive https://github.com/rexglue/rexglue-sdk.git
cd rexglue-sdk
cmake --preset win-amd64          # or linux-amd64
cmake --build out/build/win-amd64 --target install
```

The preset installs beneath `out/install/<platform>` and registers the package in CMake's per-user package registry. Add that prefix's `bin` directory to `PATH`, or invoke `rexglue` by its absolute path.

Installed packages are the recommended consumer workflow. A project may instead set `REXSDK_DIR` to an SDK source tree. See [[SDK Install Modes]].

## Initialize a Project

Initialization requires a project name and an existing entrypoint XEX:

```bash
rexglue init \
  --project-name foobar \
  --project-root ./foobar \
  --xex-path /path/to/game/default.xex
```

`--game-root` defaults to the XEX's parent directory. Supply it explicitly when the entrypoint and guest DLLs share a larger asset root; `--scan-dll` discovers DLL modules below that root.

The command emits:

| File | Purpose |
|---|---|
| `CMakeLists.txt` | Minimal host target invoking `rexglue_setup_target` |
| `CMakePresets.json` | Windows, Linux, and macOS presets for AMD64 and ARM64 |
| `src/main.cpp` | SDL entrypoint declaration through `REX_DEFINE_APP` |
| `src/foobar_app.h` | Consumer-owned [[ReXApp]] subclass |
| `foobar_manifest.toml` | Entrypoint, module, path, and code-generation configuration |
| `generated/rexglue.cmake` | SDK-versioned, generator-owned integration logic |

The XEX path is normalized relative to the project when practical. Treat the manifest as source and `generated/` code as derived output.

## Run Code Generation

1. Edit `foobar_config.toml` to point `file_path` at your Xbox 360 XEX binary.
2. Run codegen via the CMake target:

```bash
cmake --build --preset win-amd64-debug --target foobar_codegen
```

3. Rebuild to pick up the generated sources:

```bash
cmake --build --preset win-amd64-debug
```

See [[rexglue CLI Configuration File]] for the full TOML reference, and [[rexglue CLI Commands]] for all command-line options.

> [!NOTE]
> Unresolved functions are expected. You will need to manually specify function boundaries in the [[TOML config|rexglue CLI Configuration File]], provide implementations for missing kernel imports (see [[Kernel State & Objects]]), and iteratively refine the output. This is not a push-button process. The [[codegen pipeline|Codegen Pipeline Overview]] reports unresolved calls as validation errors; use `--force` to generate output anyway and work through them incrementally.
