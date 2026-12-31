[smll_be_vk](../README.md) / **matrix**

# smll_be_vk.matrix

| Module | |
| :--- | :--- |
| [`bfloat_16x16x16`](bfloat_16x16x16.md) | products in bfloat by cooperative matrices of 16 rows, 16 contracted elements and 16 columns |
| [`bfloat_16x8x16`](bfloat_16x8x16.md) | products in bfloat by cooperative matrices of 16 rows, 16 contracted elements and 8 columns |
| [`bfloat_8x8x16`](bfloat_8x8x16.md) | products in bfloat by cooperative matrices of 8 rows, 16 contracted elements and 8 columns |
| [`block`](block.md) | products of 16-bit operands by cooperative matrices of any size, staged through workgroup memory |
| [`half_16x16x16`](half_16x16x16.md) | products in half by cooperative matrices of 16 rows, 16 contracted elements and 16 columns |
| [`half_16x8x16`](half_16x8x16.md) | products in half by cooperative matrices of 16 rows, 16 contracted elements and 8 columns |
| [`half_8x8x16`](half_8x8x16.md) | products in half by cooperative matrices of 8 rows, 16 contracted elements and 8 columns |
| [`packed`](packed.md) | products of 16-bit activations with packed four-bit or eight-bit weights on cooperative matrices |
| [`sdpa_bfloat_16x16x16`](sdpa_bfloat_16x16x16.md) | cooperative-matrix 16x16x16 FlashAttention-2 shader in bfloat16 |
| [`sdpa_block`](sdpa_block.md) | Vulkan 1.3 cooperative-matrix 16x16x16 FlashAttention-2 kernel for 16-bit Q, K, and V (D \<= 64) |
| [`sdpa_grad_bfloat_16x16x16`](sdpa_grad_bfloat_16x16x16.md) | cooperative-matrix 16x16x16 backward FlashAttention-2 shader in bfloat16 |
| [`sdpa_grad_bfloat_bias_16x16x16`](sdpa_grad_bfloat_bias_16x16x16.md) | cooperative-matrix 16x16x16 biased backward FlashAttention-2 shader in bfloat16 |
| [`sdpa_grad_bfloat_packed_16x16x16`](sdpa_grad_bfloat_packed_16x16x16.md) | cooperative-matrix 16x16x16 packed causal backward FlashAttention-2 shader in bfloat16 |
| [`sdpa_grad_block`](sdpa_grad_block.md) | Vulkan 1.3 cooperative-matrix 16x16x16 backward FlashAttention-2 kernels for 16-bit operands (D \<= 64) |
| [`sdpa_grad_half_16x16x16`](sdpa_grad_half_16x16x16.md) | cooperative-matrix 16x16x16 backward FlashAttention-2 shader in binary16 |
| [`sdpa_grad_half_bias_16x16x16`](sdpa_grad_half_bias_16x16x16.md) | cooperative-matrix 16x16x16 biased backward FlashAttention-2 shader in binary16 |
| [`sdpa_grad_half_packed_16x16x16`](sdpa_grad_half_packed_16x16x16.md) | cooperative-matrix 16x16x16 packed causal backward FlashAttention-2 shader in binary16 |
| [`sdpa_half_16x16x16`](sdpa_half_16x16x16.md) | cooperative-matrix 16x16x16 FlashAttention-2 shader in binary16 |
| [`sdpa_verify_bfloat_16x16x16`](sdpa_verify_bfloat_16x16x16.md) | cooperative-matrix 16x16x16 speculative verification SDPA shader in bfloat16 |
| [`sdpa_verify_block`](sdpa_verify_block.md) | Vulkan 1.3 cooperative-matrix 16x16x16 speculative verification SDPA kernel for 16-bit Q, K, and V |
| [`sdpa_verify_half_16x16x16`](sdpa_verify_half_16x16x16.md) | cooperative-matrix 16x16x16 speculative verification SDPA shader in binary16 |

