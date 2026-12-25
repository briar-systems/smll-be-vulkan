[smll_be_vk](README.md) / **paged**

# smll_be_vk.paged

opt-in Vulkan paged-KV decode attention hook for smll.models.llama_batch

Source: [`src/paged.mach`](../../src/paged.mach)

| Type | | |
| :--- | :--- | :--- |
| [`Paged`](#paged) | `rec` | compiled paged-KV decode attention kernels owned by the caller |

| Functions | |
| :--- | :--- |
| [`open`](#open) | compile the paged-KV decode attention kernels on a Vulkan device |
| [`close`](#close) | release both compiled paged-KV kernels and clear the record |
| [`decode`](#decode) | build a DecodeAttention hook backed by compiled paged-KV kernels |

---

## Types

### Paged

```mach
pub rec Paged {
    attend:  smll.backend.Kernel;
    combine: smll.backend.Kernel;
}
```

compiled paged-KV decode attention kernels owned by the caller

| Field | Type | |
| :--- | :--- | :--- |
| `attend` | `smll.backend.Kernel` | main FlashDecoding kernel over paged KV blocks |
| `combine` | `smll.backend.Kernel` | split-K reduction kernel used when splits > 1 |

## Functions

### open

```mach
pub fun open(d: *smll.backend.Device, out: *Paged) u1
```

compile the paged-KV decode attention kernels on a Vulkan device

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan device |
| `out` | receives the compiled kernels on success, left cleared on failure |
| **returns** | one on success, zero otherwise |

### close

```mach
pub fun close(p: *Paged)
```

release both compiled paged-KV kernels and clear the record

| Parameter | |
| :--- | :--- |
| `p` | kernel pair to release, nil safe |

### decode

```mach
pub fun decode(p: *Paged) smll.models.llama_batch.DecodeAttention
```

build a DecodeAttention hook backed by compiled paged-KV kernels

| Parameter | |
| :--- | :--- |
| `p` | compiled kernel pair that must outlive the Batch using the returned hook |
| **returns** | hook to assign to Batch.decode |

