[smll_be_vk](../README.md) / [p2p](README.md) / **gpu**

# smll_be_vk.p2p.gpu

rank-local Vulkan GPU P2P execution, identity checks, validation, and link state

shared by the in-process Fabric (smll_be_vk.p2p) and future multi-process
transports without depending on Fabric, Mutex, Condition, or sockets.

Source: [`src/p2p/gpu.mach`](../../../src/p2p/gpu.mach)

Uses types from [`smll_be_vk.interop`](../interop.md), [`smll_be_vk.p2p.pipeline`](pipeline.md).

| Type | | |
| :--- | :--- | :--- |
| [`PeerIdentity`](#peeridentity) | `rec` | exportable device identity and diagnostic PCI metadata for opaque-FD peer validation |
| [`RankGpu`](#rankgpu) | `rec` | local and imported GPU handles owned by one rank for collective communication |
| [`P2PSendLink`](#p2psendlink) | `rec` | sender-owned directed GPU P2P buffer and timeline semaphore handles |
| [`P2PRecvLink`](#p2precvlink) | `rec` | receiver-owned directed GPU P2P buffer and timeline semaphore handles |
| [`CoordOps`](#coordops) | `rec` | coordination callbacks injected into rank-local GPU executors |
| [`TensorDesc`](#tensordesc) | `rec` | validated contiguous tensor metadata used by preflight and executors |

| Functions | |
| :--- | :--- |
| [`align_up`](#align_up) | round value up to a multiple of align, returning zero on usize overflow |
| [`bytes_to_words`](#bytes_to_words) | number of 8-byte words needed to store bytes |
| [`group_is_empty`](#group_is_empty) | check the fields of the resolved Group, including callbacks added after SMLL 0.25 |
| [`close_fd`](#close_fd) | close a valid POSIX file descriptor and reset the slot to -1 |
| [`check_deadline`](#check_deadline) | check whether the current monotonic instant is strictly before deadline |
| [`remaining_wait_ns`](#remaining_wait_ns) | compute the next bounded wait slice in nanoseconds before deadline |
| [`device_is_exportable`](#device_is_exportable) | check whether dev supports opaque-FD external buffer and timeline semaphore interop |
| [`capture_identity`](#capture_identity) | capture exportability, alignment, UUIDs, and diagnostic PCI metadata for dev |
| [`identity_compatible`](#identity_compatible) | opaque-FD imports require both identities to be exportable with matching non-zero device and driver UUIDs |
| [`destroy_rank_imports`](#destroy_rank_imports) | release imported GPU collective handles held by one rank |
| [`destroy_rank_gpu`](#destroy_rank_gpu) | release local and imported GPU collective handles and host arrays owned by one rank |
| [`init_local_gpu`](#init_local_gpu) | create local exportable buffers, semaphores, and compute pipeline for one rank |
| [`quarantine_rank_comm`](#quarantine_rank_comm) | quarantine any in-flight collective or ring external buffers owned by one rank |
| [`destroy_p2p_send`](#destroy_p2p_send) | destroy sender-owned P2P GPU handles and zero link |
| [`destroy_p2p_recv`](#destroy_p2p_recv) | destroy receiver-owned P2P GPU handles and zero link |
| [`quarantine_p2p_send`](#quarantine_p2p_send) | quarantine sender-owned P2P external buffer after an unproven handoff or teardown |
| [`quarantine_p2p_recv`](#quarantine_p2p_recv) | quarantine receiver-owned P2P external buffer after an unproven handoff or teardown |
| [`check_tensor_desc`](#check_tensor_desc) | validate a tensor descriptor and compute its backing element span and byte length |
| [`reduce_op_code`](#reduce_op_code) | convert a smll.dist ReduceOp tag into the numeric p2p_reduce opcode |
| [`is_arith_dtype`](#is_arith_dtype) | whether dtype supports arithmetic reductions (all dtypes except int8 and uint8) |
| [`preflight_local`](#preflight_local) | validate local collective tensor arguments before entering coordination |
| [`preflight_p2p_src`](#preflight_p2p_src) | validate a point-to-point send source tensor |
| [`preflight_p2p_dst`](#preflight_p2p_dst) | validate a point-to-point receive destination tensor |
| [`mark_unusable`](#mark_unusable) | mark dst storage, its root, and all severed views unloaded after a fault during writes |
| [`bump_storage_version`](#bump_storage_version) | increment the version counter on s and its root storage when distinct |
| [`shard_range_balanced`](#shard_range_balanced) | compute aligned shard start and element count for shard p of count elements in all_reduce |
| [`wait_peer_sem`](#wait_peer_sem) | wait on a peer timeline semaphore in bounded slices until deadline or coordinator fault |
| [`exec_ring_hop`](#exec_ring_hop) | execute one ring hop sending send_bytes from dst/reduced_buf to next and receiving recv_bytes into dst |
| [`exec_gpu_reduce`](#exec_gpu_reduce) | execute GPU all_reduce or reduce_scatter for one rank |
| [`exec_gpu_all_gather`](#exec_gpu_all_gather) | execute GPU ring all_gather for one rank (raw byte-preserving across all 7 dtypes) |
| [`exec_gpu_broadcast`](#exec_gpu_broadcast) | execute GPU ring broadcast starting at root (raw byte-preserving across all 7 dtypes) |
| [`exec_gpu_p2p_send`](#exec_gpu_p2p_send) | execute the sender half of a GPU P2P transfer, advancing link.sem_val after sync |
| [`exec_gpu_p2p_recv`](#exec_gpu_p2p_recv) | execute the receiver half of a GPU P2P transfer, advancing link.sem_val after sync |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `COMM_CHUNK_BYTES` | `usize` | `4 * 1024 * 1024` | default chunk size in bytes for GPU and host-staged collective and P2P transfers |
| `NSEC_PER_SEC` | `i64` | `1000000000` | nanoseconds per second for monotonic deadline arithmetic |
| `MAX_USIZE` | `usize` | `~(0::usize)` | maximum value representable in usize |
| `WAIT_SLICE_NS` | `u64` | `10000000` | maximum single semaphore wait slice in nanoseconds so faults interrupt waits promptly |
| `MIN_SB_ALIGN` | `usize` | `256` | minimum storage buffer offset alignment assumed when device limits are smaller or unavailable |
| `OP_ALL_REDUCE` | `u8` | `1` | collective operation codes shared across coordination and GPU executors |
| `OP_ALL_GATHER` | `u8` | `2` |  |
| `OP_REDUCE_SCATTER` | `u8` | `3` |  |
| `OP_BROADCAST` | `u8` | `4` |  |
| `DEADLINE_OK` | `u8` | `0` | deadline check status codes |
| `DEADLINE_EXPIRED` | `u8` | `1` |  |
| `DEADLINE_CLOCK_ERR` | `u8` | `2` |  |
| `Q_COMM_OUT` | `u8` | `1` | quarantine bitmask flags for quarantine_rank_comm |
| `Q_RING_OUT` | `u8` | `2` |  |
| `Q_RING_IN` | `u8` | `4` |  |

## Types

### PeerIdentity

```mach
pub rec PeerIdentity {
    exportable:   u1;
    sb_align:     usize;
    device_uuid:  [16]u8;
    driver_uuid:  [16]u8;
    pci_bus_info: u1;
    pci_domain:   u32;
    pci_bus:      u32;
    pci_device:   u32;
    pci_function: u32;
}
```

exportable device identity and diagnostic PCI metadata for opaque-FD peer validation

| Field | Type | |
| :--- | :--- | :--- |
| `exportable` | `u1` | nonzero when the device supports opaque-FD buffer and timeline semaphore interop |
| `sb_align` | `usize` | effective storage buffer offset alignment (>= MIN_SB_ALIGN when exportable) |
| `device_uuid` | `[16]u8` | physical device UUID from PhysicalDeviceIDProperties |
| `driver_uuid` | `[16]u8` | driver UUID from PhysicalDeviceIDProperties |
| `pci_bus_info` | `u1` | nonzero when diagnostic PCI bus fields are populated |
| `pci_domain` | `u32` | diagnostic PCI domain (never used for compatibility checks) |
| `pci_bus` | `u32` | diagnostic PCI bus (never used for compatibility checks) |
| `pci_device` | `u32` | diagnostic PCI device (never used for compatibility checks) |
| `pci_function` | `u32` | diagnostic PCI function (never used for compatibility checks) |

### RankGpu

```mach
pub rec RankGpu {
    pipe:             smll_be_vk.p2p.pipeline.Pipeline;
    comm_buf:         smll_be_vk.interop.ExternalBuffer;
    acc_buf:          smll_be_vk.interop.ExternalBuffer;
    reduced_buf:      smll_be_vk.interop.ExternalBuffer;
    ring_buf:         smll_be_vk.interop.ExternalBuffer;
    ready_sem:        *smll_be_vk.interop.ExternalSemaphore;
    done_sem:         *smll_be_vk.interop.ExternalSemaphore;
    imp_comm_buf:     *smll_be_vk.interop.ExternalBuffer;
    imp_ready_sem:    *smll_be_vk.interop.ExternalSemaphore;
    imp_done_sem:     *smll_be_vk.interop.ExternalSemaphore;
    ring_ready_sem:   smll_be_vk.interop.ExternalSemaphore;
    ring_done_sem:    smll_be_vk.interop.ExternalSemaphore;
    imp_ring_buf:     smll_be_vk.interop.ExternalBuffer;
    imp_ring_ready:   smll_be_vk.interop.ExternalSemaphore;
    imp_ring_done:    smll_be_vk.interop.ExternalSemaphore;
    coll_send_val:    *u64;
    coll_recv_val:    *u64;
    ring_send_val:    u64;
    ring_recv_val:    u64;
    comm_quarantined: u1;
    ring_quarantined: u1;
    local_ready:      u1;
    slot_stride:      usize;
}
```

local and imported GPU handles owned by one rank for collective communication

### P2PSendLink

```mach
pub rec P2PSendLink {
    attempted:    u1;
    ready:        u1;
    buf_bytes:    usize;
    src_buf:      smll_be_vk.interop.ExternalBuffer;
    ready_sem:    smll_be_vk.interop.ExternalSemaphore;
    imp_done_sem: smll_be_vk.interop.ExternalSemaphore;
    sem_val:      u64;
    quarantined:  u1;
}
```

sender-owned directed GPU P2P buffer and timeline semaphore handles

### P2PRecvLink

```mach
pub rec P2PRecvLink {
    attempted:     u1;
    ready:         u1;
    buf_bytes:     usize;
    dst_imp_buf:   smll_be_vk.interop.ExternalBuffer;
    done_sem:      smll_be_vk.interop.ExternalSemaphore;
    imp_ready_sem: smll_be_vk.interop.ExternalSemaphore;
    sem_val:       u64;
    quarantined:   u1;
}
```

receiver-owned directed GPU P2P buffer and timeline semaphore handles

### CoordOps

```mach
pub rec CoordOps {
    ctx:         ptr;
    check_fault: fun(ptr) smll.dist.Error;
    barrier:     fun(ptr, u1, std.chrono.time.Instant) smll.dist.Error;
    mark_writes: fun(ptr);
}
```

coordination callbacks injected into rank-local GPU executors

| Field | Type | |
| :--- | :--- | :--- |
| `ctx` | `ptr` | opaque coordinator state pointer passed to each callback |
| `check_fault` | `fun(ptr) smll.dist.Error` | returns ok while healthy, or a fatal error to abort semaphore waits |
| `barrier` | `fun(ptr, u1, std.chrono.time.Instant) smll.dist.Error` | synchronizes all ranks; nonzero second arg latches writes_started |
| `mark_writes` | `fun(ptr)` | records that receiver destination writes are about to begin |

### TensorDesc

```mach
pub rec TensorDesc {
    dtype: smll.backend.DType;
    first: usize;
    last:  usize;
    bytes: usize;
}
```

validated contiguous tensor metadata used by preflight and executors

## Functions

### align_up

```mach
pub fun align_up(value: usize, align: usize) usize
```

round value up to a multiple of align, returning zero on usize overflow

| Parameter | |
| :--- | :--- |
| `value` | byte or element count to align |
| `align` | alignment factor (values \<= 1 leave value unchanged) |
| **returns** | aligned value, or zero when alignment overflows usize |

### bytes_to_words

```mach
pub fun bytes_to_words(bytes: usize) usize
```

number of 8-byte words needed to store bytes

| Parameter | |
| :--- | :--- |
| `bytes` | byte count |
| **returns** | ceil(bytes / 8) |

### group_is_empty

```mach
pub fun group_is_empty(g: *smll.dist.Group) u1
```

check the fields of the resolved Group, including callbacks added after SMLL 0.25

| Parameter | |
| :--- | :--- |
| `g` | non-nil destination group |
| **returns** | one when every field is in its empty state |

### close_fd

```mach
pub fun close_fd(fd: *i32)
```

close a valid POSIX file descriptor and reset the slot to -1

| Parameter | |
| :--- | :--- |
| `fd` | pointer to a file descriptor, safe on nil or negative values |

### check_deadline

```mach
pub fun check_deadline(deadline: std.chrono.time.Instant) u8
```

check whether the current monotonic instant is strictly before deadline

| Parameter | |
| :--- | :--- |
| `deadline` | target monotonic instant |
| **returns** | DEADLINE_OK, DEADLINE_EXPIRED, or DEADLINE_CLOCK_ERR |

### remaining_wait_ns

```mach
pub fun remaining_wait_ns(deadline: std.chrono.time.Instant, out_ns: *u64) u8
```

compute the next bounded wait slice in nanoseconds before deadline

| Parameter | |
| :--- | :--- |
| `deadline` | target monotonic instant |
| `out_ns` | receives a value in 1..=WAIT_SLICE_NS when DEADLINE_OK is returned |
| **returns** | DEADLINE_OK, DEADLINE_EXPIRED, or DEADLINE_CLOCK_ERR |

### device_is_exportable

```mach
pub fun device_is_exportable(dev: *smll.backend.Device, sb_align_out: *usize) u1
```

check whether dev supports opaque-FD external buffer and timeline semaphore interop

| Parameter | |
| :--- | :--- |
| `dev` | backend device to inspect |
| `sb_align_out` | receives the effective storage buffer offset alignment on success |
| **returns** | one when exportable, zero otherwise |

### capture_identity

```mach
pub fun capture_identity(dev: *smll.backend.Device) PeerIdentity
```

capture exportability, alignment, UUIDs, and diagnostic PCI metadata for dev

| Parameter | |
| :--- | :--- |
| `dev` | backend device to inspect |
| **returns** | PeerIdentity snapshot by value |

### identity_compatible

```mach
pub fun identity_compatible(a: *PeerIdentity, b: *PeerIdentity) u1
```

opaque-FD imports require both identities to be exportable with matching non-zero device and driver UUIDs.
pci_* fields are diagnostic only and are never compared here.

| Parameter | |
| :--- | :--- |
| `a` | first peer identity |
| `b` | second peer identity |
| **returns** | one when compatible for opaque-FD interop, zero otherwise |

### destroy_rank_imports

```mach
pub fun destroy_rank_imports(g: *RankGpu, world: usize, dev: *smll.backend.Device)
```

release imported GPU collective handles held by one rank

| Parameter | |
| :--- | :--- |
| `g` | rank GPU state holding imported handles |
| `world` | rank count sizing per-peer arrays |
| `dev` | device owning the imported handles |

### destroy_rank_gpu

```mach
pub fun destroy_rank_gpu(g: *RankGpu, alloc: *std.allocator.Allocator, world: usize, dev: *smll.backend.Device)
```

release local and imported GPU collective handles and host arrays owned by one rank

| Parameter | |
| :--- | :--- |
| `g` | rank GPU state to tear down and zero |
| `alloc` | allocator owning per-peer host arrays |
| `world` | rank count sizing per-peer arrays |
| `dev` | device owning the Vulkan handles |

### init_local_gpu

```mach
pub fun init_local_gpu(g: *RankGpu, alloc: *std.allocator.Allocator, world: usize, rank: usize,
    chunk_bytes: usize, device: *smll.backend.Device, sb_align: usize) u1
```

create local exportable buffers, semaphores, and compute pipeline for one rank

| Parameter | |
| :--- | :--- |
| `g` | destination rank GPU record |
| `alloc` | allocator owning per-peer host arrays and pipeline descriptor handles |
| `world` | total rank count |
| `rank` | local rank index in 0..world |
| `chunk_bytes` | aligned transfer chunk byte size |
| `device` | open exportable backend device |
| `sb_align` | storage buffer offset alignment for per-peer comm_buf shards |
| **returns** | one on success, zero on failure (g cleaned up and zeroed) |

### quarantine_rank_comm

```mach
pub fun quarantine_rank_comm(dev: *smll.backend.Device, g: *RankGpu, w: usize, flags: u8, comm_in_mask: *u1)
```

quarantine any in-flight collective or ring external buffers owned by one rank

### destroy_p2p_send

```mach
pub fun destroy_p2p_send(link: *P2PSendLink, dev: *smll.backend.Device)
```

destroy sender-owned P2P GPU handles and zero link

| Parameter | |
| :--- | :--- |
| `link` | sender link state to tear down |
| `dev` | sender backend device owning the handles |

### destroy_p2p_recv

```mach
pub fun destroy_p2p_recv(link: *P2PRecvLink, dev: *smll.backend.Device)
```

destroy receiver-owned P2P GPU handles and zero link

| Parameter | |
| :--- | :--- |
| `link` | receiver link state to tear down |
| `dev` | receiver backend device owning the handles |

### quarantine_p2p_send

```mach
pub fun quarantine_p2p_send(link: *P2PSendLink, dev: *smll.backend.Device)
```

quarantine sender-owned P2P external buffer after an unproven handoff or teardown

| Parameter | |
| :--- | :--- |
| `link` | sender link state |
| `dev` | sender backend device owning src_buf |

### quarantine_p2p_recv

```mach
pub fun quarantine_p2p_recv(link: *P2PRecvLink, dev: *smll.backend.Device)
```

quarantine receiver-owned P2P external buffer after an unproven handoff or teardown

| Parameter | |
| :--- | :--- |
| `link` | receiver link state |
| `dev` | receiver backend device owning dst_imp_buf |

### check_tensor_desc

```mach
pub fun check_tensor_desc(x: *smll.tensor.Tensor, device: *smll.backend.Device, out: *TensorDesc) smll.dist.Error
```

validate a tensor descriptor and compute its backing element span and byte length

| Parameter | |
| :--- | :--- |
| `x` | tensor to inspect |
| `device` | expected owning device |
| `out` | receives validated TensorDesc on ok |
| **returns** | ok on success, device on device mismatch, or shape on invalid backing/layout |

### reduce_op_code

```mach
pub fun reduce_op_code(op: smll.dist.ReduceOp) u8
```

convert a smll.dist ReduceOp tag into the numeric p2p_reduce opcode

### is_arith_dtype

```mach
pub fun is_arith_dtype(dtype: smll.backend.DType) u1
```

whether dtype supports arithmetic reductions (all dtypes except int8 and uint8)

### preflight_local

```mach
pub fun preflight_local(op: u8, rank: usize, world: usize, root: usize,
    src: *smll.tensor.Tensor, dst: *smll.tensor.Tensor, device: *smll.backend.Device,
    src_desc: *TensorDesc, dst_desc: *TensorDesc, per_rank_count: *usize) smll.dist.Error
```

validate local collective tensor arguments before entering coordination

### preflight_p2p_src

```mach
pub fun preflight_p2p_src(src: *smll.tensor.Tensor, device: *smll.backend.Device, out_desc: *TensorDesc) smll.dist.Error
```

validate a point-to-point send source tensor

### preflight_p2p_dst

```mach
pub fun preflight_p2p_dst(dst: *smll.tensor.Tensor, device: *smll.backend.Device, out_desc: *TensorDesc) smll.dist.Error
```

validate a point-to-point receive destination tensor

### mark_unusable

```mach
pub fun mark_unusable(dst: *smll.tensor.Tensor)
```

mark dst storage, its root, and all severed views unloaded after a fault during writes

### bump_storage_version

```mach
pub fun bump_storage_version(s: *smll.tensor.Storage)
```

increment the version counter on s and its root storage when distinct

### shard_range_balanced

```mach
pub fun shard_range_balanced(count: usize, world: usize, elem_size: usize, p: usize,
    out_start: *usize, out_len: *usize)
```

compute aligned shard start and element count for shard p of count elements in all_reduce

### wait_peer_sem

```mach
pub fun wait_peer_sem(ops: *CoordOps, dev: *smll.backend.Device, sem: *smll_be_vk.interop.ExternalSemaphore,
    value: u64, deadline: std.chrono.time.Instant) smll.dist.Error
```

wait on a peer timeline semaphore in bounded slices until deadline or coordinator fault

### exec_ring_hop

```mach
pub fun exec_ring_hop(
    ops: *CoordOps,
    dev: *smll.backend.Device,
    rg: *RankGpu,
    dst: *smll.tensor.Tensor,
    send_from_reduced: u1,
    send_off: usize,
    send_bytes: usize,
    recv_off: usize,
    recv_bytes: usize,
    deadline: std.chrono.time.Instant,
    ring_out_inflight: *u1,
    ring_in_inflight: *u1) smll.dist.Error
```

execute one ring hop sending send_bytes from dst/reduced_buf to next and receiving recv_bytes into dst

### exec_gpu_reduce

```mach
pub fun exec_gpu_reduce(
    ops: *CoordOps,
    alloc: *std.allocator.Allocator,
    dev: *smll.backend.Device,
    rg: *RankGpu,
    rank: usize,
    w: usize,
    chunk_bytes: usize,
    slot_stride: usize,
    src: *smll.tensor.Tensor,
    dst: *smll.tensor.Tensor,
    op: u8,
    rop: u8,
    dtype: smll.backend.DType,
    per_count: usize,
    deadline: std.chrono.time.Instant) smll.dist.Error
```

execute GPU all_reduce or reduce_scatter for one rank

### exec_gpu_all_gather

```mach
pub fun exec_gpu_all_gather(
    ops: *CoordOps,
    dev: *smll.backend.Device,
    rg: *RankGpu,
    rank: usize,
    w: usize,
    chunk_bytes: usize,
    src: *smll.tensor.Tensor,
    dst: *smll.tensor.Tensor,
    dtype: smll.backend.DType,
    per_count: usize,
    deadline: std.chrono.time.Instant) smll.dist.Error
```

execute GPU ring all_gather for one rank (raw byte-preserving across all 7 dtypes)

### exec_gpu_broadcast

```mach
pub fun exec_gpu_broadcast(
    ops: *CoordOps,
    dev: *smll.backend.Device,
    rg: *RankGpu,
    rank: usize,
    w: usize,
    chunk_bytes: usize,
    src: *smll.tensor.Tensor,
    dst: *smll.tensor.Tensor,
    root: usize,
    total_bytes: usize,
    deadline: std.chrono.time.Instant) smll.dist.Error
```

execute GPU ring broadcast starting at root (raw byte-preserving across all 7 dtypes)

### exec_gpu_p2p_send

```mach
pub fun exec_gpu_p2p_send(
    ops: *CoordOps,
    link: *P2PSendLink,
    dev: *smll.backend.Device,
    tensor: *smll.tensor.Tensor,
    total_bytes: usize,
    deadline: std.chrono.time.Instant) smll.dist.Error
```

execute the sender half of a GPU P2P transfer, advancing link.sem_val after sync

### exec_gpu_p2p_recv

```mach
pub fun exec_gpu_p2p_recv(
    ops: *CoordOps,
    link: *P2PRecvLink,
    dev: *smll.backend.Device,
    tensor: *smll.tensor.Tensor,
    total_bytes: usize,
    deadline: std.chrono.time.Instant) smll.dist.Error
```

execute the receiver half of a GPU P2P transfer, advancing link.sem_val after sync

