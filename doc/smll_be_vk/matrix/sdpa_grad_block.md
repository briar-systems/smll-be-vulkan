[smll_be_vk](../README.md) / [matrix](README.md) / **sdpa_grad_block**

# smll_be_vk.matrix.sdpa_grad_block

Vulkan 1.3 cooperative-matrix 16x16x16 backward FlashAttention-2 kernels for 16-bit operands (D \<= 64)

coop_dkv_64 handles BC = 64 keys x BR = 32 queries across 4 subgroups (128 threads), and coop_dq_64 handles
BR = 64 queries x BC = 32 keys across 4 subgroups (128 threads), fitting in 19.5 KiB SMEM with zero local arrays.
P and dS are split into hi + lo 16-bit terms so Tensor Core backward products retain binary32 accuracy

Source: [`src/matrix/sdpa_grad_block.mach`](../../../src/matrix/sdpa_grad_block.mach)

| Type | | |
| :--- | :--- | :--- |
| [`Plain`](#plain) | `rec` |  |
| [`Biased`](#biased) | `rec` |  |
| [`Packed`](#packed) | `rec` | causal self-attention with one u32 document start per query row at binding 7 |

| Functions | |
| :--- | :--- |
| [`coop_dkv_64`](#coop_dkv_64) | cooperative-matrix 16x16x16 backward dK and dV kernel (BC = 64 keys, BR = 32 queries, 128 threads) |
| [`coop_dq_64`](#coop_dq_64) | cooperative-matrix 16x16x16 backward dQ kernel (BR = 64 queries, BC = 32 keys, 128 threads) |

---

## Variables

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `lanes` | `u32` | `32` |  |

## Types

### Plain

```mach
pub rec Plain {
    pad: u8;
}
```

### Biased

```mach
pub rec Biased {
    pad: u8;
}
```

### Packed

```mach
pub rec Packed {
    pad: u8;
}
```

causal self-attention with one u32 document start per query row at binding 7

rows and keys coincide, visible is one and the row and key strides are one and zero.
starts repeat or advance to the current row, so key k sees rows from k up to the next start

| Field | Type | |
| :--- | :--- | :--- |
| `pad` | `u8` | unused mode marker |

## Functions

### coop_dkv_64

```mach
#[relax("float-contract")]
pub fun coop_dkv_64[Left, Right, Sum, Elem, Mode]()
```

cooperative-matrix 16x16x16 backward dK and dV kernel (BC = 64 keys, BR = 32 queries, 128 threads)

### coop_dq_64

```mach
#[relax("float-contract")]
pub fun coop_dq_64[Left, Right, Sum, Elem, Mode]()
```

cooperative-matrix 16x16x16 backward dQ kernel (BR = 64 queries, BC = 32 keys, 128 threads)

