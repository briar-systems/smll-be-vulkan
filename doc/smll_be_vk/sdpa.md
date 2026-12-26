[smll_be_vk](README.md) / **sdpa**

# smll_be_vk.sdpa

Vulkan 1.1 SDPA kernels: general strided fallback and split-K GQA-4 warp-per-key FlashDecoding

Source: [`src/sdpa.mach`](../../src/sdpa.mach)

| Functions | |
| :--- | :--- |
| [`general`](#general) | general fallback handling arbitrary strides, arbitrary depths, aliasing, and mixed precisions |
| [`decode_combine`](#decode_combine) | combine split-K partial accumulators into final SDPA output (grid d2, d1, d0) |
| [`decode_64`](#decode_64), [`decode_128`](#decode_128) | |

---

## Functions

### general

```mach
#[relax("float-contract")]
#[gpu.stage("compute")]
#[gpu.workgroup(128, 1, 1)]
pub fun general()
```

general fallback handling arbitrary strides, arbitrary depths, aliasing, and mixed precisions

### decode_combine

```mach
#[relax("float-contract")]
#[gpu.stage("compute")]
#[gpu.workgroup(128, 1, 1)]
pub fun decode_combine()
```

combine split-K partial accumulators into final SDPA output (grid d2, d1, d0)

### decode_64

```mach
#[relax("float-contract")]
#[gpu.stage("compute")]
#[gpu.workgroup(128, 1, 1)]
pub fun decode_64()
```

### decode_128

```mach
#[relax("float-contract")]
#[gpu.stage("compute")]
#[gpu.workgroup(128, 1, 1)]
pub fun decode_128()
```

