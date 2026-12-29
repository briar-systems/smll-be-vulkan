[smll_be_vk](README.md) / **byte**

# smll_be_vk.byte

native 8-bit storage kernels for fill, copy and gather with int32 indices

uses StorageBuffer8BitAccess for byte-addressed storage buffers while keeping all
arithmetic in 32-bit integers and f32 so the module never declares OpCapability Int8.
float-to-byte stores saturate and truncate toward zero, with NaN mapped to zero.
the three entry points stay binding-isolated on descriptor set 0 so no entry point
reaches both Bytes and Words bindings at (0, 0) or (0, 2).

Source: [`src/byte.mach`](../../src/byte.mach)

