[smll_be_vk](README.md) / **sdpa_grad**

# smll_be_vk.sdpa_grad

Vulkan 1.1 backward SDPA compute shaders for head depths up to 64

prep computes per-row D = dot(dY, Y) and reads saved lse (16 rows per 256-thread workgroup, 1 barrier).
dkv_single / dkv_mixed and dq_single / dq_mixed run 64x32 register-tiled passes with 256 threads in 48 KiB SMEM.
reduce_dkv sums per-query-head GQA dK/dV partials from scratch across 8 keys x 16 quads in 128 threads

Source: [`src/sdpa_grad.mach`](../../src/sdpa_grad.mach)

| Functions | |
| :--- | :--- |
| [`prep`](#prep) | compute per-row D = dot(dY, Y) and read saved lse (grid ceil(rows, 16), heads, batch, 256 threads) |
| [`reduce_dkv`](#reduce_dkv) | reduce per-query-head f32 dK/dV partials across GQA groups (grid ceil(keys, 8), kv_heads, batch, 128 threads) |
| [`dkv_single`](#dkv_single), [`dkv_mixed`](#dkv_mixed), [`dq_single`](#dq_single), [`dq_mixed`](#dq_mixed) | |

---

## Functions

### prep

```mach
#[relax("float-contract")]
#[gpu.stage("compute")]
#[gpu.workgroup(256, 1, 1)]
pub fun prep()
```

compute per-row D = dot(dY, Y) and read saved lse (grid ceil(rows, 16), heads, batch, 256 threads)

### reduce_dkv

```mach
#[relax("float-contract")]
#[gpu.stage("compute")]
#[gpu.workgroup(128, 1, 1)]
pub fun reduce_dkv()
```

reduce per-query-head f32 dK/dV partials across GQA groups (grid ceil(keys, 8), kv_heads, batch, 128 threads)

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

