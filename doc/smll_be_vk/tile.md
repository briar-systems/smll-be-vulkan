[smll_be_vk](README.md) / **tile**

# smll_be_vk.tile

tiled products, one workgroup per block of outputs

non-aliased single-precision row-major (NN) products use dedicated double-buffered kernels with flat scalar A,
whole-vector f32x4 B (STS.128/LDS.128), u32x4 global loads, and a constant-bound inner K loop when the device
exposes at least 25.1 KiB of compute shared memory. all other layouts, precisions, integer products and smaller
devices share the generic blocked[T] entry point

Source: [`src/tile.mach`](../../src/tile.mach)

