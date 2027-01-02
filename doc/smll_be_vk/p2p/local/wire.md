[smll_be_vk](../../README.md) / [p2p](../README.md) / [local](README.md) / **wire**

# smll_be_vk.p2p.local.wire

wire framing and little-endian codecs for local-socket P2P coordination and FD handoff

Source: [`src/p2p/local/wire.mach`](../../../../src/p2p/local/wire.mach)

| Type | | |
| :--- | :--- | :--- |
| [`WireEndpoint`](#wireendpoint) | `rec` | fixed-size wire encoding of a local transport endpoint |
| [`BootHello`](#boothello) | `rec` | bootstrap hello payload sent by each rank to the coordinator |
| [`BootPlanHeader`](#bootplanheader) | `rec` | bootstrap plan header broadcast from coordinator to ranks before peer_ep_count WireEndpoint records |
| [`PeerHello`](#peerhello) | `rec` | peer handshake greeting proving possession of the session token and rank |
| [`PeerAck`](#peerack) | `rec` | peer handshake acknowledgement proving possession of the session token and rank |
| [`BootFdStatus`](#bootfdstatus) | `rec` | FD import readiness report sent by a rank during bootstrap |
| [`BootCommit`](#bootcommit) | `rec` | final committed transport mode broadcast by the coordinator |
| [`FdBatchHeader`](#fdbatchheader) | `rec` | framing header preceding an FD marker byte and its descriptors |
| [`CtrlHeader`](#ctrlheader) | `rec` | fixed-size runtime control message header |

| Functions | |
| :--- | :--- |
| [`put_u16`](#put_u16) | write a u16 in little-endian byte order |
| [`put_u32`](#put_u32) | write a u32 in little-endian byte order |
| [`put_u64`](#put_u64) | write a u64 in little-endian byte order |
| [`get_u16`](#get_u16) | read a u16 in little-endian byte order |
| [`get_u32`](#get_u32) | read a u32 in little-endian byte order |
| [`get_u64`](#get_u64) | read a u64 in little-endian byte order |
| [`encode_error`](#encode_error) | encode a distributed error variant as a stable wire byte |
| [`decode_error`](#decode_error) | decode a wire error code back into a distributed error variant |
| [`encode_dtype`](#encode_dtype) | encode a tensor dtype variant as a stable non-zero wire byte |
| [`decode_dtype`](#decode_dtype) | decode a wire dtype code into a B.DType variant |
| [`encode_endpoint`](#encode_endpoint) | validate and copy a local transport endpoint into a fixed WireEndpoint record |
| [`decode_endpoint`](#decode_endpoint) | validate and decode a WireEndpoint record into a target-checked local Endpoint |
| [`encode_wire_endpoint`](#encode_wire_endpoint) | serialize a WireEndpoint into its fixed 110-byte wire representation |
| [`decode_wire_endpoint`](#decode_wire_endpoint) | deserialize a fixed 110-byte buffer into a WireEndpoint |
| [`encode_boot_hello`](#encode_boot_hello) | serialize a BootHello message into its fixed 203-byte wire representation |
| [`decode_boot_hello`](#decode_boot_hello) | deserialize a fixed 203-byte buffer into a BootHello message |
| [`encode_boot_plan_header`](#encode_boot_plan_header) | serialize a BootPlanHeader into its fixed 37-byte wire representation |
| [`decode_boot_plan_header`](#decode_boot_plan_header) | deserialize a fixed 37-byte buffer into a BootPlanHeader |
| [`encode_peer_hello`](#encode_peer_hello) | serialize a PeerHello message into its fixed 32-byte wire representation |
| [`decode_peer_hello`](#decode_peer_hello) | deserialize a fixed 32-byte buffer into a PeerHello message |
| [`encode_peer_ack`](#encode_peer_ack) | serialize a PeerAck message into its fixed 32-byte wire representation |
| [`decode_peer_ack`](#decode_peer_ack) | deserialize a fixed 32-byte buffer into a PeerAck message |
| [`encode_boot_fd_status`](#encode_boot_fd_status) | serialize a BootFdStatus message into its fixed 9-byte wire representation |
| [`decode_boot_fd_status`](#decode_boot_fd_status) | deserialize a fixed 9-byte buffer into a BootFdStatus message |
| [`encode_boot_commit`](#encode_boot_commit) | serialize a BootCommit message into its fixed 9-byte wire representation |
| [`decode_boot_commit`](#decode_boot_commit) | deserialize a fixed 9-byte buffer into a BootCommit message |
| [`encode_fd_header`](#encode_fd_header) | serialize an FdBatchHeader into its fixed 24-byte wire representation |
| [`decode_fd_header`](#decode_fd_header) | deserialize and validate a fixed 24-byte buffer into an FdBatchHeader |
| [`encode_ctrl_header`](#encode_ctrl_header) | serialize a CtrlHeader into its fixed 48-byte wire representation |
| [`decode_ctrl_header`](#decode_ctrl_header) | deserialize and validate a fixed 48-byte buffer into a CtrlHeader |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `WIRE_VERSION` | `u8` | `1` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` | wire protocol version for bootstrap, FD batch, and runtime control headers |
| `MAGIC_BOOT` | `[4]u8` | `"SVKB"` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` | magic bytes for bootstrap framing headers ("SVKB") |
| `MAGIC_FD` | `[4]u8` | `"VKFD"` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` | magic bytes for FD batch framing headers ("VKFD") |
| `MAGIC_CTRL` | `[4]u8` | `"SVKC"` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` | magic bytes for runtime control framing headers ("SVKC") |
| `BOOT_HDR_BYTES` | `usize` | `8` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` | fixed byte size of the bootstrap header prefix |
| `BOOT_EP_MAX_BYTES` | `usize` | `108` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` | maximum endpoint name length encoded in a WireEndpoint record |
| `BOOT_EP_WIRE_BYTES` | `usize` | `110` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` | fixed wire size of one WireEndpoint record (kind + len + bytes) |
| `BOOT_HELLO_BYTES` | `usize` | `203` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` | fixed wire size of a BOOT_HELLO message (8-byte header + 195-byte body) |
| `BOOT_PLAN_HDR_BYTES` | `usize` | `37` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` | fixed wire size of a BOOT_PLAN header (8-byte header + 29-byte body, before endpoints) |
| `PEER_HELLO_BYTES` | `usize` | `32` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` | fixed wire size of a PEER_HELLO message (8-byte header + 24-byte body) |
| `PEER_ACK_BYTES` | `usize` | `32` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` | fixed wire size of a PEER_ACK message (8-byte header + 24-byte body) |
| `BOOT_FD_STATUS_BYTES` | `usize` | `9` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` | fixed wire size of a BOOT_FD_STATUS message (8-byte header + 1-byte body) |
| `BOOT_COMMIT_BYTES` | `usize` | `9` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` | fixed wire size of a BOOT_COMMIT message (8-byte header + 1-byte body) |
| `BOOT_HELLO` | `u8` | `1` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` | bootstrap message kinds |
| `BOOT_PLAN` | `u8` | `2` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` |  |
| `PEER_HELLO` | `u8` | `3` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` |  |
| `PEER_ACK` | `u8` | `4` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` |  |
| `BOOT_FD_STATUS` | `u8` | `5` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` |  |
| `BOOT_COMMIT` | `u8` | `6` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` |  |
| `MODE_PENDING` | `u8` | `0` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` | transport mode codes negotiated during bootstrap |
| `MODE_PEER_GPU` | `u8` | `1` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` |  |
| `MODE_HOST_STAGED` | `u8` | `2` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` |  |
| `CAP_DESCRIPTOR_PASSING` | `u32` | `1` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` | bootstrap capability flag bits |
| `CAP_EXPORTABLE` | `u32` | `2` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` |  |
| `FD_STATUS_OK` | `u8` | `0` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` | bootstrap FD import status codes |
| `FD_STATUS_IMPORT_FAILED` | `u8` | `1` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` |  |
| `SESSION_TOKEN_BYTES` | `usize` | `16` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` | length of the random session token exchanged during bootstrap |
| `MAX_FD_BATCH` | `usize` | `4` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` | maximum number of descriptors carried in one FD batch message |
| `FD_HDR_BYTES` | `usize` | `24` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` | fixed wire size of an FD batch header |
| `FD_MARKER` | `u8` | `0xA5` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` | single marker byte sent alongside SCM_RIGHTS descriptors |
| `FD_ROLE_COLL_COMM` | `u8` | `1` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` | FD batch role identifiers |
| `FD_ROLE_COLL_DONE` | `u8` | `2` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` |  |
| `FD_ROLE_RING_FWD` | `u8` | `3` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` |  |
| `FD_ROLE_RING_DONE` | `u8` | `4` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` |  |
| `FD_ROLE_P2P_SEND` | `u8` | `5` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` |  |
| `FD_ROLE_P2P_DONE` | `u8` | `6` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` |  |
| `FD_ROLE_ABORT_LOCAL_EXPORT` | `u8` | `7` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` |  |
| `CTRL_HDR_BYTES` | `usize` | `48` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` | fixed wire size of a runtime control header |
| `CTRL_COLL_PREFLIGHT` | `u8` | `1` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` | runtime control message kinds |
| `CTRL_COLL_PLAN` | `u8` | `2` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` |  |
| `CTRL_COLL_BARRIER` | `u8` | `3` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` |  |
| `CTRL_COLL_DATA` | `u8` | `4` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` |  |
| `CTRL_COLL_DONE` | `u8` | `5` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` |  |
| `CTRL_P2P_PREFLIGHT` | `u8` | `6` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` |  |
| `CTRL_P2P_DATA` | `u8` | `7` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` |  |
| `CTRL_P2P_DONE` | `u8` | `8` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` |  |
| `CTRL_FAULT` | `u8` | `9` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` |  |
| `CTRL_LEAVE` | `u8` | `10` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` |  |
| `IO_OK` | `u8` | `0` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` | transport I/O status codes returned by low-level local-socket helpers |
| `IO_TIMEOUT` | `u8` | `1` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` |  |
| `IO_PEER_LOST` | `u8` | `2` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` |  |
| `IO_FRAMING_ERR` | `u8` | `3` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` |  |
| `IO_BACKEND_ERR` | `u8` | `4` where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY` |  |

## Types

### WireEndpoint

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub rec WireEndpoint {
    kind:  u8;
    len:   u8;
    bytes: [108]u8;
}
```

fixed-size wire encoding of a local transport endpoint

| Field | Type | |
| :--- | :--- | :--- |
| `kind` | `u8` | net_local.FILESYSTEM or net_local.ABSTRACT |
| `len` | `u8` | active byte count in bytes (1..=BOOT_EP_MAX_BYTES) |
| `bytes` | `[108]u8` | endpoint name bytes, zero-filled past len |

### BootHello

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub rec BootHello {
    world:        u64;
    rank:         u64;
    chunk_bytes:  u64;
    caps_flags:   u32;
    sb_align:     u64;
    device_uuid:  [16]u8;
    driver_uuid:  [16]u8;
    pci_bus_info: u8;
    pci_domain:   u32;
    pci_bus:      u32;
    pci_device:   u32;
    pci_function: u32;
    peer_ep:      WireEndpoint;
}
```

bootstrap hello payload sent by each rank to the coordinator

| Field | Type | |
| :--- | :--- | :--- |
| `world` | `u64` | total rank count requested by this rank |
| `rank` | `u64` | zero-based rank index claimed by this rank |
| `chunk_bytes` | `u64` | local chunk byte size |
| `caps_flags` | `u32` | bitmask of CAP_DESCRIPTOR_PASSING and CAP_EXPORTABLE |
| `sb_align` | `u64` | device storage buffer offset alignment |
| `device_uuid` | `[16]u8` | physical Vulkan device UUID |
| `driver_uuid` | `[16]u8` | Vulkan driver UUID |
| `pci_bus_info` | `u8` | nonzero when diagnostic PCI fields are populated |
| `pci_domain` | `u32` | diagnostic PCI domain |
| `pci_bus` | `u32` | diagnostic PCI bus |
| `pci_device` | `u32` | diagnostic PCI device |
| `pci_function` | `u32` | diagnostic PCI function |
| `peer_ep` | `WireEndpoint` | peer listener endpoint advertised by this rank |

### BootPlanHeader

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub rec BootPlanHeader {
    session_token: [16]u8;
    planned_mode:  u8;
    slot_stride:   u64;
    peer_ep_count: u32;
}
```

bootstrap plan header broadcast from coordinator to ranks before peer_ep_count WireEndpoint records

| Field | Type | |
| :--- | :--- | :--- |
| `session_token` | `[16]u8` | random session identifier authenticating peer connections |
| `planned_mode` | `u8` | MODE_PENDING, MODE_PEER_GPU, or MODE_HOST_STAGED |
| `slot_stride` | `u64` | aligned byte stride per communication slot |
| `peer_ep_count` | `u32` | number of WireEndpoint records immediately following on the wire |

### PeerHello

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub rec PeerHello {
    session_token: [16]u8;
    rank:          u64;
}
```

peer handshake greeting proving possession of the session token and rank

| Field | Type | |
| :--- | :--- | :--- |
| `session_token` | `[16]u8` | session identifier from BootPlanHeader |
| `rank` | `u64` | sender rank index |

### PeerAck

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub rec PeerAck {
    session_token: [16]u8;
    rank:          u64;
}
```

peer handshake acknowledgement proving possession of the session token and rank

| Field | Type | |
| :--- | :--- | :--- |
| `session_token` | `[16]u8` | session identifier from BootPlanHeader |
| `rank` | `u64` | responder rank index |

### BootFdStatus

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub rec BootFdStatus {
    status: u8;
}
```

FD import readiness report sent by a rank during bootstrap

| Field | Type | |
| :--- | :--- | :--- |
| `status` | `u8` | FD_STATUS_OK or FD_STATUS_IMPORT_FAILED |

### BootCommit

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub rec BootCommit {
    final_mode: u8;
}
```

final committed transport mode broadcast by the coordinator

| Field | Type | |
| :--- | :--- | :--- |
| `final_mode` | `u8` | MODE_PEER_GPU or MODE_HOST_STAGED |

### FdBatchHeader

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub rec FdBatchHeader {
    role:      u8;
    count:     u16;
    byte_size: u64;
    seq:       u32;
}
```

framing header preceding an FD marker byte and its descriptors

| Field | Type | |
| :--- | :--- | :--- |
| `role` | `u8` | one of FD_ROLE_* (1..=7) |
| `count` | `u16` | number of descriptors carried (0..=MAX_FD_BATCH; 0 for FD_ROLE_ABORT_LOCAL_EXPORT) |
| `byte_size` | `u64` | exported buffer size in bytes associated with this batch |
| `seq` | `u32` | sequence number identifying the slot or transfer |

### CtrlHeader

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub rec CtrlHeader {
    kind:         u8;
    op_or_role:   u8;
    rop_or_dtype: u8;
    err_code:     u8;
    seq:          u64;
    count:        u64;
    arg0:         u64;
    arg1:         u64;
    flags:        u64;
}
```

fixed-size runtime control message header

| Field | Type | |
| :--- | :--- | :--- |
| `kind` | `u8` | one of CTRL_* (1..=10) |
| `op_or_role` | `u8` | collective op code or role metadata |
| `rop_or_dtype` | `u8` | reduction op or encoded dtype metadata |
| `err_code` | `u8` | encoded D.Error code |
| `seq` | `u64` | collective or P2P sequence number |
| `count` | `u64` | element or byte count |
| `arg0` | `u64` | first operation-specific argument |
| `arg1` | `u64` | second operation-specific argument |
| `flags` | `u64` | operation-specific flag bits |

## Functions

### put_u16

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun put_u16(dst: *u8, v: u16)
```

write a u16 in little-endian byte order

| Parameter | |
| :--- | :--- |
| `dst` | destination buffer with at least 2 writable bytes |
| `v` | value to encode |

### put_u32

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun put_u32(dst: *u8, v: u32)
```

write a u32 in little-endian byte order

| Parameter | |
| :--- | :--- |
| `dst` | destination buffer with at least 4 writable bytes |
| `v` | value to encode |

### put_u64

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun put_u64(dst: *u8, v: u64)
```

write a u64 in little-endian byte order

| Parameter | |
| :--- | :--- |
| `dst` | destination buffer with at least 8 writable bytes |
| `v` | value to encode |

### get_u16

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun get_u16(src: *u8) u16
```

read a u16 in little-endian byte order

| Parameter | |
| :--- | :--- |
| `src` | source buffer with at least 2 readable bytes |
| **returns** | decoded value |

### get_u32

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun get_u32(src: *u8) u32
```

read a u32 in little-endian byte order

| Parameter | |
| :--- | :--- |
| `src` | source buffer with at least 4 readable bytes |
| **returns** | decoded value |

### get_u64

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun get_u64(src: *u8) u64
```

read a u64 in little-endian byte order

| Parameter | |
| :--- | :--- |
| `src` | source buffer with at least 8 readable bytes |
| **returns** | decoded value |

### encode_error

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun encode_error(e: smll.dist.Error) u8
```

encode a distributed error variant as a stable wire byte

| Parameter | |
| :--- | :--- |
| `e` | error value to encode |
| **returns** | wire error code (0..=12) |

### decode_error

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun decode_error(code: u8) smll.dist.Error
```

decode a wire error code back into a distributed error variant

| Parameter | |
| :--- | :--- |
| `code` | wire error code |
| **returns** | matching D.Error, or D.Error.backend for unknown codes |

### encode_dtype

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun encode_dtype(dt: smll.backend.DType) u8
```

encode a tensor dtype variant as a stable non-zero wire byte

| Parameter | |
| :--- | :--- |
| `dt` | dtype value to encode |
| **returns** | wire dtype code (1..=7) |

### decode_dtype

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun decode_dtype(code: u8, out: *smll.backend.DType) u1
```

decode a wire dtype code into a B.DType variant

| Parameter | |
| :--- | :--- |
| `code` | wire dtype code (1..=7) |
| `out` | destination dtype pointer |
| **returns** | 1 on success, 0 on nil output or unknown code |

### encode_endpoint

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun encode_endpoint(ep: *std.net.local.Endpoint, out: *WireEndpoint) u1
```

validate and copy a local transport endpoint into a fixed WireEndpoint record

| Parameter | |
| :--- | :--- |
| `ep` | source endpoint |
| `out` | destination WireEndpoint |
| **returns** | 1 on success, 0 if arguments are nil or endpoint kind/length is invalid |

### decode_endpoint

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun decode_endpoint(we: *WireEndpoint, out: *std.net.local.Endpoint) u1
```

validate and decode a WireEndpoint record into a target-checked local Endpoint

| Parameter | |
| :--- | :--- |
| `we` | source WireEndpoint |
| `out` | destination net_local.Endpoint |
| **returns** | 1 on success, 0 if invalid or unsupported on the build target |

### encode_wire_endpoint

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun encode_wire_endpoint(we: *WireEndpoint, out: *[110]u8) u1
```

serialize a WireEndpoint into its fixed 110-byte wire representation

| Parameter | |
| :--- | :--- |
| `we` | source WireEndpoint |
| `out` | destination 110-byte buffer |
| **returns** | 1 on success, 0 if invalid |

### decode_wire_endpoint

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun decode_wire_endpoint(buf: *[110]u8, out: *WireEndpoint) u1
```

deserialize a fixed 110-byte buffer into a WireEndpoint

| Parameter | |
| :--- | :--- |
| `buf` | source 110-byte buffer |
| `out` | destination WireEndpoint |
| **returns** | 1 on success, 0 if kind, length, or trailing padding is invalid |

### encode_boot_hello

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun encode_boot_hello(h: *BootHello, out: *[203]u8) u1
```

serialize a BootHello message into its fixed 203-byte wire representation

| Parameter | |
| :--- | :--- |
| `h` | source BootHello |
| `out` | destination 203-byte buffer |
| **returns** | 1 on success, 0 if arguments or embedded peer_ep are invalid |

### decode_boot_hello

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun decode_boot_hello(buf: *[203]u8, out: *BootHello) u1
```

deserialize a fixed 203-byte buffer into a BootHello message

| Parameter | |
| :--- | :--- |
| `buf` | source 203-byte buffer |
| `out` | destination BootHello |
| **returns** | 1 on success, 0 on bad header or invalid embedded peer_ep |

### encode_boot_plan_header

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun encode_boot_plan_header(h: *BootPlanHeader, out: *[37]u8) u1
```

serialize a BootPlanHeader into its fixed 37-byte wire representation

| Parameter | |
| :--- | :--- |
| `h` | source BootPlanHeader |
| `out` | destination 37-byte buffer |
| **returns** | 1 on success, 0 if arguments or planned_mode are invalid |

### decode_boot_plan_header

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun decode_boot_plan_header(buf: *[37]u8, out: *BootPlanHeader) u1
```

deserialize a fixed 37-byte buffer into a BootPlanHeader

| Parameter | |
| :--- | :--- |
| `buf` | source 37-byte buffer |
| `out` | destination BootPlanHeader |
| **returns** | 1 on success, 0 on bad header or invalid planned_mode |

### encode_peer_hello

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun encode_peer_hello(h: *PeerHello, out: *[32]u8) u1
```

serialize a PeerHello message into its fixed 32-byte wire representation

| Parameter | |
| :--- | :--- |
| `h` | source PeerHello |
| `out` | destination 32-byte buffer |
| **returns** | 1 on success, 0 if arguments are nil |

### decode_peer_hello

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun decode_peer_hello(buf: *[32]u8, out: *PeerHello) u1
```

deserialize a fixed 32-byte buffer into a PeerHello message

| Parameter | |
| :--- | :--- |
| `buf` | source 32-byte buffer |
| `out` | destination PeerHello |
| **returns** | 1 on success, 0 on bad header |

### encode_peer_ack

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun encode_peer_ack(h: *PeerAck, out: *[32]u8) u1
```

serialize a PeerAck message into its fixed 32-byte wire representation

| Parameter | |
| :--- | :--- |
| `h` | source PeerAck |
| `out` | destination 32-byte buffer |
| **returns** | 1 on success, 0 if arguments are nil |

### decode_peer_ack

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun decode_peer_ack(buf: *[32]u8, out: *PeerAck) u1
```

deserialize a fixed 32-byte buffer into a PeerAck message

| Parameter | |
| :--- | :--- |
| `buf` | source 32-byte buffer |
| `out` | destination PeerAck |
| **returns** | 1 on success, 0 on bad header |

### encode_boot_fd_status

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun encode_boot_fd_status(h: *BootFdStatus, out: *[9]u8) u1
```

serialize a BootFdStatus message into its fixed 9-byte wire representation

| Parameter | |
| :--- | :--- |
| `h` | source BootFdStatus |
| `out` | destination 9-byte buffer |
| **returns** | 1 on success, 0 if arguments or status are invalid |

### decode_boot_fd_status

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun decode_boot_fd_status(buf: *[9]u8, out: *BootFdStatus) u1
```

deserialize a fixed 9-byte buffer into a BootFdStatus message

| Parameter | |
| :--- | :--- |
| `buf` | source 9-byte buffer |
| `out` | destination BootFdStatus |
| **returns** | 1 on success, 0 on bad header or invalid status |

### encode_boot_commit

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun encode_boot_commit(h: *BootCommit, out: *[9]u8) u1
```

serialize a BootCommit message into its fixed 9-byte wire representation

| Parameter | |
| :--- | :--- |
| `h` | source BootCommit |
| `out` | destination 9-byte buffer |
| **returns** | 1 on success, 0 if arguments or final_mode are invalid |

### decode_boot_commit

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun decode_boot_commit(buf: *[9]u8, out: *BootCommit) u1
```

deserialize a fixed 9-byte buffer into a BootCommit message

| Parameter | |
| :--- | :--- |
| `buf` | source 9-byte buffer |
| `out` | destination BootCommit |
| **returns** | 1 on success, 0 on bad header or invalid final_mode |

### encode_fd_header

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun encode_fd_header(h: *FdBatchHeader, out: *[24]u8) u1
```

serialize an FdBatchHeader into its fixed 24-byte wire representation

| Parameter | |
| :--- | :--- |
| `h` | source FdBatchHeader |
| `out` | destination 24-byte buffer |
| **returns** | 1 on success, 0 if arguments, role, or count are invalid |

### decode_fd_header

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun decode_fd_header(buf: *[24]u8, out: *FdBatchHeader) u1
```

deserialize and validate a fixed 24-byte buffer into an FdBatchHeader

| Parameter | |
| :--- | :--- |
| `buf` | source 24-byte buffer |
| `out` | destination FdBatchHeader |
| **returns** | 1 on success, 0 on bad magic, version, role, reserved field, or count |

### encode_ctrl_header

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun encode_ctrl_header(h: *CtrlHeader, out: *[48]u8) u1
```

serialize a CtrlHeader into its fixed 48-byte wire representation

| Parameter | |
| :--- | :--- |
| `h` | source CtrlHeader |
| `out` | destination 48-byte buffer |
| **returns** | 1 on success, 0 if arguments or kind are invalid |

### decode_ctrl_header

Only where `capability.HAS_SOCKETS && capability.HAS_CLOCK && capability.HAS_FILES && capability.HAS_PROCESS && capability.HAS_THREADS && capability.HAS_ENTROPY`.

```mach
pub fun decode_ctrl_header(buf: *[48]u8, out: *CtrlHeader) u1
```

deserialize and validate a fixed 48-byte buffer into a CtrlHeader

| Parameter | |
| :--- | :--- |
| `buf` | source 48-byte buffer |
| `out` | destination CtrlHeader |
| **returns** | 1 on success, 0 on bad magic or unknown kind |

