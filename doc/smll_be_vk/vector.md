[smll_be_vk](README.md) / **vector**

# smll_be_vk.vector

products without tiles, most of them one row through a matrix, read a vector of elements at a time

the invocations of a workgroup share its outputs, each summing inner elements of its own, and settle them after one
barrier

Source: [`src/vector.mach`](../../src/vector.mach)

