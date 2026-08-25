Generated ReXGlue projects support two SDK discovery paths with the same `rex::` CMake targets: an installed package or an SDK source tree. Acquisition by clone, submodule, or download is separate from discovery.

## Installed package

An installed SDK is the recommended workstation and CI artifact. Build one architecture/configuration and invoke the install target:

```bash
cmake --preset mac-arm64
cmake --build --preset mac-arm64-release --target install
```

Substitute `win-amd64`, `win-arm64`, `linux-amd64`, `linux-arm64`, or `mac-amd64` as appropriate. Presets install beneath `out/install/<platform>` by default.

Installation writes the package to CMake's per-user package registry. Generated integration then uses:

```cmake
find_package(rexglue <generated-api-floor> QUIET CONFIG)
```

If `REXSDK_VERSION` is set, discovery requests that version exactly. Otherwise it requests the compatible API floor recorded in the generated integration.

### Selecting a non-registered install

Use standard CMake package controls:

```bash
cmake --preset mac-arm64-debug \
  -DCMAKE_PREFIX_PATH=/path/to/rexglue-sdk/out/install/mac-arm64
```

For a machine-local, persistent selection, add a distinct preset to gitignored `CMakeUserPresets.json`:

```json
{
  "version": 6,
  "configurePresets": [
    {
      "name": "local-sdk",
      "hidden": true,
      "cacheVariables": {
        "CMAKE_PREFIX_PATH": "/path/to/rexglue-sdk/out/install/mac-arm64"
      }
    },
    {
      "name": "local-mac-arm64-debug",
      "inherits": ["mac-arm64-debug", "local-sdk"]
    }
  ]
}
```

`rexglue_DIR` may identify the directory containing `rexglue-config.cmake` directly, but `CMAKE_PREFIX_PATH` is generally more portable.

## SDK source tree

Set `REXSDK_DIR` to the root of a complete SDK checkout:

```bash
cmake --preset mac-arm64-debug \
  -DREXSDK_DIR=/path/to/rexglue-sdk
```

The generated integration calls `add_subdirectory(REXSDK_DIR ...)`, so this mode builds the SDK in the consumer build graph. `REXSDK_DIR` denotes a source tree, not an install prefix.

This is useful for simultaneous SDK/consumer development because changes are compiled without a separate install operation. It also increases configure time and exposes the consumer to the precise state of that checkout.

### Git submodule

A submodule makes the source-tree revision explicit:

```bash
git submodule add https://github.com/rexglue/rexglue-sdk.git thirdparty/rexglue-sdk
git submodule update --init --recursive
cmake --preset mac-arm64-debug \
  -DREXSDK_DIR=thirdparty/rexglue-sdk
```

Commit both the gitlink and `.gitmodules`. CI must initialize recursive submodules before configuring.

### Downloaded source

FetchContent or another dependency manager may acquire the SDK, but generated projects still need `REXSDK_DIR` to reference the populated source directory before `generated/rexglue.cmake` is included. Do not also add the same SDK tree with `FetchContent_MakeAvailable`; that would attempt to add it to the CMake graph twice.

For reproducibility, pin a release tag or immutable commit and ensure recursive SDK submodules are populated.

## Version policy

`REXSDK_VERSION` is a cache variable consumed by generated integration:

```json
{
  "cacheVariables": {
    "REXSDK_VERSION": "0.10.0"
  }
}
```

An explicit value uses `find_package(... EXACT)` and applies only to installed-package discovery. Source-tree mode uses the selected checkout directly.

The SDK's public surface is still evolving. Pinning a compatible release or commit is prudent for production projects, especially when consuming the C++ [[ReXGPU ABI|Graphics Translation Layer]], generated CMake integration, or public structures used in guest-layout code.

## Switching SDKs safely

CMake caches both package paths and target configuration. When moving between an installed package and `REXSDK_DIR`, changing architecture, or replacing an SDK with an incompatible build, configure a fresh binary directory or remove the affected build directory. Do not rely on an existing cache to forget a previously resolved package.

`generated/rexglue.cmake` is generator-owned. Keep application policy in `CMakeLists.txt` or presets rather than editing it. `rexglue codegen` refreshes that integration file, but the current CLI has no `migrate` subcommand and codegen does not rewrite the manifest, presets, `CMakeLists.txt`, entrypoint, or application header. Review and regenerate those artifacts explicitly when their SDK templates change.
