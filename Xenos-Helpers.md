`<rex/graphics/xenos.h>` is the SDK's shared vocabulary for the Xbox 360 Xenos GPU. It contains hardware encodings and conversion helpers used by the generic [[ReXGPU plugin|Graphics Translation Layer]] and by title-specific native renderers.

It is not a graphics backend and does not own device state.

## Hardware Definitions

The header defines strongly typed values for:

- shader stages and vertex export modes;
- primitive types, index formats, and tessellation modes;
- texture dimensions, formats, signs, filters, clamp modes, anisotropy, borders, and endianness;
- vertex formats and component counts;
- color/depth render-target formats and MSAA modes;
- comparison, stencil, blending, polygon, rasterization, and EDRAM modes;
- copy/resolve commands and sample selection;
- Xenos events and Type-3 packet opcodes.

Consumers should preserve the enum type while decoding hardware state and convert to host API values at a narrow renderer boundary. Treating these fields as untyped integers obscures invalid or unsupported encodings.

## Fetch Constants

The packed unions `xe_gpu_vertex_fetch_t`, `xe_gpu_texture_fetch_t`, and `xe_gpu_fetch_group_t` describe the guest fetch-constant layout. They expose fields such as:

- guest base and mip addresses;
- width, height, depth, pitch, and dimension;
- texture format, endianness, signs, swizzle, and exponent bias;
- minification, magnification, mip, anisotropic, and arbitrary filtering;
- clamp and border modes;
- mip range and packed-tail state.

These layouts are suitable for copying from the raw six-dword fetch constant and decoding without duplicating bit positions in a consumer project.

## Texture Geometry

The header centralizes Xenos texture constraints:

- 4 KiB subresource alignment;
- 32-by-32 tiled texture blocks;
- four-slice tiled depth granularity;
- linear row alignment;
- maximum 1D, 2D, cube, stack, and 3D dimensions;
- mip-count limits and tiled-coordinate granularities.

`<rex/graphics/pipeline/texture/util.h>` complements these declarations with texture extent and tiled-offset helpers. `<rex/graphics/pipeline/texture/conversion.h>` provides block copying and endian conversion.

Together they provide the geometry and addressing needed for:

- detiling guest textures into linear host staging buffers;
- populating tiled guest storage from host data when the consumer performs the inverse writes.

The supplied `texture_conversion::Untile` routine implements the first direction directly. The second direction is consumer logic built from the shared tiled-offset and layout calculations; there is currently no symmetric public `Tile` convenience routine.

## EDRAM and Resolve Helpers

The Xenos definitions include:

- the 80-by-16-sample EDRAM tile geometry;
- the 2,048-tile, 10 MiB EDRAM capacity;
- surface-pitch and base-tile calculations;
- render-target storage-format normalization;
- resolve alignment and extent limits;
- color-format bitwise-equivalence tests.

These values describe the guest hardware. A native renderer may approximate or virtualize EDRAM internally, but its resolve and aliasing behavior must remain compatible with the title.

## Numeric Conversion

The helper implementation provides conversions for Xenos-specific representations, including:

- piecewise-linear gamma;
- 7e3 floating-point color;
- 20e4 depth values;
- normalized 24-bit depth;
- GPU byte-order conversion.

Use these functions when exact guest representation matters. Host API format conversion alone is insufficient for formats with Xenos-specific encoding semantics.

## Packet Construction

`MakePacketType0`, `MakePacketType1`, `MakePacketType2`, and `MakePacketType3` construct command-stream headers. They are primarily useful to generic command processors, tests, and tooling. A title-specific renderer operating above the packet boundary may never call them.

## Consumer Pattern

A native renderer commonly uses the helpers as follows:

```cpp
namespace xe = rex::graphics::xenos;

xe::xe_gpu_texture_fetch_t fetch{};
std::memcpy(&fetch, raw_fetch_words, sizeof(fetch));

const xe::ClampMode clamp = fetch.clamp_x;
const xe::TextureFormat format = fetch.format;
const xe::Endian endian = fetch.endianness;
const u32 base_address =
    fetch.base_address << xe::kTextureSubresourceAlignmentBytesLog2;
```

Translate those typed values through application-defined host-backend conversion functions. Keep title-specific D3D structure layouts separate from generic Xenos definitions: the former describe one software interface; the latter describe the underlying hardware encoding.

Using these helpers does not couple a renderer to the vendored emulator. They are the reusable vocabulary at either side of the graphics translation boundary; the plugin's narrower maintenance posture is described in [[Vendored Plugins]].
