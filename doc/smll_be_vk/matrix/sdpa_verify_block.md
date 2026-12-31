[smll_be_vk](../README.md) / [matrix](README.md) / **sdpa_verify_block**

# smll_be_vk.matrix.sdpa_verify_block

Vulkan 1.3 cooperative-matrix 16x16x16 speculative verification SDPA kernel for 16-bit Q, K, and V

each 128-thread workgroup (4 subgroups of 32 lanes) evaluates up to BQ = 16 (query row, GQA head) pairs sharing one
KV head against tiles of BC = 64 keys. Q, K, and V stay packed in 16-bit storage in shared memory and both QK^T and
PV run on cooperative-matrix units with f32 accumulation. attention probabilities P are split into two 16-bit terms
P_hi + P_lo so Tensor Core P @ V retains near-binary32 precision across both binary16 and bfloat16 (matching
sdpa_block.mach). split-K writes partials compatible with sdpa.decode_combine

Source: [`src/matrix/sdpa_verify_block.mach`](../../../src/matrix/sdpa_verify_block.mach)

| Type | | |
| :--- | :--- | :--- |
| [`D64`](#d64) | `rec` |  |
| [`D128`](#d128) | `rec` |  |

| Functions | |
| :--- | :--- |
| [`coop_verify`](#coop_verify) | grid: (splits, q_tiles, batch * kv_heads) where q_tiles = ceil(group * rows, 16) |
| [`coop_verify_32`](#coop_verify_32) | grid: (splits, q_tiles, batch * kv_heads) where q_tiles = ceil(group * rows, 32) shares every staged K and V tile across 32 (query row, GQA head) pairs in 27.6 KiB SMEM |

---

## Variables

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `lanes` | `u32` | `32` |  |

## Types

### D64

```mach
pub rec D64 {
    dummy: u8;
}
```

### D128

```mach
pub rec D128 {
    dummy: u8;
}
```

## Functions

### coop_verify

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun coop_verify[Left, Right, Sum, Elem, Dim]()
```

grid: (splits, q_tiles, batch * kv_heads) where q_tiles = ceil(group * rows, 16)

### coop_verify_32

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun coop_verify_32[Left, Right, Sum, Elem, Dim]()
```

grid: (splits, q_tiles, batch * kv_heads) where q_tiles = ceil(group * rows, 32)
shares every staged K and V tile across 32 (query row, GQA head) pairs in 27.6 KiB SMEM

