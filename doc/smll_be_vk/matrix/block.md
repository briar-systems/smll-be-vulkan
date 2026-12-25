[smll_be_vk](../README.md) / [matrix](README.md) / **block**

# smll_be_vk.matrix.block

products of 16-bit operands by cooperative matrices of any size, staged through workgroup memory

each workgroup stages slabs of both operands as packed u32 pairs into shared memory (needing no 16-bit shared-memory
capability) and computes its output tile across multiple subgroups. when split == 0 the subgroups settle their f32 sums
directly to the output through shared memory in the same pass; when split != 0 they write unpadded f32 partial sums to
scratch for settle.mach to reduce across K splits

Source: [`src/matrix/block.mach`](../../../src/matrix/block.mach)

| Type | | |
| :--- | :--- | :--- |
| [`Quads`](#quads) | `rec` | 128-bit vector views of 8 consecutive 16-bit elements |
| [`Sums`](#sums) | `rec` | f32 partial sums written to scratch in split-K mode |
| [`Tile`](#tile) | `rec` | swizzled tile coordinate in the output grid for L2 cache locality |

| Functions | |
| :--- | :--- |
| [`load_sh`](#load_sh), [`multiply_add`](#multiply_add), [`store_sh`](#store_sh) | |
| [`stage_a`](#stage_a) | stage a BM x BK slab of A into sh[0..] as packed u32 pairs |
| [`frag_a`](#frag_a) | load one Left cooperative matrix from shared memory at tile row r and K offset kk |
| [`flush_strip`](#flush_strip) | flush one strip of WG_M * high rows x BN columns from shared memory to scratch or output |
| [`tile_coord`](#tile_coord) | |
| [`block_large`](#block_large) | large tile: 2 x 4 subgroups (8 total), each 4 x 2 MMA -> (8*high) x (8*wide) output tile, BK = 2*deep |
| [`block_small`](#block_small) | small tile: 2 x 2 subgroups (4 total), each 2 x 2 MMA -> (4*high) x (4*wide) output tile, BK = 4*deep |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `ROWS` | `u32` | `0` |  |
| `COLUMNS` | `u32` | `1` |  |
| `PAD` | `u32` | `4` | u32 padding per shared row for 16-byte alignment and bank-conflict avoidance |

## Variables

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `left_q` | `Quads` |  |  |
| `sums` | `Sums` |  |  |
| `subgroup` | `u32` |  | the driver divides a workgroup among its subgroups as it likes, so local ids do not tell which this is |
| `sh` | `[L.STAGED]u32` |  | slabs of both operands, then strips of sums |
| `lanes` | `u32` | `32` | invocations of a subgroup |
| `split` | `u32` | `0` | nonzero when writing f32 partial sums for split-K reduction instead of settling directly to the output |

## Types

### Quads

```mach
pub rec Quads {
    values: []u32x4;
}
```

128-bit vector views of 8 consecutive 16-bit elements

### Sums

```mach
pub rec Sums {
    data: []f32;
}
```

f32 partial sums written to scratch in split-K mode

### Tile

```mach
pub rec Tile {
    x: u32;
    y: u32;
}
```

swizzled tile coordinate in the output grid for L2 cache locality

## Functions

### load_sh

```mach
#[intrinsic("spirv", "core", "OpCooperativeMatrixLoadKHR")]
pub fun load_sh[M](from: *u32, layout: u32, stride: u32) M
```

### multiply_add

```mach
#[intrinsic("spirv", "core", "OpCooperativeMatrixMulAddKHR")]
pub fun multiply_add[Left, Right, Sum](a: Left, b: Right, sum: Sum) Sum
```

### store_sh

```mach
#[intrinsic("spirv", "core", "OpCooperativeMatrixStoreKHR")]
pub fun store_sh[Sum](to: *u32, sum: Sum, layout: u32, stride: u32)
```

### stage_a

```mach
#[relax("float-contract")]
pub fun stage_a(bm: u32, bk: u32, total_threads: u32, a_base: u32, r0: u32, k: u32, k_end: u32)
```

stage a BM x BK slab of A into sh[0..] as packed u32 pairs

### frag_a

```mach
#[relax("float-contract")]
pub fun frag_a[Left](bm: u32, bk: u32, r: u32, kk: u32) Left
```

load one Left cooperative matrix from shared memory at tile row r and K offset kk

### flush_strip

```mach
#[relax("float-contract")]
pub fun flush_strip(high: u32, wg_m: u32, sg_m: u32, bn: u32, mi: u32, total_threads: u32, r0: u32, c0: u32, i0: u32, y_base: u32, batch_idx: u32, sp: u32)
```

flush one strip of WG_M * high rows x BN columns from shared memory to scratch or output

### tile_coord

```mach
#[relax("float-contract")]
pub fun tile_coord() Tile
```

### block_large

```mach
#[relax("float-contract")]
pub fun block_large[Left, Right, Sum](high: u32, wide: u32, deep: u32)
```

large tile: 2 x 4 subgroups (8 total), each 4 x 2 MMA -> (8*high) x (8*wide) output tile, BK = 2*deep

### block_small

```mach
#[relax("float-contract")]
pub fun block_small[Left, Right, Sum](high: u32, wide: u32, deep: u32)
```

small tile: 2 x 2 subgroups (4 total), each 2 x 2 MMA -> (4*high) x (4*wide) output tile, BK = 4*deep

