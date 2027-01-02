[smll_be_vk](../README.md) / [p2p](README.md) / **pipeline**

# smll_be_vk.p2p.pipeline

embedded p2p_reduce SPIR-V compute pipeline and per-frame descriptor ring

owns descriptor set layout, pipeline layout, compute pipeline, descriptor
pool, and descriptor sets separately from device.mach's internal kernel table
so both in-process (#143) and multi-process (#144) transports share one path

Source: [`src/p2p/pipeline.mach`](../../../src/p2p/pipeline.mach)

Uses types from [`smll_be_vk.device`](../device.md), [`smll_be_vk.interop`](../interop.md).

| Type | | |
| :--- | :--- | :--- |
| [`Push`](#push) | `rec` | push constants matching src/p2p_reduce.mach Push block |
| [`Pipeline`](#pipeline) | `rec` | per-device compute pipeline and frame-partitioned descriptor sets for p2p_reduce |

| Functions | |
| :--- | :--- |
| [`init`](#init) | create the p2p_reduce compute pipeline and descriptor ring on d |
| [`destroy`](#destroy) | destroy all Vulkan handles and host metadata owned by p |
| [`dispatch`](#dispatch) | record one p2p_reduce compute dispatch into d's current command frame |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `PHASE_INIT` | `u32` | `0` | reduction phase constants matching src/p2p_reduce.mach |
| `PHASE_FOLD` | `u32` | `1` |  |
| `PHASE_FINISH` | `u32` | `2` |  |

## Types

### Push

```mach
pub rec Push {
    count:           u32;
    op:              u32;
    dtype:           u32;
    phase:           u32;
    world:           u32;
    in_elem_offset:  u32;
    out_elem_offset: u32;
}
```

push constants matching src/p2p_reduce.mach Push block

| Field | Type | |
| :--- | :--- | :--- |
| `count` | `u32` | element count for this dispatch |
| `op` | `u32` | reduction operation code (OP_SUM, OP_MEAN, OP_MIN, OP_MAX) |
| `dtype` | `u32` | shader dtype code (DTYPE_SINGLE, DTYPE_HALF, DTYPE_BFLOAT, DTYPE_INT32) |
| `phase` | `u32` | shader phase (PHASE_INIT, PHASE_FOLD, PHASE_FINISH) |
| `world` | `u32` | participating world size used by mean |
| `in_elem_offset` | `u32` | element offset into the peer input buffer |
| `out_elem_offset` | `u32` | element offset into the output buffer |

### Pipeline

```mach
pub rec Pipeline {
    set_layout: vk.lib.vk.DescriptorSetLayout;
    layout:     vk.lib.vk.PipelineLayout;
    pipeline:   vk.lib.vk.Pipeline;
    pool:       vk.lib.vk.DescriptorPool;
    sets:       *vk.lib.vk.DescriptorSet;
    per_frame:  u32;
    total_sets: u32;
    cursor:     u32;
    last_frame: u32;
    alloc:      std.allocator.Allocator;
    record:     *smll_be_vk.device.PipelineRecord;
    ready:      u1;
}
```

per-device compute pipeline and frame-partitioned descriptor sets for p2p_reduce

| Field | Type | |
| :--- | :--- | :--- |
| `set_layout` | `vk.lib.vk.DescriptorSetLayout` | descriptor set 0 layout holding peer, acc, and out storage buffers |
| `layout` | `vk.lib.vk.PipelineLayout` | pipeline layout with set 0 and Push push constants |
| `pipeline` | `vk.lib.vk.Pipeline` | compiled p2p_reduce compute pipeline |
| `pool` | `vk.lib.vk.DescriptorPool` | descriptor pool sized for FRAMES * per_frame sets |
| `sets` | `*vk.lib.vk.DescriptorSet` | allocated descriptor sets indexed by frame_index * per_frame + cursor |
| `per_frame` | `u32` | number of descriptor sets reserved for each command frame |
| `total_sets` | `u32` | total allocated descriptor sets in sets |
| `cursor` | `u32` | next unused descriptor set index inside the current frame slice |
| `last_frame` | `u32` | frame index last bound by cursor tracking |
| `alloc` | `std.allocator.Allocator` | allocator owning sets array |
| `record` | `*smll_be_vk.device.PipelineRecord` | device-owned handle record enabling deferred destruction |
| `ready` | `u1` | nonzero once all handles were initialized |

## Functions

### init

```mach
pub fun init(p: *Pipeline, d: *smll.backend.Device, alloc: *std.allocator.Allocator, world: usize) u1
```

create the p2p_reduce compute pipeline and descriptor ring on d

| Parameter | |
| :--- | :--- |
| `p` | destination Pipeline record |
| `d` | open Vulkan backend device |
| `alloc` | allocator owning the descriptor set handle array |
| `world` | rank count determining how many sets each frame reserves |
| **returns** | one on success, zero otherwise (p left zeroed on failure) |

### destroy

```mach
pub fun destroy(p: *Pipeline, d: *smll.backend.Device)
```

destroy all Vulkan handles and host metadata owned by p

| Parameter | |
| :--- | :--- |
| `p` | pipeline to tear down and zero |
| `d` | open Vulkan backend device owning p |

### dispatch

```mach
pub fun dispatch(
    p: *Pipeline,
    d: *smll.backend.Device,
    peer_buf: *smll_be_vk.interop.ExternalBuffer,
    peer_off: usize,
    peer_range: usize,
    acc_buf: *smll_be_vk.interop.ExternalBuffer,
    out_buf: *smll_be_vk.interop.ExternalBuffer,
    out_range: usize,
    push: *Push) u1
```

record one p2p_reduce compute dispatch into d's current command frame

orders reads from peer/acc and writes to acc/out through device.order_frame.
when the current frame's descriptor slice fills, flushes and advances to the
next frame whose fence completion guarantees its descriptor sets are idle

| Parameter | |
| :--- | :--- |
| `p` | initialized reduction pipeline |
| `d` | open Vulkan backend device |
| `peer_buf` | peer or local input ExternalBuffer bound at binding 0 |
| `peer_off` | byte offset into peer_buf (aligned to minStorageBufferOffsetAlignment) |
| `peer_range` | byte length bound for binding 0 |
| `acc_buf` | local accumulator ExternalBuffer bound at binding 1 |
| `out_buf` | local reduced output ExternalBuffer bound at binding 2 |
| `out_range` | byte length bound for binding 2 |
| `push` | push constant payload describing count, op, dtype, phase, and world |
| **returns** | one on success, zero otherwise |

