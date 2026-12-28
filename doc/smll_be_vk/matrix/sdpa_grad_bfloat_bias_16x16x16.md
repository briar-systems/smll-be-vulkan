[smll_be_vk](../README.md) / [matrix](README.md) / **sdpa_grad_bfloat_bias_16x16x16**

# smll_be_vk.matrix.sdpa_grad_bfloat_bias_16x16x16

cooperative-matrix 16x16x16 biased backward FlashAttention-2 shader in bfloat16

Source: [`src/matrix/sdpa_grad_bfloat_bias_16x16x16.mach`](../../../src/matrix/sdpa_grad_bfloat_bias_16x16x16.mach)

| Functions | |
| :--- | :--- |
| [`coop_dkv_64_entry`](#coop_dkv_64_entry), [`coop_dq_64_entry`](#coop_dq_64_entry) | |

---

## Functions

### coop_dkv_64_entry

```mach
#[relax("float-contract")]
#[gpu.stage("compute")]
#[gpu.workgroup(lanes, 4, 1)]
pub fun coop_dkv_64_entry()
```

### coop_dq_64_entry

```mach
#[relax("float-contract")]
#[gpu.stage("compute")]
#[gpu.workgroup(lanes, 4, 1)]
pub fun coop_dq_64_entry()
```

