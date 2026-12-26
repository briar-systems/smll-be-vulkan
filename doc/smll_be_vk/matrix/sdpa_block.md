[smll_be_vk](../README.md) / [matrix](README.md) / **sdpa_block**

# smll_be_vk.matrix.sdpa_block

Vulkan 1.3 cooperative-matrix 16x16x16 FlashAttention-2 kernels for 16-bit Q, K, and V

coop_64 handles D \<= 64 (Br = 64, Bc = 64) and coop_128 handles D \<= 128 (Br = 64, Bc = 32), both in 27.5 KiB shared
memory across 4 subgroups of 32 lanes (128 threads). attention probabilities P are split into two 16-bit terms P_hi + P_lo
so Tensor Core P @ V retains near-binary32 precision across both binary16 and bfloat16

Source: [`src/matrix/sdpa_block.mach`](../../../src/matrix/sdpa_block.mach)

| Functions | |
| :--- | :--- |
| [`coop_64`](#coop_64) | FlashAttention-2 with 16x16x16 cooperative matrices for D \<= 64 (Bc = 64) |
| [`coop_128`](#coop_128) | FlashAttention-2 with 16x16x16 cooperative matrices for D \<= 128 (Bc = 32) |

---

## Variables

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `lanes` | `u32` | `32` |  |

## Functions

### coop_64

```mach
#[relax("float-contract")]
pub fun coop_64[Left, Right, Sum, Elem]()
```

FlashAttention-2 with 16x16x16 cooperative matrices for D \<= 64 (Bc = 64)

### coop_128

```mach
#[relax("float-contract")]
pub fun coop_128[Left, Right, Sum, Elem]()
```

FlashAttention-2 with 16x16x16 cooperative matrices for D \<= 128 (Bc = 32)

