[smll_be_vk](README.md) / **conv**

# smll_be_vk.conv

convolutions tiled like products, one workgroup per block of maps and places

single, half, bfloat and mixed sweeps share the compact gpu.spec-parameterized single-buffered kernel using flat
scalar shared memory (8.7 KiB for high occupancy) and padded panels to avoid bank conflicts

Source: [`src/conv.mach`](../../src/conv.mach)

