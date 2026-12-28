[smll_be_vk](README.md) / **sdpa_grad_bias**

# smll_be_vk.sdpa_grad_bias

Vulkan 1.1 biased backward SDPA compute shaders for head depths up to 64

dkv_single / dkv_mixed and dq_single / dq_mixed run 64x32 register-tiled passes with 256 threads in 48 KiB SMEM.

Source: [`src/sdpa_grad_bias.mach`](../../src/sdpa_grad_bias.mach)

| Functions | |
| :--- | :--- |
| [`dkv_single`](#dkv_single), [`dkv_mixed`](#dkv_mixed), [`dq_single`](#dq_single), [`dq_mixed`](#dq_mixed) | |

---

## Functions

### dkv_single

```mach
#[relax("float-contract")]
#[gpu.stage("compute")]
#[gpu.workgroup(256, 1, 1)]
pub fun dkv_single()
```

### dkv_mixed

```mach
#[relax("float-contract")]
#[gpu.stage("compute")]
#[gpu.workgroup(256, 1, 1)]
pub fun dkv_mixed()
```

### dq_single

```mach
#[relax("float-contract")]
#[gpu.stage("compute")]
#[gpu.workgroup(256, 1, 1)]
pub fun dq_single()
```

### dq_mixed

```mach
#[relax("float-contract")]
#[gpu.stage("compute")]
#[gpu.workgroup(256, 1, 1)]
pub fun dq_mixed()
```

