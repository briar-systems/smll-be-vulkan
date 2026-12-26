[smll_be_vk](README.md) / **sdpa_tile128**

# smll_be_vk.sdpa_tile128

Vulkan 1.1 FlashAttention-2 tiled SDPA for head depths up to 128 (36 KiB shared memory)

each 128-thread workgroup covers BR = 32 query rows and BC = 32 keys per iteration (ty = 0..7 owns 4 query rows,
tx = 0..15 owns 2 keys / 8 output columns). reverse wave-tail scheduling launches long causal blocks first

Source: [`src/sdpa_tile128.mach`](../../src/sdpa_tile128.mach)

| Functions | |
| :--- | :--- |
| [`single`](#single), [`mixed`](#mixed) | |

---

## Functions

### single

```mach
#[relax("float-contract")]
#[gpu.stage("compute")]
#[gpu.workgroup(128, 1, 1)]
pub fun single()
```

### mixed

```mach
#[relax("float-contract")]
#[gpu.stage("compute")]
#[gpu.workgroup(128, 1, 1)]
pub fun mixed()
```

