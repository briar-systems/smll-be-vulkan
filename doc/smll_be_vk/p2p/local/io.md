[smll_be_vk](../../README.md) / [p2p](../README.md) / [local](README.md) / **io**

# smll_be_vk.p2p.local.io

deadline-bounded local-socket I/O, FD-marker framing, and peer health polling

Source: [`src/p2p/local/io.mach`](../../../../src/p2p/local/io.mach)

Uses types from [`smll_be_vk.p2p.local.wire`](wire.md).

| Type | | |
| :--- | :--- | :--- |
| [`PeerConn`](#peerconn) | `rec` | per-peer local-socket connection state with partial header buffer and FIFO control inbox |

| Functions | |
| :--- | :--- |
| [`peer_init`](#peer_init) | initialize a PeerConn over an open nonblocking stream |
| [`peer_close`](#peer_close) | close a PeerConn stream if still open |
| [`inbox_push`](#inbox_push) | push a decoded control header into the peer's FIFO inbox |
| [`inbox_pop`](#inbox_pop) | pop the oldest control header from the peer's FIFO inbox |
| [`inbox_peek_at`](#inbox_peek_at) | inspect a queued control header at logical FIFO index idx without removing it |
| [`inbox_remove_at`](#inbox_remove_at) | remove the queued control header at logical FIFO index idx while preserving order |
| [`inbox_has_data`](#inbox_has_data) | return nonzero when peer's FIFO inbox holds a DATA header whose payload follows on the socket |
| [`wait_readable_slice`](#wait_readable_slice) | wait up to WAIT_SLICE_MS (clamped to deadline) for a socket handle to become readable |
| [`set_nonblocking`](#set_nonblocking) | switch a local stream socket into nonblocking mode |
| [`accept_deadline`](#accept_deadline) | accept one connection before deadline and immediately place it in nonblocking mode |
| [`connect_deadline`](#connect_deadline) | connect to a local endpoint before deadline and immediately place the stream in nonblocking mode |
| [`read_plain_exact_deadline`](#read_plain_exact_deadline) | read exactly len plain bytes before deadline without accepting descriptor rights |
| [`read_fd_marker_deadline`](#read_fd_marker_deadline) | read the single FD_MARKER byte together with expected_count descriptors before deadline |
| [`write_plain_all_deadline`](#write_plain_all_deadline) | write all len plain bytes before deadline |
| [`write_fd_marker_deadline`](#write_fd_marker_deadline) | write the single FD_MARKER byte together with borrowed descriptors before deadline |
| [`poll_peer_health`](#poll_peer_health) | non-blockingly drain available control headers into peer's inbox and surface faults or disconnects |
| [`send_ctrl_header`](#send_ctrl_header) | encode and send a 48-byte control header before deadline while polling peer health on backpressure |
| [`send_payload_chunked`](#send_payload_chunked) | send a payload buffer before deadline while polling peer health on backpressure |
| [`recv_ctrl_header`](#recv_ctrl_header) | receive the next control header from FIFO inbox or socket before deadline |
| [`recv_payload_exact`](#recv_payload_exact) | receive exactly len payload bytes before deadline with no buffered control headers present |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `INBOX_CAP` | `usize` | `4` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` | capacity of a peer connection's FIFO control-header inbox |
| `WAIT_SLICE_MS` | `u64` | `5` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` | maximum single poll wait slice in milliseconds so faults and deadlines stay responsive |
| `WRITE_RETRY_MS` | `u64` | `1` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` | sleep interval in milliseconds between nonblocking write retries |
| `WAIT_SLICE` | `u8` | `0` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` | wait_readable_slice return codes |
| `WAIT_READABLE` | `u8` | `1` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` |  |
| `WAIT_EXPIRED` | `u8` | `2` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` |  |
| `WAIT_ERROR` | `u8` | `3` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` |  |

## Types

### PeerConn

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub rec PeerConn {
    stream:     std.net.local.Stream;
    open:       u1;
    lost:       u1;
    faulted:    u1;
    fault_err:  smll.dist.Error;
    rx_buf:     [48]u8;
    rx_got:     usize;
    inbox:      [4]smll_be_vk.p2p.local.wire.CtrlHeader;
    inbox_head: usize;
    inbox_len:  usize;
}
```

per-peer local-socket connection state with partial header buffer and FIFO control inbox

| Field | Type | |
| :--- | :--- | :--- |
| `stream` | `std.net.local.Stream` | underlying nonblocking local byte stream |
| `open` | `u1` | nonzero while stream has not been closed |
| `lost` | `u1` | nonzero once EOF, disconnect, or CTRL_LEAVE was observed |
| `faulted` | `u1` | nonzero once a fatal framing, backend, or peer CTRL_FAULT error occurred |
| `fault_err` | `smll.dist.Error` | recorded fatal error when faulted is nonzero |
| `rx_buf` | `[48]u8` | partial control-header receive buffer |
| `rx_got` | `usize` | number of valid bytes currently buffered in rx_buf (0..48) |
| `inbox` | `[4]smll_be_vk.p2p.local.wire.CtrlHeader` | FIFO ring buffer of unread decoded control headers |
| `inbox_head` | `usize` | index of the oldest entry in inbox |
| `inbox_len` | `usize` | number of valid entries currently queued in inbox |

## Functions

### peer_init

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun peer_init(peer: *PeerConn, stream: std.net.local.Stream)
```

initialize a PeerConn over an open nonblocking stream

| Parameter | |
| :--- | :--- |
| `peer` | destination connection record |
| `stream` | open stream taken into peer ownership |

### peer_close

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun peer_close(peer: *PeerConn, graceful: u1)
```

close a PeerConn stream if still open

| Parameter | |
| :--- | :--- |
| `peer` | connection record to close |
| `graceful` | nonzero for lifecycle.GRACEFUL shutdown, zero for lifecycle.ABORTIVE |

### inbox_push

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun inbox_push(peer: *PeerConn, hdr: *smll_be_vk.p2p.local.wire.CtrlHeader) u1
```

push a decoded control header into the peer's FIFO inbox

| Parameter | |
| :--- | :--- |
| `peer` | destination connection record |
| `hdr` | control header to enqueue |
| **returns** | 1 on success, 0 if arguments are nil or inbox is full |

### inbox_pop

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun inbox_pop(peer: *PeerConn, out: *smll_be_vk.p2p.local.wire.CtrlHeader) u1
```

pop the oldest control header from the peer's FIFO inbox

| Parameter | |
| :--- | :--- |
| `peer` | source connection record |
| `out` | destination header record |
| **returns** | 1 on success, 0 if arguments are nil or inbox is empty |

### inbox_peek_at

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun inbox_peek_at(peer: *PeerConn, idx: usize, out: *smll_be_vk.p2p.local.wire.CtrlHeader) u1
```

inspect a queued control header at logical FIFO index idx without removing it

| Parameter | |
| :--- | :--- |
| `peer` | source connection record |
| `idx` | zero-based offset from inbox_head |
| `out` | destination header record |
| **returns** | 1 on success, 0 if arguments are nil or idx >= inbox_len |

### inbox_remove_at

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun inbox_remove_at(peer: *PeerConn, idx: usize)
```

remove the queued control header at logical FIFO index idx while preserving order

| Parameter | |
| :--- | :--- |
| `peer` | connection record to mutate |
| `idx` | zero-based offset from inbox_head |

### inbox_has_data

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun inbox_has_data(peer: *PeerConn) u1
```

return nonzero when peer's FIFO inbox holds a DATA header whose payload follows on the socket

| Parameter | |
| :--- | :--- |
| `peer` | connection record to inspect |
| **returns** | 1 if CTRL_COLL_DATA or CTRL_P2P_DATA is queued in inbox, 0 otherwise |

### wait_readable_slice

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun wait_readable_slice(handle: usize, deadline: std.chrono.time.Instant) u8
```

wait up to WAIT_SLICE_MS (clamped to deadline) for a socket handle to become readable

| Parameter | |
| :--- | :--- |
| `handle` | native socket handle |
| `deadline` | monotonic deadline |
| **returns** | WAIT_READABLE, WAIT_SLICE (slice elapsed or interrupted before deadline), WAIT_EXPIRED, or WAIT_ERROR |

### set_nonblocking

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun set_nonblocking(stream: *std.net.local.Stream) u1
```

switch a local stream socket into nonblocking mode

| Parameter | |
| :--- | :--- |
| `stream` | open stream to configure |
| **returns** | 1 on success, 0 if stream is nil or OS call fails |

### accept_deadline

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun accept_deadline(ln: *std.net.local.Listener, deadline: std.chrono.time.Instant, out: *std.net.local.Stream) u8
```

accept one connection before deadline and immediately place it in nonblocking mode

| Parameter | |
| :--- | :--- |
| `ln` | listening local socket |
| `deadline` | monotonic deadline |
| `out` | receives the accepted nonblocking stream on W.IO_OK |
| **returns** | W.IO_OK, W.IO_TIMEOUT, or W.IO_BACKEND_ERR |

### connect_deadline

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun connect_deadline(ep: std.net.local.Endpoint, deadline: std.chrono.time.Instant, out: *std.net.local.Stream) u8
```

connect to a local endpoint before deadline and immediately place the stream in nonblocking mode

| Parameter | |
| :--- | :--- |
| `ep` | remote local endpoint |
| `deadline` | monotonic deadline |
| `out` | receives the connected nonblocking stream on W.IO_OK |
| **returns** | W.IO_OK, W.IO_TIMEOUT, or W.IO_BACKEND_ERR |

### read_plain_exact_deadline

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun read_plain_exact_deadline(stream: *std.net.local.Stream, buf: *u8, len: usize, deadline: std.chrono.time.Instant) u8
```

read exactly len plain bytes before deadline without accepting descriptor rights

| Parameter | |
| :--- | :--- |
| `stream` | nonblocking local stream |
| `buf` | destination buffer |
| `len` | exact number of bytes to read |
| `deadline` | monotonic deadline |
| **returns** | W.IO_OK, W.IO_TIMEOUT, W.IO_PEER_LOST, W.IO_FRAMING_ERR, or W.IO_BACKEND_ERR |

### read_fd_marker_deadline

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun read_fd_marker_deadline(stream: *std.net.local.Stream, fds: *std.net.local.Descriptor, expected_count: usize, deadline: std.chrono.time.Instant) u8
```

read the single FD_MARKER byte together with expected_count descriptors before deadline

| Parameter | |
| :--- | :--- |
| `stream` | nonblocking local stream |
| `fds` | caller array receiving expected_count descriptors (pre-filled invalid) |
| `expected_count` | exact descriptor count expected (1..=W.MAX_FD_BATCH) |
| `deadline` | monotonic deadline |
| **returns** | W.IO_OK, W.IO_TIMEOUT, W.IO_PEER_LOST, W.IO_FRAMING_ERR, or W.IO_BACKEND_ERR |

### write_plain_all_deadline

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun write_plain_all_deadline(stream: *std.net.local.Stream, buf: *u8, len: usize, deadline: std.chrono.time.Instant) u8
```

write all len plain bytes before deadline

| Parameter | |
| :--- | :--- |
| `stream` | nonblocking local stream |
| `buf` | source buffer |
| `len` | exact number of bytes to write |
| `deadline` | monotonic deadline |
| **returns** | W.IO_OK, W.IO_TIMEOUT, W.IO_PEER_LOST, or W.IO_BACKEND_ERR |

### write_fd_marker_deadline

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun write_fd_marker_deadline(stream: *std.net.local.Stream, fds: *std.net.local.Descriptor, count: usize, deadline: std.chrono.time.Instant) u8
```

write the single FD_MARKER byte together with borrowed descriptors before deadline

retries only while zero bytes have been accepted so descriptors are never sent twice

| Parameter | |
| :--- | :--- |
| `stream` | nonblocking local stream |
| `fds` | borrowed descriptors (caller retains ownership) |
| `count` | number of descriptors to send (1..=W.MAX_FD_BATCH) |
| `deadline` | monotonic deadline |
| **returns** | W.IO_OK, W.IO_TIMEOUT, W.IO_PEER_LOST, W.IO_FRAMING_ERR, or W.IO_BACKEND_ERR |

### poll_peer_health

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun poll_peer_health(peer: *PeerConn) smll.dist.Error
```

non-blockingly drain available control headers into peer's inbox and surface faults or disconnects

stops immediately after queueing CTRL_COLL_DATA or CTRL_P2P_DATA so trailing payload bytes
are never consumed as a control header

| Parameter | |
| :--- | :--- |
| `peer` | connection record to inspect |
| **returns** | D.Error.ok when healthy, or the observed fault/disconnect error |

### send_ctrl_header

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun send_ctrl_header(peer: *PeerConn, hdr: *smll_be_vk.p2p.local.wire.CtrlHeader, deadline: std.chrono.time.Instant) smll.dist.Error
```

encode and send a 48-byte control header before deadline while polling peer health on backpressure

| Parameter | |
| :--- | :--- |
| `peer` | destination connection record |
| `hdr` | control header to encode and send |
| `deadline` | monotonic deadline |
| **returns** | D.Error.ok on success, or timeout/fault/peer_lost/mismatch/backend error |

### send_payload_chunked

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun send_payload_chunked(peer: *PeerConn, data: *u8, len: usize, deadline: std.chrono.time.Instant) smll.dist.Error
```

send a payload buffer before deadline while polling peer health on backpressure

| Parameter | |
| :--- | :--- |
| `peer` | destination connection record |
| `data` | source payload bytes |
| `len` | number of bytes to send |
| `deadline` | monotonic deadline |
| **returns** | D.Error.ok on success, or timeout/fault/peer_lost/backend error |

### recv_ctrl_header

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun recv_ctrl_header(peer: *PeerConn, out: *smll_be_vk.p2p.local.wire.CtrlHeader, deadline: std.chrono.time.Instant) smll.dist.Error
```

receive the next control header from FIFO inbox or socket before deadline

| Parameter | |
| :--- | :--- |
| `peer` | source connection record |
| `out` | destination control header |
| `deadline` | monotonic deadline |
| **returns** | D.Error.ok on success, or timeout/fault/peer_lost/mismatch/backend error |

### recv_payload_exact

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun recv_payload_exact(peer: *PeerConn, buf: *u8, len: usize, deadline: std.chrono.time.Instant) smll.dist.Error
```

receive exactly len payload bytes before deadline with no buffered control headers present

| Parameter | |
| :--- | :--- |
| `peer` | source connection record |
| `buf` | destination payload buffer |
| `len` | exact number of payload bytes to read |
| `deadline` | monotonic deadline |
| **returns** | D.Error.ok on success, or mismatch/timeout/fault/peer_lost/backend error |

