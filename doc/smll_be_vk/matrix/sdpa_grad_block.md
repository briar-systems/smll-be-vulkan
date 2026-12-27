[smll_be_vk](../README.md) / [matrix](README.md) / **sdpa_grad_block**

# smll_be_vk.matrix.sdpa_grad_block

Vulkan 1.3 cooperative-matrix 16x16x16 backward FlashAttention-2 kernels for 16-bit operands (D \<= 64)

coop_dkv_64 handles BC = 64 keys x BR = 32 queries across 4 subgroups (128 threads), and coop_dq_64 handles
BR = 64 queries x BC = 32 keys across 4 subgroups (128 threads), fitting in 19.5 KiB SMEM with zero local arrays.
P and dS are split into hi + lo 16-bit terms so Tensor Core backward products retain binary32 accuracy

Source: [`src/matrix/sdpa_grad_block.mach`](../../../src/matrix/sdpa_grad_block.mach)

| Functions | |
| :--- | :--- |
| [`coop_dkv_64`](#coop_dkv_64) | cooperative-matrix 16x16x16 backward dK and dV kernel (BC = 64 keys, BR = 32 queries, 128 threads) preserve NoContraction to match main and avoid Tensor Core scheduling/register regressions on unbiased backward |
| [`coop_dq_64`](#coop_dq_64) | cooperative-matrix 16x16x16 backward dQ kernel (BR = 64 queries, BC = 32 keys, 128 threads) preserve NoContraction to match main and avoid Tensor Core scheduling/register regressions on unbiased backward |

---

## Variables

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `lanes` | `u32` | `32` |  |

## Functions

### coop_dkv_64

```mach
pub fun coop_dkv_64[Left, Right, Sum, Elem]()
```

cooperative-matrix 16x16x16 backward dK and dV kernel (BC = 64 keys, BR = 32 queries, 128 threads)
preserve NoContraction to match main and avoid Tensor Core scheduling/register regressions on unbiased backward

### coop_dq_64

```mach
pub fun coop_dq_64[Left, Right, Sum, Elem]()
```

cooperative-matrix 16x16x16 backward dQ kernel (BR = 64 queries, BC = 32 keys, 128 threads)
preserve NoContraction to match main and avoid Tensor Core scheduling/register regressions on unbiased backward

