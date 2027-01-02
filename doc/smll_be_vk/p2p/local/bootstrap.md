[smll_be_vk](../../README.md) / [p2p](../README.md) / [local](README.md) / **bootstrap**

# smll_be_vk.p2p.local.bootstrap

local-socket multi-process bootstrap, peer authentication, mesh connect, and opaque-FD handoff

Source: [`src/p2p/local/bootstrap.mach`](../../../../src/p2p/local/bootstrap.mach)

Uses types from [`smll_be_vk.p2p`](../../p2p.md), [`smll_be_vk.p2p.local.wire`](wire.md).

| Type | | |
| :--- | :--- | :--- |
| [`Config`](#config) | `rec` | configuration for joining a local-socket multi-process group |
| [`Listener`](#listener) | `rec` | owned listening socket bound for rank-0 local-socket bootstrap |

| Functions | |
| :--- | :--- |
| [`listen`](#listen) | bind an owned local listener socket using REJECT_STALE and owner-only permissions on POSIX FILESYSTEM |
| [`close_listener`](#close_listener) | close and reset an owned bootstrap listener socket if active |
| [`mode`](#mode) | return the negotiated transport mode for a joined local-socket group |
| [`peer_gpu_active`](#peer_gpu_active) | report whether a joined local-socket group is actively running peer-GPU opaque-FD transport |
| [`send_fd_batch`](#send_fd_batch) | write one framed 24-byte VKFD header followed by the FD_MARKER byte and borrowed descriptors |
| [`recv_fd_batch`](#recv_fd_batch) | read one framed 24-byte VKFD header and, unless FD_ROLE_ABORT_LOCAL_EXPORT, its FD_MARKER and descriptors |
| [`join_listener`](#join_listener) | join a multi-process group as rank 0 using a pre-bound Listener |
| [`join`](#join) | join a local-socket multi-process group (or a socketless single-rank group when world == 1) |

---

## Types

### Config

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub rec Config {
    endpoint:           std.net.local.Endpoint;
    world:              usize;
    rank:               usize;
    timeout_ms:         u64;
    startup_timeout_ms: u64;
    chunk_bytes:        usize;
}
```

configuration for joining a local-socket multi-process group

| Field | Type | |
| :--- | :--- | :--- |
| `endpoint` | `std.net.local.Endpoint` | rank-0 rendezvous endpoint (ignored when world == 1) |
| `world` | `usize` | total rank count (>= 1) |
| `rank` | `usize` | local rank index in 0..world |
| `timeout_ms` | `u64` | per-call runtime timeout in 1..=D.MAX_TIMEOUT_MS |
| `startup_timeout_ms` | `u64` | bootstrap deadline in milliseconds (0 defaults to timeout_ms) |
| `chunk_bytes` | `usize` | transfer chunk size in bytes (0 defaults to G.COMM_CHUNK_BYTES; rounded up to 4) |

### Listener

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub rec Listener {
    socket:   std.net.local.Listener;
    endpoint: std.net.local.Endpoint;
    active:   u1;
}
```

owned listening socket bound for rank-0 local-socket bootstrap

| Field | Type | |
| :--- | :--- | :--- |
| `socket` | `std.net.local.Listener` | underlying bound std.net.local listener |
| `endpoint` | `std.net.local.Endpoint` | endpoint the listener is bound to |
| `active` | `u1` | nonzero while socket is owned and open |

## Functions

### listen

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun listen(ln: *Listener, endpoint: std.net.local.Endpoint) smll.dist.Error
```

bind an owned local listener socket using REJECT_STALE and owner-only permissions on POSIX FILESYSTEM

| Parameter | |
| :--- | :--- |
| `ln` | destination Listener record |
| `endpoint` | target local endpoint |
| **returns** | D.Error.ok on success, configuration on nil ln, or backend on bind failure |

### close_listener

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun close_listener(ln: *Listener)
```

close and reset an owned bootstrap listener socket if active

| Parameter | |
| :--- | :--- |
| `ln` | Listener to close (safe on nil or inactive listeners) |

### mode

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun mode(g: *smll.dist.Group) smll_be_vk.p2p.Mode
```

return the negotiated transport mode for a joined local-socket group

| Parameter | |
| :--- | :--- |
| `g` | group handle to inspect |
| **returns** | peer_gpu, host_staged, or pending if g is nil or not a local-socket group |

### peer_gpu_active

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun peer_gpu_active(g: *smll.dist.Group) u1
```

report whether a joined local-socket group is actively running peer-GPU opaque-FD transport

| Parameter | |
| :--- | :--- |
| `g` | group handle to inspect |
| **returns** | 1 when MODE_PEER_GPU is active, 0 otherwise |

### send_fd_batch

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun send_fd_batch(stream: *std.net.local.Stream, hdr: *smll_be_vk.p2p.local.wire.FdBatchHeader, fds: *std.net.local.Descriptor, count: usize, deadline: std.chrono.time.Instant) u8
```

write one framed 24-byte VKFD header followed by the FD_MARKER byte and borrowed descriptors

for FD_ROLE_ABORT_LOCAL_EXPORT, writes only the 24-byte header with no marker byte or descriptors

| Parameter | |
| :--- | :--- |
| `stream` | nonblocking local stream |
| `hdr` | batch header to encode and send |
| `fds` | borrowed descriptor array (may be nil when count == 0) |
| `count` | descriptor count matching hdr.count |
| `deadline` | monotonic deadline |
| **returns** | W.IO_OK, W.IO_TIMEOUT, W.IO_PEER_LOST, W.IO_FRAMING_ERR, or W.IO_BACKEND_ERR |

### recv_fd_batch

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun recv_fd_batch(stream: *std.net.local.Stream, out_hdr: *smll_be_vk.p2p.local.wire.FdBatchHeader, fds: *std.net.local.Descriptor, max_count: usize, deadline: std.chrono.time.Instant) u8
```

read one framed 24-byte VKFD header and, unless FD_ROLE_ABORT_LOCAL_EXPORT, its FD_MARKER and descriptors

| Parameter | |
| :--- | :--- |
| `stream` | nonblocking local stream |
| `out_hdr` | receives the validated decoded batch header |
| `fds` | caller array receiving descriptors (pre-filled invalid up to max_count) |
| `max_count` | capacity of fds array |
| `deadline` | monotonic deadline |
| **returns** | W.IO_OK, W.IO_TIMEOUT, W.IO_PEER_LOST, W.IO_FRAMING_ERR, or W.IO_BACKEND_ERR |

### join_listener

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun join_listener(ln: *Listener, g: *smll.dist.Group, alloc: *std.allocator.Allocator, device: *smll.backend.Device, cfg: Config) smll.dist.Error
```

join a multi-process group as rank 0 using a pre-bound Listener

validates all arguments before taking ownership of ln; once validation succeeds,
ln is consumed and closed before join_listener returns on both success and error.

| Parameter | |
| :--- | :--- |
| `ln` | active Listener owned by rank 0 |
| `g` | empty destination D.Group |
| `alloc` | allocator whose backing outlives g |
| `device` | backend device bound to rank 0 |
| `cfg` | bootstrap configuration (world >= 2, rank == 0) |
| **returns** | D.Error.ok on success, or configuration/allocation/mismatch/timeout/peer_lost/backend |

### join

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun join(g: *smll.dist.Group, alloc: *std.allocator.Allocator, device: *smll.backend.Device, cfg: Config) smll.dist.Error
```

join a local-socket multi-process group (or a socketless single-rank group when world == 1)

| Parameter | |
| :--- | :--- |
| `g` | empty destination D.Group |
| `alloc` | allocator whose backing outlives g |
| `device` | backend device bound to this rank |
| `cfg` | bootstrap configuration |
| **returns** | D.Error.ok on success, or configuration/allocation/mismatch/timeout/peer_lost/backend |

