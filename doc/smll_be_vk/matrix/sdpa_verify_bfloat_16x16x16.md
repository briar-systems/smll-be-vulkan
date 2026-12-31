[smll_be_vk](../README.md) / [matrix](README.md) / **sdpa_verify_bfloat_16x16x16**

# smll_be_vk.matrix.sdpa_verify_bfloat_16x16x16

cooperative-matrix 16x16x16 speculative verification SDPA shader in bfloat16

Source: [`src/matrix/sdpa_verify_bfloat_16x16x16.mach`](../../../src/matrix/sdpa_verify_bfloat_16x16x16.mach)

| Functions | |
| :--- | :--- |
| [`coop_verify_64`](#coop_verify_64), [`coop_verify_128`](#coop_verify_128), [`coop_verify_64_q32`](#coop_verify_64_q32), [`coop_verify_128_q32`](#coop_verify_128_q32) | |

---

## Functions

### coop_verify_64

```mach
#[relax("float-contract")]
#[gpu.stage("compute")]
#[gpu.workgroup(lanes, GROUPS, 1)]
pub fun coop_verify_64()
```

### coop_verify_128

```mach
#[relax("float-contract")]
#[gpu.stage("compute")]
#[gpu.workgroup(lanes, GROUPS, 1)]
pub fun coop_verify_128()
```

### coop_verify_64_q32

```mach
#[relax("float-contract")]
#[gpu.stage("compute")]
#[gpu.workgroup(lanes, GROUPS, 1)]
pub fun coop_verify_64_q32()
```

### coop_verify_128_q32

```mach
#[relax("float-contract")]
#[gpu.stage("compute")]
#[gpu.workgroup(lanes, GROUPS, 1)]
pub fun coop_verify_128_q32()
```

