[smll_be_vk](../README.md) / [matrix](README.md) / **block**

# smll_be_vk.matrix.block

products of 16-bit operands by cooperative matrices of any size, staged through workgroup memory

each workgroup stages slabs of both operands as packed u32 pairs into shared memory (needing no 16-bit shared-memory
capability) and computes its output tile across multiple subgroups. when split == 0 the subgroups settle their f32 sums
directly to the output through shared memory in the same pass; when split != 0 they write unpadded f32 partial sums to
scratch for settle.mach to reduce across K splits

Source: [`src/matrix/block.mach`](../../../src/matrix/block.mach)

| Functions | |
| :--- | :--- |
| [`block_large`](#block_large) | large tile: 2 x 4 subgroups (8 total), each 4 x 2 MMA -> (8*high) x (8*wide) output tile, BK = 2*deep |
| [`block_small`](#block_small) | small tile: 2 x 2 subgroups (4 total), each 2 x 2 MMA -> (4*high) x (4*wide) output tile, BK = 4*deep |

---

## Variables

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `lanes` | `u32` | `32` | invocations of a subgroup |

## Functions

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

