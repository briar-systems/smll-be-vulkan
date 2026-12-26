[smll_be_vk](README.md) / **paged_attention**

# smll_be_vk.paged_attention

Vulkan 1.1 compute shaders for paged-KV FlashDecoding batched decode attention

block size is 16 positions. each workgroup handles one (split, kv-head tile, sequence) slice with 128 lanes (4 groups
of 32 lanes processing 4 positions per step) and online softmax over arbitrary head depth up to 256. for GQA models
with depth \<= 128, up to 4 query heads share each KV load inside one workgroup. uses only core Vulkan 1.1 u32/i32/f32
storage buffers, so 16-bit half and bfloat values are packed two per word without extensions

Source: [`src/paged_attention.mach`](../../src/paged_attention.mach)

| Functions | |
| :--- | :--- |
| [`attend`](#attend), [`combine`](#combine) | |

---

## Functions

### attend

```mach
#[relax("float-contract")]
#[gpu.stage("compute")]
#[gpu.workgroup(128, 1, 1)]
pub fun attend()
```

### combine

```mach
#[relax("float-contract")]
#[gpu.stage("compute")]
#[gpu.workgroup(128, 1, 1)]
pub fun combine()
```

