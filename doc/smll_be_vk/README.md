# smll_be_vk

Version 0.2.0.

| Artifact | Kind | Entry |
| :--- | :--- | :--- |
| `compute` | `module` | [`smll_be_vk.compute`](compute.md) |
| `tile` | `module` | [`smll_be_vk.tile`](tile.md) |
| `vector` | `module` | [`smll_be_vk.vector`](vector.md) |
| `conv` | `module` | [`smll_be_vk.conv`](conv.md) |
| `thin` | `module` | [`smll_be_vk.thin`](thin.md) |
| `pool` | `module` | [`smll_be_vk.pool`](pool.md) |
| `softmax` | `module` | [`smll_be_vk.softmax`](softmax.md) |
| `smll_be_vk` | `static` | [`smll_be_vk.device`](device.md) |

| Module | |
| :--- | :--- |
| [`bias`](bias.md) | the bias of a convolution, one term for each channel it writes, which joins a sum just before a kernel stores it |
| [`compute`](compute.md) | strided device kernels over rank-four output spaces sharing one descriptor layout |
| [`conv`](conv.md) | convolutions tiled like products, one workgroup per block of maps and places |
| [`device`](device.md) | independent Vulkan compute devices |
| [`layout`](layout.md) | shared host and SPIR-V command encoding |
| [`operand`](operand.md) | operands of a device command as every kernel sees them: their bindings, storage formats and positions |
| [`pool`](pool.md) | maxima of windows and their gradient, one invocation for a few places |
| [`region`](region.md) | free space of one memory block, kept as address-ordered runs that merge as regions return |
| [`softmax`](softmax.md) | rows of probabilities and their gradient |
| [`sweep`](sweep.md) | lower convolution and pooling commands to sweeps of filters over a source |
| [`thin`](thin.md) | convolutions with few filters for each source plane, one invocation for a map or four and a few places |
| [`tile`](tile.md) | tiled products, one workgroup per block of outputs |
| [`vector`](vector.md) | products without tiles, most of them one row through a matrix, read a vector of elements at a time |
| [`walk`](walk.md) | how the kernels of a convolution walk the sweep they are given, see Sweep in the layout |

Depends on `std`, `smll`, `vk`, `shader`.
