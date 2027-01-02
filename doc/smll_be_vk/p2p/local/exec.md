[smll_be_vk](../../README.md) / [p2p](../README.md) / [local](README.md) / **exec**

# smll_be_vk.p2p.local.exec

local-socket multi-process collective, point-to-point, and teardown executors

Source: [`src/p2p/local/exec.mach`](../../../../src/p2p/local/exec.mach)

Uses types from [`smll_be_vk.p2p.gpu`](../gpu.md), [`smll_be_vk.p2p.local.io`](io.md).

| Type | | |
| :--- | :--- | :--- |
| [`LocalState`](#localstate) | `rec` | per-rank local-socket transport state owned behind D.Group.context |

| Functions | |
| :--- | :--- |
| [`state_from_group`](#state_from_group) | safely recover LocalState from a D.Group without dereferencing foreign contexts |
| [`bind_group`](#bind_group) | bind all local-socket group metadata and all seven transport callbacks onto g |
| [`destroy_state_gpu`](#destroy_state_gpu) | synchronize device and release or quarantine all GPU handles owned by st |
| [`free_state_storage`](#free_state_storage) | free host-side arrays owned by st, clear magic, and deallocate st itself |
| [`close_all_peers`](#close_all_peers) | close every open peer connection owned by st |
| [`broadcast_fault`](#broadcast_fault) | best-effort broadcast of CTRL_FAULT with err and seq to every open peer |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `LOCAL_STATE_MAGIC` | `u64` | `0x53564b4c4f43414cu64` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` | magic tag identifying a LocalState behind D.Group.context ("SVKLOCAL") |
| `MODE_PENDING` | `u8` | `W.MODE_PENDING` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` | re-export of wire transport mode indicating bootstrap has not finalized a mode |

## Types

### LocalState

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub rec LocalState {
    magic:        u64;
    alloc:        std.allocator.Allocator;
    device:       *smll.backend.Device;
    world:        usize;
    rank:         usize;
    chunk_bytes:  usize;
    slot_stride:  usize;
    mode:         u8;
    faulted:      u1;
    closed:       u1;
    fault_error:  smll.dist.Error;
    attached:     u1;
    gpu:          smll_be_vk.p2p.gpu.RankGpu;
    gpu_ready:    u1;
    peers:        *smll_be_vk.p2p.local.io.PeerConn;
    p2p_send:     *smll_be_vk.p2p.gpu.P2PSendLink;
    p2p_recv:     *smll_be_vk.p2p.gpu.P2PRecvLink;
    p2p_send_seq: *u64;
    p2p_recv_seq: *u64;
    next_seq:     u64;
}
```

per-rank local-socket transport state owned behind D.Group.context

| Field | Type | |
| :--- | :--- | :--- |
| `magic` | `u64` | LOCAL_STATE_MAGIC while live, cleared to 0 on free |
| `alloc` | `std.allocator.Allocator` | allocator backing peer arrays, GPU metadata, and staging buffers |
| `device` | `*smll.backend.Device` | backend device bound to this rank |
| `world` | `usize` | total rank count |
| `rank` | `usize` | local rank index in 0..world |
| `chunk_bytes` | `usize` | chunk byte size for GPU and host-staged transfers |
| `slot_stride` | `usize` | aligned byte stride per GPU communication slot |
| `mode` | `u8` | W.MODE_PENDING, W.MODE_PEER_GPU, or W.MODE_HOST_STAGED |
| `faulted` | `u1` | nonzero once a fatal collective or P2P fault latched |
| `closed` | `u1` | nonzero once local_leave began teardown |
| `fault_error` | `smll.dist.Error` | latched fatal error when faulted is nonzero |
| `attached` | `u1` | nonzero while this state holds a B.attach reference on device |
| `gpu` | `smll_be_vk.p2p.gpu.RankGpu` | rank-local and imported Vulkan collective handles |
| `gpu_ready` | `u1` | nonzero once GPU handles are initialized for peer-GPU execution |
| `peers` | `*smll_be_vk.p2p.local.io.PeerConn` | world-sized peer connection array; slot rank is unused |
| `p2p_send` | `*smll_be_vk.p2p.gpu.P2PSendLink` | world-sized sender-owned GPU P2P link array (nil when world == 1) |
| `p2p_recv` | `*smll_be_vk.p2p.gpu.P2PRecvLink` | world-sized receiver-owned GPU P2P link array (nil when world == 1) |
| `p2p_send_seq` | `*u64` | world-sized per-peer send sequence counters (nil when world == 1) |
| `p2p_recv_seq` | `*u64` | world-sized per-peer receive sequence counters (nil when world == 1) |
| `next_seq` | `u64` | collective sequence counter synchronized across all ranks |

## Functions

### state_from_group

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun state_from_group(g: *smll.dist.Group) *LocalState
```

safely recover LocalState from a D.Group without dereferencing foreign contexts

| Parameter | |
| :--- | :--- |
| `g` | group handle to inspect |
| **returns** | matching LocalState pointer, or nil if g is nil, foreign, or corrupted |

### bind_group

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun bind_group(g: *smll.dist.Group, st: *LocalState, device: *smll.backend.Device, timeout_ms: u64)
```

bind all local-socket group metadata and all seven transport callbacks onto g

| Parameter | |
| :--- | :--- |
| `g` | destination group handle |
| `st` | initialized LocalState for this rank |
| `device` | backend device bound to this rank |
| `timeout_ms` | per-call timeout budget in milliseconds |

### destroy_state_gpu

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun destroy_state_gpu(st: *LocalState)
```

synchronize device and release or quarantine all GPU handles owned by st

| Parameter | |
| :--- | :--- |
| `st` | local transport state whose GPU resources are being torn down |

### free_state_storage

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun free_state_storage(st: *LocalState)
```

free host-side arrays owned by st, clear magic, and deallocate st itself

| Parameter | |
| :--- | :--- |
| `st` | local transport state to free (must not be used after return) |

### close_all_peers

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun close_all_peers(st: *LocalState, graceful: u1)
```

close every open peer connection owned by st

| Parameter | |
| :--- | :--- |
| `st` | local transport state |
| `graceful` | nonzero for graceful shutdown, zero for abortive shutdown |

### broadcast_fault

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun broadcast_fault(st: *LocalState, err: smll.dist.Error, seq: u64)
```

best-effort broadcast of CTRL_FAULT with err and seq to every open peer

| Parameter | |
| :--- | :--- |
| `st` | local transport state |
| `err` | error variant to encode on the wire |
| `seq` | sequence number associated with the fault |

