[smll_be_vk](README.md) / **conv**

# smll_be_vk.conv

convolutions tiled like products, one workgroup per block of maps and places

a slab of filters and of the source elements they meet is staged at a time, so no patch is ever stored

Source: [`src/conv.mach`](../../src/conv.mach)

