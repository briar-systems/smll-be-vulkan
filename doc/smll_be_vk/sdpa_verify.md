[smll_be_vk](README.md) / **sdpa_verify**

# smll_be_vk.sdpa_verify

Vulkan 1.1 shared-KV multi-row speculative verification SDPA kernels

each 256-thread workgroup (ty = 0..15, tx = 0..15) evaluates up to 16 (query row, GQA head) pairs sharing one KV head
against tiles of BC = 16 keys. Q, K, and V are staged into XOR-swizzled f32x4 shared memory using vectorized 128-bit
loads for aligned single, half, and bfloat tensors. split-K writes partials compatible with sdpa.decode_combine

Source: [`src/sdpa_verify.mach`](../../src/sdpa_verify.mach)

| Functions | |
| :--- | :--- |
| [`verify_64`](#verify_64), [`verify_128`](#verify_128) | |

---

## Functions

### verify_64

```mach
#[relax("float-contract")]
#[gpu.stage("compute")]
#[gpu.workgroup(256, 1, 1)]
pub fun verify_64()
```

### verify_128

```mach
#[relax("float-contract")]
#[gpu.stage("compute")]
#[gpu.workgroup(256, 1, 1)]
pub fun verify_128()
```

