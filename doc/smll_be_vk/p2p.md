[smll_be_vk](README.md) / **p2p**

# smll_be_vk.p2p

in-process single-host Vulkan peer-to-peer transport implementing smll.dist.Group

coordinates world ranks inside one process over exportable Vulkan devices
using opaque-FD buffer and timeline-semaphore handoff with strict one-to-one
VK_QUEUE_FAMILY_EXTERNAL ownership transfers and the pure Vulkan 1.1
p2p_reduce shader. falls back transparently to host-staged collectives and
point-to-point transfers matching smll.dist.rendezvous bit-for-bit whenever
any participating device is non-exportable or peer FD import fails. designed
so multi-process bootstrap (#144) can reuse p2p.math, p2p.pipeline, the peer
handle table, GPU execution engine, and timeout quarantine directly

Source: [`src/p2p.mach`](../../src/p2p.mach)

| Type | | |
| :--- | :--- | :--- |
| [`Mode`](#mode) | `tag` | transport mode selected lazily on the first collective or full-world P2P setup |
| [`Fabric`](#fabric) | `rec` | shared in-process Vulkan P2P fabric coordinating world ranks |

| Functions | |
| :--- | :--- |
| [`init`](#init) | initialize f to coordinate world ranks using COMM_CHUNK_BYTES |
| [`init_with_chunk`](#init_with_chunk) | initialize f to coordinate world ranks with a custom chunk size in bytes |
| [`join`](#join) | attach g to rank on f bound to device with per-call timeout_ms |
| [`close`](#close) | mark f closed, fault pending operations with peer_lost, and release backing resources once idle |
| [`world`](#world) | number of ranks configured on f |
| [`faulted`](#faulted) | whether f is permanently faulted |
| [`mode`](#mode-1) | current transport mode selected on f |
| [`peer_gpu_active`](#peer_gpu_active) | whether GPU-to-GPU peer transport is active on f |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `COMM_CHUNK_BYTES` | `usize` | `4 * 1024 * 1024` | default chunk size in bytes for GPU and host-staged collective and P2P transfers |

## Types

### Mode

```mach
pub tag Mode: u8 {
    pending;
    peer_gpu;
    host_staged;
}
```

transport mode selected lazily on the first collective or full-world P2P setup

| Case | Payload | |
| :--- | :--- | :--- |
| `pending` |  | no full-world transport probe has completed yet |
| `peer_gpu` |  | GPU-to-GPU opaque-FD transport with p2p_reduce is active |
| `host_staged` |  | transparent host-staged fallback matching smll.dist.rendezvous |

### Fabric

```mach
pub rec Fabric {
    alloc:           std.allocator.Allocator;
    world:           usize;
    chunk_bytes:     usize;
    slot_stride:     usize;
    mode:            Mode;
    coll_probed:     u1;
    ranks:           *RankSlot;
    entries:         *RankEntry;
    gens:            [2]Generation;
    next_seq:        u64;
    active_groups:   usize;
    lock:            Mutex;
    changed:         Condition;
    initialized:     u1;
    closed:          u1;
    faulted:         u1;
    fault_error:     smll.dist.Error;
    fault_seq:       u64;
    p2p_pool:        *P2PTransfer;
    p2p_gpu:         *P2PGpuPair;
    p2p_counters:    *P2PCounter;
    p2p_counter_len: usize;
    p2p_counter_cap: usize;
    active_p2p_refs: usize;
    fault_is_p2p:    u1;
    fault_src:       usize;
    fault_dst:       usize;
}
```

shared in-process Vulkan P2P fabric coordinating world ranks. keep its address stable until close succeeds

| Field | Type | |
| :--- | :--- | :--- |
| `alloc` | `std.allocator.Allocator` | allocator owning rank tables, generations, P2P state, and staging buffers |
| `world` | `usize` | number of ranks coordinated by this fabric |
| `chunk_bytes` | `usize` | chunk byte size rounded up to a multiple of four |
| `slot_stride` | `usize` | common storage-buffer-aligned stride between per-peer comm_buf shards |
| `mode` | `Mode` | current transport mode (pending, peer_gpu, or host_staged) |
| `coll_probed` | `u1` | nonzero once full-world collective FD export/import probing ran |
| `ranks` | `*RankSlot` | per-rank claim, device, and GPU handle table |
| `entries` | `*RankEntry` | backing per-generation entry matrix (2 * world) |
| `gens` | `[2]Generation` | double-buffered collective generations |
| `next_seq` | `u64` | sequence number assigned to the next collective |
| `active_groups` | `usize` | count of joined groups preventing close |
| `lock` | `Mutex` | mutex protecting all mutable fabric state |
| `changed` | `Condition` | condition broadcast on phase, barrier, fault, and completion changes |
| `initialized` | `u1` | set once init succeeds |
| `closed` | `u1` | set on close or group departure |
| `faulted` | `u1` | sticky fatal-failure latch |
| `fault_error` | `smll.dist.Error` | first fatal error latched on the fabric |
| `fault_seq` | `u64` | sequence number at which fault_error occurred |
| `p2p_pool` | `*P2PTransfer` | world-sized pool of in-flight directed P2P transfers |
| `p2p_gpu` | `*P2PGpuPair` | world * world matrix of lazy directed GPU P2P pair handles (nil when world == 1) |
| `p2p_counters` | `*P2PCounter` | open-addressed table of directed (src_rank, dst_rank) sequence counters |
| `p2p_counter_len` | `usize` | used slots in p2p_counters |
| `p2p_counter_cap` | `usize` | total capacity of p2p_counters |
| `active_p2p_refs` | `usize` | active caller references across p2p_pool preventing close |
| `fault_is_p2p` | `u1` | set when the first fatal fault originated from P2P |
| `fault_src` | `usize` | source rank of the faulting P2P transfer |
| `fault_dst` | `usize` | destination rank of the faulting P2P transfer |

## Functions

### init

```mach
pub fun init(f: *Fabric, alloc: *std.allocator.Allocator, world: usize) smll.dist.Error
```

initialize f to coordinate world ranks using COMM_CHUNK_BYTES

| Parameter | |
| :--- | :--- |
| `f` | destination fabric at a stable address |
| `alloc` | allocator whose backing outlives f |
| `world` | positive rank count |
| **returns** | ok on success, configuration on invalid arguments or overflow, or allocation on failure |

### init_with_chunk

```mach
pub fun init_with_chunk(f: *Fabric, alloc: *std.allocator.Allocator, world: usize, chunk_bytes: usize) smll.dist.Error
```

initialize f to coordinate world ranks with a custom chunk size in bytes

| Parameter | |
| :--- | :--- |
| `f` | destination fabric at a stable address |
| `alloc` | allocator whose backing outlives f |
| `world` | positive rank count |
| `chunk_bytes` | positive chunk size in bytes, rounded up to a multiple of four |
| **returns** | ok on success, configuration on invalid arguments or overflow, or allocation on failure |

### join

```mach
pub fun join(f: *Fabric, g: *smll.dist.Group, rank: usize, device: *smll.backend.Device, timeout_ms: u64) smll.dist.Error
```

attach g to rank on f bound to device with per-call timeout_ms

non-blocking: inspects interop.info(device) and creates local exportable
resources when available, deferring peer FD exchange until the first
collective or P2P operation. allows distinct B.Device handles opened on the
same physical GPU

| Parameter | |
| :--- | :--- |
| `f` | initialized open fabric |
| `g` | empty/zeroed destination group handle, left untouched on refusal |
| `rank` | unclaimed rank index in 0..world |
| `device` | live device supporting transfer (and synchronize when pending), unique across active ranks |
| `timeout_ms` | per-call timeout in 1..=MAX_TIMEOUT_MS |
| **returns** | ok on success, faulted when f is already faulted, or configuration on invalid arguments |

### close

```mach
pub fun close(f: *Fabric) u1
```

mark f closed, fault pending operations with peer_lost, and release backing resources once idle

| Parameter | |
| :--- | :--- |
| `f` | fabric to close, safe on nil |
| **returns** | one when released and zeroed, zero when nil, uninitialized, or groups/refs remain active |

### world

```mach
pub fun world(f: *Fabric) usize
```

number of ranks configured on f

| Parameter | |
| :--- | :--- |
| `f` | fabric to inspect, nil reports zero |
| **returns** | configured world size, or zero when nil or uninitialized |

### faulted

```mach
pub fun faulted(f: *Fabric) u1
```

whether f is permanently faulted

| Parameter | |
| :--- | :--- |
| `f` | fabric to inspect, nil reports zero |
| **returns** | one when non-nil, initialized, and faulted, zero otherwise |

### mode

```mach
pub fun mode(f: *Fabric) Mode
```

current transport mode selected on f

| Parameter | |
| :--- | :--- |
| `f` | fabric to inspect, nil reports pending |
| **returns** | active Mode tag |

### peer_gpu_active

```mach
pub fun peer_gpu_active(f: *Fabric) u1
```

whether GPU-to-GPU peer transport is active on f

| Parameter | |
| :--- | :--- |
| `f` | fabric to inspect, nil reports zero |
| **returns** | one when Mode.peer_gpu is active, zero otherwise |

