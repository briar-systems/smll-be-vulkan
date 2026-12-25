[smll_be_vk](README.md) / **conv**

# smll_be_vk.conv

convolutions tiled like products, one workgroup per block of maps and places

single-precision sweeps dispatch separate single-buffered entry points per tile shape and staging layout using
flat scalar shared memory (8.7 KiB for high occupancy), zero in-loop function calls and strided bank-conflict-free
reads. half, bfloat and mixed sweeps share the compact gpu.spec-parameterized generic kernel

Source: [`src/conv.mach`](../../src/conv.mach)

