ReXGlue's public type and utility layer represents Xbox 360 endianness, guest addresses, and host mappings without conflating them with native host pointers. The principal headers are `<rex/types.h>` and `<rex/memory/utils.h>`.

## Scalar Types

`<rex/types.h>` defines fixed-width aliases in `namespace rex`. Scalar, big-endian, mapped-pointer, and legacy `ppc_ptr_t` aliases are also re-exported globally for generated-code compatibility; `guest_addr_t` and `host_addr_t` remain namespace-qualified.

| Alias | Type |
|---|---|
| `u8`, `u16`, `u32`, `u64` | Unsigned integers |
| `i8`, `i16`, `i32`, `i64` | Signed integers |
| `f32`, `f64` | IEEE-compatible floating point |
| `guest_addr_t` | 32-bit Xbox 360 virtual address |
| `host_addr_t` | Native `uintptr_t` |

Use `guest_addr_t` or `u32` for serialized guest addresses. Never store a native pointer in a guest-address field.

## Endian Storage

Xbox 360 guest structures are big-endian. `rex::endian_store<T, E>` stores the encoded representation and translates on read or assignment. The common aliases are:

```cpp
rex::be<T>       // big-endian stored value
rex::le<T>       // little-endian stored value
be_u16, be_u32, be_u64
be_i16, be_i32, be_i64
be_f32, be_f64
```

Use endian fields inside guest-layout structures:

```cpp
struct GuestHeader {
  rex::be<u32> size;
  rex::be<u16> flags;
  u8 version;
  u8 reserved;
};
static_assert_size(GuestHeader, 8);
```

Conversion is implicit when reading a field and automatic when assigning a host-order value. The object still occupies exactly `sizeof(T)` bytes and may therefore participate in layout-checked guest structures.

## `MappedPtr<T>`

`rex::MappedPtr<T>` carries two correlated values:

- the translated host pointer used for native access; and
- the original 32-bit guest virtual address.

It is the canonical parameter representation for hooks and kernel exports receiving guest pointers.

```cpp
u32 Process(rex::MappedPtr<GuestHeader> header) {
  if (!header) {
    return X_ERROR_INVALID_PARAMETER;
  }
  const u32 guest_va = header.guest_address();
  const u32 size = header->size;
  return size ? guest_va : 0;
}
```

The wrapper supports pointer arithmetic, dereference, `host_address()`, `guest_address()`, typed reinterpretation, and zeroing. Specializations provide string views for guest `char` and `char16_t` strings. Compatibility aliases include `mapped_void`, `mapped_u32`, `mapped_f32`, `mapped_string`, `mapped_wstring`, and `ppc_ptr_t<T>`.

### Safety Boundary

`MappedPtr` is not an owning or bounds-checked smart pointer. It does not establish that:

- the guest range covers `sizeof(T)`;
- the mapping remains valid after the current operation;
- pointer arithmetic remains inside an allocation; or
- a null guest address was not synthesized with `from_host`.

Validation and lifetime remain the caller's responsibility. Prefer translation through the active `Memory` subsystem and reject invalid guest ranges before retaining a mapping.

## Byte Swapping

`rex::byte_swap` handles trivially copyable values of one, two, four, or eight bytes through `std::bit_cast` and `std::byteswap`.

`<rex/memory/utils.h>` adds bulk routines for:

- 16-, 32-, and 64-bit swapping;
- aligned and unaligned copies;
- 16-within-32 swapping; and
- generic `copy_and_swap<T>` selection.

Use bulk routines for textures, audio, file data, and other substantial guest buffers. Use `rex::be<T>` for declarative structure fields.

## Unaligned Load and Store

`rex::memory::load<T>` and `store<T>` use `memcpy` and are safe for unaligned addresses. Their `load_and_swap` and `store_and_swap` variants translate endianness. String overloads process narrow and UTF-16 sequences.

These operations suit byte streams and packed formats where a typed C++ object cannot be safely placed at the source address.

## Host Virtual-Memory Utilities

`<rex/memory/utils.h>` also exposes low-level host operations for:

- page size and allocation granularity;
- fixed-address reserve/commit and release/decommit;
- page protection and protection queries;
- writable-executable-memory policy;
- file-mapping creation and view mapping; and
- aligned allocation and release.

These primitives underpin the SDK memory system. Application code should ordinarily use `rex::memory::Memory`, system heaps, or mapped-file abstractions instead of reserving guest-address ranges directly.

## Miscellaneous Utilities

The same header contains:

- aliasing-safe `Reinterpret` through `memcpy`;
- `hash_combine`;
- `low_address` for the low 32 bits of a host address; and
- `make_fourcc` and `fourcc_t` in host byte order.

Keep host utility code and guest-layout code conceptually separate. The former manipulates native mappings; the latter models serialized Xbox 360 state.
