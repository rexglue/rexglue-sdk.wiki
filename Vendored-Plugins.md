Vendored plugins are optional subsystem implementations that ship with ReXGlue to provide a working compatibility path out of the box, without welding that implementation into the runtime. The host-facing contract stays public and replaceable; a vendored plugin is just one consumer of it.

## Current Inventory

| Plugin | Origin and purpose | Status |
|---|---|---|
| `rexgpu-xenos` | Xenia-derived generic Xenos GPU emulation, adapted to the ReXGPU `IGraphicsSystem` boundary and D3D12/Vulkan hosts | Optional, experimental translation plugin |

The plugin is loaded dynamically and staged only when requested. Applications do not need to link or initialize it when they use title-specific [[Native Rendering]]. The ABI and lifecycle contract are documented in [[Graphics Translation Layer]].

"Plugins" is plural because the architecture leaves room for more; today the SDK ships just this one.

## Development Direction

ReXGlue's principal development surface is the static-recompilation workflow surrounding a title:

- runtime, kernel, memory, and filesystem correctness;
- rapid and explicit host translation layers;
- SDL windowing, audio, and input integration;
- code-generation quality and diagnostics;
- stronger typed, raw, and mid-function hooking capabilities; and
- lower-friction native-rendering integration.

The objective is to make title behavior straightforward to identify, interpose, and translate into modern host APIs. A narrow title-specific translation frequently provides a clearer and more efficient result than extending a universal emulation subsystem to cover behavior the title never exercises.

## Xenos Maintenance Boundary

The vendored Xenos emulator remains useful as a reference implementation, compatibility path, and source of shared hardware definitions. It is not the principal target of feature development and should not be interpreted as a commitment to comprehensive Xenia parity, uniform title compatibility, or equivalent performance across host backends.

Work that keeps it building, fixes a critical integration defect, or improves the public graphics boundary remains welcome. Broadly expanding generic Xenos emulation, however, takes a back seat to runtime, translation-layer, and hook improvements that make native rendering easier to implement and maintain.

Reusable Xenos enumerations, texture-layout calculations, and conversion primitives remain public through [[Xenos Helpers]] even when the plugin is absent.

## Integration Principle

Do not couple application code to a vendored implementation merely because it is available. Depend on `RuntimeConfig`, `IGraphicsSystem`, `Window`, audio and input interfaces, and hook contracts at the narrowest practical boundary. This keeps the title integration intelligible and permits the translation strategy to evolve without replacing the runtime.
