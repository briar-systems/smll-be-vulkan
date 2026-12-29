[smll_be_vk](README.md) / **sdpa_grad_packed**

# smll_be_vk.sdpa_grad_packed

Vulkan 1.1 packed causal backward SDPA compute shaders for head depths up to 64

binding 7 holds u32 document starts per query row (bias2 = 1, bias3 = 0). Rows and keys coincide, visible = 1.
starts[0] = 0. Each subsequent start repeats the previous start or equals the current row.

Source: [`src/sdpa_grad_packed.mach`](../../src/sdpa_grad_packed.mach)

| Functions | |
| :--- | :--- |
| [`dkv_single`](#dkv_single) | compute packed causal dK and dV with f32 storage |
| [`dkv_mixed`](#dkv_mixed) | compute packed causal dK and dV with mixed storage |
| [`dq_single`](#dq_single) | compute packed causal dQ with f32 storage |
| [`dq_mixed`](#dq_mixed) | compute packed causal dQ with mixed storage |

---

## Functions

### dkv_single

```mach
#[relax("float-contract")]
#[gpu.stage("compute")]
#[gpu.workgroup(256, 1, 1)]
pub fun dkv_single()
```

compute packed causal dK and dV with f32 storage

### dkv_mixed

```mach
#[relax("float-contract")]
#[gpu.stage("compute")]
#[gpu.workgroup(256, 1, 1)]
pub fun dkv_mixed()
```

compute packed causal dK and dV with mixed storage

### dq_single

```mach
#[relax("float-contract")]
#[gpu.stage("compute")]
#[gpu.workgroup(256, 1, 1)]
pub fun dq_single()
```

compute packed causal dQ with f32 storage

### dq_mixed

```mach
#[relax("float-contract")]
#[gpu.stage("compute")]
#[gpu.workgroup(256, 1, 1)]
pub fun dq_mixed()
```

compute packed causal dQ with mixed storage

