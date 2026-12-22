# smll_be_vk

Version 0.1.0.

| Artifact | Kind | Entry |
| :--- | :--- | :--- |
| `compute` | `module` | [`smll_be_vk.compute`](compute.md) |
| `tile` | `module` | [`smll_be_vk.tile`](tile.md) |
| `vector` | `module` | [`smll_be_vk.vector`](vector.md) |
| `smll_be_vk` | `static` | [`smll_be_vk.device`](device.md) |

| Module | |
| :--- | :--- |
| [`compute`](compute.md) | strided device kernels over rank-four output spaces sharing one descriptor layout |
| [`device`](device.md) | independent Vulkan compute devices |
| [`layout`](layout.md) | shared host and SPIR-V command encoding |
| [`operand`](operand.md) | operands of a device command as every kernel sees them: their bindings, storage formats and positions |
| [`region`](region.md) | free space of one memory block, kept as address-ordered runs that merge as regions return |
| [`tile`](tile.md) | tiled products, one workgroup per block of outputs |
| [`vector`](vector.md) | products without tiles, most of them one row through a matrix, read a vector of elements at a time |

Depends on `std`, `smll`, `vk`, `shader`.
