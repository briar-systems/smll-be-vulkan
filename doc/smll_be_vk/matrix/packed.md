[smll_be_vk](../README.md) / [matrix](README.md) / **packed**

# smll_be_vk.matrix.packed

products of 16-bit activations with packed four-bit or eight-bit weights on cooperative matrices

each workgroup processes one quantization block of P.GROUP (32) weights per K step, unpacking weights directly into the
shared memory slab defined by block.mach (no extra workgroup memory). activations reuse block.mach's staging, fragment
loads, MMA accumulation and epilogue strip flushing

Source: [`src/matrix/packed.mach`](../../../src/matrix/packed.mach)

| Functions | |
| :--- | :--- |
| [`block_packed_large`](#block_packed_large) | large packed tile: 2 x 4 subgroups (8 total), each 4 x 2 MMA -> (8*high) x (8*wide) output tile, BK = 2*deep (32) |
| [`block_packed_small`](#block_packed_small) | small packed tile: 2 x 2 subgroups (4 total), each 2 x 2 MMA -> (4*high) x (4*wide) output tile, BK = 2*deep (32) |

---

## Functions

### block_packed_large

```mach
#[relax("float-contract")]
pub fun block_packed_large[Left, Right, Sum, Elem](high: u32, wide: u32, deep: u32)
```

large packed tile: 2 x 4 subgroups (8 total), each 4 x 2 MMA -> (8*high) x (8*wide) output tile, BK = 2*deep (32)

### block_packed_small

```mach
#[relax("float-contract")]
pub fun block_packed_small[Left, Right, Sum, Elem](high: u32, wide: u32, deep: u32)
```

small packed tile: 2 x 2 subgroups (4 total), each 2 x 2 MMA -> (4*high) x (4*wide) output tile, BK = 2*deep (32)

