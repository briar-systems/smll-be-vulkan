[smll_be_vk](README.md) / **sdpa_tile64**

# smll_be_vk.sdpa_tile64

Vulkan 1.1 FlashAttention-2 tiled SDPA for head depths up to 64 (40 KiB SMEM, vectorized LDS.128)

each 256-thread workgroup covers BR = 64 query rows and BC = 64 keys per iteration (ty = 0..15 owns 4 query rows,
tx = 0..15 owns 4 consecutive keys in QK^T and 4 consecutive output columns in PV). all hot-loop staging, reductions,
and barriers are inlined with 100% f32x4 shared transfers so SPIR-V emits zero function calls and zero spills

Source: [`src/sdpa_tile64.mach`](../../src/sdpa_tile64.mach)

| Functions | |
| :--- | :--- |
| [`single`](#single), [`mixed`](#mixed) | |

---

## Functions

### single

```mach
#[relax("float-contract")]
#[gpu.stage("compute")]
#[gpu.workgroup(256, 1, 1)]
pub fun single()
```

### mixed

```mach
#[relax("float-contract")]
#[gpu.stage("compute")]
#[gpu.workgroup(256, 1, 1)]
pub fun mixed()
```

