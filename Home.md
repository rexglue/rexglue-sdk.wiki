ReXGlue is an experimental SDK for static recompilation of Xbox 360 executables. It provides the tooling and runtime components required to analyze a title, emit native C++, interpose on recompiled behavior, and translate the title's platform dependencies onto modern hosts.

The architecture is deliberately translation-oriented. Windowing, audio, input, and graphics are narrow host-facing layers rather than inseparable emulator subsystems. Projects may retain a generic implementation where it is useful and replace it with title-specific hooks or native compatibility where a direct translation is clearer.

This is early-stage software. Expect rough edges, incomplete implementations, and things that don't quite work yet.

> [!IMPORTANT]
>
> This is **not** a turnkey solution for running Xbox 360 games. It is **not** an alternative to Xenia.
>
> Using this SDK requires advanced knowledge of Xbox 360 internals, PowerPC architecture, and emulation concepts. You will spend significant time manually specifying function boundaries, providing missing kernel imports, and iterating on codegen output. If you want to play Xbox 360 games, use [Xenia](https://github.com/xenia-project/xenia).
>
> ReXGlue is experimental and pre-1.0. APIs and CLI behavior may change between releases without notice.

## How ReXGlue Relates to Xenia

ReXGlue's runtime is derived from [Xenia](https://github.com/xenia-project/xenia)'s emulator core. The kernel object model, memory layout, threading primitives, and many subsystem interfaces derive from Xenia's codebase. If you've worked with emulation layers, you will recognize the structure.

**That is where the similarity ends.** ReXGlue is a fundamentally different kind of project. Xenia is a dynamic emulator that JIT-compiles PPC instructions at runtime. ReXGlue converts selected binaries to native C++ ahead of time. Nearly every subsystem has been reworked, reduced, or replaced for this model. Xenia's `Processor` has been stripped of its JIT and replaced by `FunctionDispatcher`, a thin guest-address-to-host-function mapping layer. The codegen pipeline, hook system, translation boundaries, and build integration are ReXGlue-specific.

The Xenia-derived Xenos implementation survives as an optional [[vendored plugin|Vendored Plugins]]. It is a compatibility path, not the organizing principle of the SDK or the principal focus of graphics development.

This is not a fork you can run games with. It is a development SDK for people who want to build standalone native ports of individual titles, one function at a time.

For detailed comparisons of specific subsystems, see:

- [[Runtime Architecture Overview]]: subsystem hierarchy, initialization sequence, FunctionDispatcher, ExportResolver
- [[Kernel State & Objects]]: side-by-side comparison table, function dispatch, module loading differences
- [[Codegen Pipeline Overview]]: why static recompilation over JIT, design rationale
- [[Graphics Translation Layer]]: ReXGPU ABI, injected graphics systems, presentation, and native translation
- [[Vendored Plugins]]: optional implementations and current development priorities

## Audience

This wiki is for SDK developers building recompiled game projects and contributors to the SDK itself.

It assumes familiarity with C++, CMake, and low-level systems programming.

## Quick Links

- [[Getting Started]]: prerequisites, installation, first build
- [[Contributing]]: code style, build instructions, PR workflow
- [[ReXApp]]: windowed application lifecycle and extension hooks
- [[Achievements]]: catalog, persistence, overlays, and title-native integration
- [[Windowing Layer]], [[Audio]], and [[Input]]: the three SDL translation layers
- [[Native Rendering]]: hook-driven, title-specific graphics translation

## Status

**v0.10.x API floor** (active development). Core codegen, runtime, kernel, memory, VFS, SDL translation layers, achievements, ReXGPU loading, and native-renderer integration are functional. Current work prioritizes faster title translation, stronger hooks, and lower-friction native rendering. Generic Xenos emulation remains optional and experimental. ReXGlue is pre-1.0; public APIs may change between minor releases.

See the sidebar for full documentation coverage.
