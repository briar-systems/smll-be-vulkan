# smll_be_vk

Version 0.24.2.

| Artifact | Kind | Entry |
| :--- | :--- | :--- |
| `compute` | `module` | [`smll_be_vk.compute`](compute.md) |
| `bytes` | `module` | [`smll_be_vk.bytes`](bytes.md) |
| `tile` | `module` | [`smll_be_vk.tile`](tile.md) |
| `vector` | `module` | [`smll_be_vk.vector`](vector.md) |
| `conv` | `module` | [`smll_be_vk.conv`](conv.md) |
| `thin` | `module` | [`smll_be_vk.thin`](thin.md) |
| `pool` | `module` | [`smll_be_vk.pool`](pool.md) |
| `softmax` | `module` | [`smll_be_vk.softmax`](softmax.md) |
| `settle` | `module` | [`smll_be_vk.settle`](settle.md) |
| `adam` | `module` | [`smll_be_vk.adam`](adam.md) |
| `quant` | `module` | [`smll_be_vk.quant`](quant.md) |
| `norm` | `module` | [`smll_be_vk.norm`](norm.md) |
| `winograd` | `module` | [`smll_be_vk.winograd`](winograd.md) |
| `paged_attention` | `module` | [`smll_be_vk.paged_attention`](paged_attention.md) |
| `rotate` | `module` | [`smll_be_vk.rotate`](rotate.md) |
| `dropout` | `module` | [`smll_be_vk.dropout`](dropout.md) |
| `select` | `module` | [`smll_be_vk.select`](select.md) |
| `sdpa` | `module` | [`smll_be_vk.sdpa`](sdpa.md) |
| `sdpa_verify` | `module` | [`smll_be_vk.sdpa_verify`](sdpa_verify.md) |
| `sdpa_tile64` | `module` | [`smll_be_vk.sdpa_tile64`](sdpa_tile64.md) |
| `sdpa_grad` | `module` | [`smll_be_vk.sdpa_grad`](sdpa_grad.md) |
| `sdpa_grad_bias` | `module` | [`smll_be_vk.sdpa_grad_bias`](sdpa_grad_bias.md) |
| `sdpa_grad_packed` | `module` | [`smll_be_vk.sdpa_grad_packed`](sdpa_grad_packed.md) |
| `sdpa_half_16x16x16` | `module` | [`smll_be_vk.matrix.sdpa_half_16x16x16`](matrix/sdpa_half_16x16x16.md) |
| `sdpa_bfloat_16x16x16` | `module` | [`smll_be_vk.matrix.sdpa_bfloat_16x16x16`](matrix/sdpa_bfloat_16x16x16.md) |
| `sdpa_verify_half_16x16x16` | `module` | [`smll_be_vk.matrix.sdpa_verify_half_16x16x16`](matrix/sdpa_verify_half_16x16x16.md) |
| `sdpa_verify_bfloat_16x16x16` | `module` | [`smll_be_vk.matrix.sdpa_verify_bfloat_16x16x16`](matrix/sdpa_verify_bfloat_16x16x16.md) |
| `sdpa_grad_half_16x16x16` | `module` | [`smll_be_vk.matrix.sdpa_grad_half_16x16x16`](matrix/sdpa_grad_half_16x16x16.md) |
| `sdpa_grad_bfloat_16x16x16` | `module` | [`smll_be_vk.matrix.sdpa_grad_bfloat_16x16x16`](matrix/sdpa_grad_bfloat_16x16x16.md) |
| `sdpa_grad_half_bias_16x16x16` | `module` | [`smll_be_vk.matrix.sdpa_grad_half_bias_16x16x16`](matrix/sdpa_grad_half_bias_16x16x16.md) |
| `sdpa_grad_half_packed_16x16x16` | `module` | [`smll_be_vk.matrix.sdpa_grad_half_packed_16x16x16`](matrix/sdpa_grad_half_packed_16x16x16.md) |
| `sdpa_grad_bfloat_bias_16x16x16` | `module` | [`smll_be_vk.matrix.sdpa_grad_bfloat_bias_16x16x16`](matrix/sdpa_grad_bfloat_bias_16x16x16.md) |
| `sdpa_grad_bfloat_packed_16x16x16` | `module` | [`smll_be_vk.matrix.sdpa_grad_bfloat_packed_16x16x16`](matrix/sdpa_grad_bfloat_packed_16x16x16.md) |
| `matrix_half_16x16x16` | `module` | [`smll_be_vk.matrix.half_16x16x16`](matrix/half_16x16x16.md) |
| `matrix_half_16x8x16` | `module` | [`smll_be_vk.matrix.half_16x8x16`](matrix/half_16x8x16.md) |
| `matrix_half_8x8x16` | `module` | [`smll_be_vk.matrix.half_8x8x16`](matrix/half_8x8x16.md) |
| `matrix_bfloat_16x16x16` | `module` | [`smll_be_vk.matrix.bfloat_16x16x16`](matrix/bfloat_16x16x16.md) |
| `matrix_bfloat_16x8x16` | `module` | [`smll_be_vk.matrix.bfloat_16x8x16`](matrix/bfloat_16x8x16.md) |
| `matrix_bfloat_8x8x16` | `module` | [`smll_be_vk.matrix.bfloat_8x8x16`](matrix/bfloat_8x8x16.md) |
| `p2p_reduce` | `module` | [`smll_be_vk.p2p_reduce`](p2p_reduce.md) |
| `smll_be_vk` | `static` | `smll_be_vk.lib.smll_be_vk` |

| Directory | |
| :--- | :--- |
| [`lib/`](lib/README.md) |  |
| [`matrix/`](matrix/README.md) |  |
| [`p2p/`](p2p/README.md) | in-process single-host Vulkan peer-to-peer transport implementing smll.dist.Group |

| Module | |
| :--- | :--- |
| [`adam`](adam.md) | fused Adam/AdamW parameter update and overflow check over strided rank-four tensors |
| [`bias`](bias.md) | the bias of a convolution, one term for each channel it writes, which joins a sum just before a kernel stores it |
| [`bytes`](bytes.md) | native byte fill, copy and gather |
| [`compute`](compute.md) | strided device kernels over rank-four output spaces sharing one descriptor layout |
| [`conv`](conv.md) | convolutions tiled like products, one workgroup per block of maps and places |
| [`cooperative`](cooperative.md) | optional compute features and built-in cooperative matrix selection |
| [`device`](device.md) | independent Vulkan compute devices |
| [`dropout`](dropout.md) | deterministic Philox4x32-10 dropout over logical row-major coordinates, single or packed 16-bit pairs |
| [`interop`](interop.md) | opt-in external memory and semaphore interop, pinning, and timeout quarantine |
| [`layout`](layout.md) | shared host and SPIR-V command encoding |
| [`norm`](norm.md) | row normalization (RMSNorm and LayerNorm) with one workgroup of 256 invocations per row |
| [`operand`](operand.md) | operands of a device command as every kernel sees them: their bindings, storage formats and positions |
| [`p2p`](p2p.md) | in-process single-host Vulkan peer-to-peer transport implementing smll.dist.Group |
| [`p2p_reduce`](p2p_reduce.md) | pure Vulkan 1.1 compute shader for peer-to-peer collective reductions |
| [`paged`](paged.md) | opt-in Vulkan paged-KV decode attention hook for smll.models.llama_batch |
| [`paged_attention`](paged_attention.md) | Vulkan 1.1 compute shaders for paged-KV FlashDecoding batched decode attention |
| [`pool`](pool.md) | maxima of windows and their gradient, one invocation for a few places |
| [`quant`](quant.md) | tiled products with packed four-bit (symmetric or scale+min) and eight-bit weights |
| [`region`](region.md) | free space of one memory block, kept as address-ordered runs that merge as regions return |
| [`rotate`](rotate.md) | paired rotary turn (RoPE) with one invocation per pair, or two neighbouring pairs per invocation for aligned 16-bit outputs |
| [`sdpa`](sdpa.md) | Vulkan 1.1 split-K GQA-4 warp-per-key FlashDecoding SDPA kernels |
| [`sdpa_common`](sdpa_common.md) | shared bindings and operand helpers for fused forward SDPA compute shaders |
| [`sdpa_grad`](sdpa_grad.md) | Vulkan 1.1 backward SDPA compute shaders for head depths up to 64 |
| [`sdpa_grad_bias`](sdpa_grad_bias.md) | Vulkan 1.1 biased backward SDPA compute shaders for head depths up to 64 |
| [`sdpa_grad_common`](sdpa_grad_common.md) | shared bindings and operand helpers for fused backward SDPA compute shaders |
| [`sdpa_grad_packed`](sdpa_grad_packed.md) | Vulkan 1.1 packed causal backward SDPA compute shaders for head depths up to 64 |
| [`sdpa_grad_tile`](sdpa_grad_tile.md) | shared 64x32 register-tiled backward SDPA helpers and kernels for head depths up to 64 |
| [`sdpa_tile64`](sdpa_tile64.md) | Vulkan 1.1 FlashAttention-2 tiled SDPA for head depths up to 64 (40 KiB SMEM, vectorized LDS.128) |
| [`sdpa_verify`](sdpa_verify.md) | Vulkan 1.1 shared-KV multi-row speculative verification SDPA kernels |
| [`select`](select.md) | rowwise argmax and top-k selection with one workgroup of 256 invocations per row or split part |
| [`settle`](settle.md) | reduce split-K partial sums left in scratch in single and store the outputs |
| [`softmax`](softmax.md) | rows of probabilities and their gradient |
| [`sweep`](sweep.md) | lower convolution and pooling commands to sweeps of filters over a source |
| [`thin`](thin.md) | convolutions with few filters for each source plane, one invocation for a map or four and a few places |
| [`tile`](tile.md) | tiled products, one workgroup per block of outputs |
| [`vector`](vector.md) | products without tiles, most of them one row through a matrix, read a vector of elements at a time |
| [`walk`](walk.md) | how the kernels of a convolution walk the sweep they are given, see Sweep in the layout |
| [`winograd`](winograd.md) | Winograd F(2x2, 3x3) transforms for 3x3 stride-1 pitch-1 convolutions |

Depends on `std`, `smll`, `vk`, `shader`.
