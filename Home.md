ReXGlue is an experimental SDK for static recompilation of Xbox 360 executables. Its goal is to provide an extensible, modular foundation for building and customizing recompiled game projects for educational and research purposes. It provides the tooling and runtime components needed to analyze, recompile, and run Xbox 360 binaries natively on modern platforms.

This is early-stage software. Expect rough edges, incomplete implementations, and things that don't quite work yet.

> [!IMPORTANT]
>
> This is **not** a turnkey solution for running Xbox 360 games. It is **not** an alternative to Xenia.
>
> Using this SDK requires advanced knowledge of Xbox 360 internals, PowerPC architecture, and emulation concepts. You will spend significant time manually specifying function boundaries, providing missing kernel imports, and iterating on codegen output. If you want to play Xbox 360 games, use [Xenia](https://xenia.jp).
>
> ReXGlue is experimental and pre-1.0. APIs and CLI behavior may change between releases without notice.

## Audience

This wiki is for SDK developers building recompiled game projects and contributors to the SDK itself.

It assumes familiarity with C++, CMake, and low-level systems programming.

## Quick Links

- [[Getting Started]]: prerequisites, installation, first build
- [[Contributing]]: code style, build instructions, PR workflow

## Status

**v0.3.x** (active development). Core codegen pipeline, runtime kernel, memory subsystem, and VFS are functional. Graphics, audio, and input backends are in flux.

See the sidebar for full documentation coverage.
