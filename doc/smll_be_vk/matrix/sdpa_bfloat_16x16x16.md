[smll_be_vk](../README.md) / [matrix](README.md) / **sdpa_bfloat_16x16x16**

# smll_be_vk.matrix.sdpa_bfloat_16x16x16

cooperative-matrix 16x16x16 FlashAttention-2 shaders in bfloat16

Source: [`src/matrix/sdpa_bfloat_16x16x16.mach`](../../../src/matrix/sdpa_bfloat_16x16x16.mach)

| Functions | |
| :--- | :--- |
| [`coop_64_entry`](#coop_64_entry), [`coop_128_entry`](#coop_128_entry) | |

---

## Functions

### coop_64_entry

```mach
#[relax("float-contract")]
#[gpu.stage("compute")]
#[gpu.workgroup(lanes, GROUPS, 1)]
pub fun coop_64_entry()
```

### coop_128_entry

```mach
#[relax("float-contract")]
#[gpu.stage("compute")]
#[gpu.workgroup(lanes, GROUPS, 1)]
pub fun coop_128_entry()
```

