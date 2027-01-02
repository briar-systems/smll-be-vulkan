[smll_be_vk](../README.md) / [p2p](README.md) / **local**

# smll_be_vk.p2p.local

local-socket multi-process Vulkan peer-to-peer transport implementing smll.dist.Group

coordinates independent OS processes over std.net.local streams using same-UID
authentication, a deterministic full-mesh handshake for world > 2, and framed
opaque-FD handoff when all ranks share one exportable physical GPU and driver.
non-matching UUIDs, non-exportable devices, or clean import/export failures
select host-staged execution over the same local streams.

Source: [`src/p2p/local.mach`](../../../src/p2p/local.mach)

## Forwards

| Name | Kind | From | |
| :--- | :--- | :--- | :--- |
| `Config` | `rec` | [`smll_be_vk.p2p.local.bootstrap.Config`](local/bootstrap.md#config) | configuration for joining a local-socket multi-process group |
| `Listener` | `rec` | [`smll_be_vk.p2p.local.bootstrap.Listener`](local/bootstrap.md#listener) | owned listening socket bound for rank-0 local-socket bootstrap |
| `listen` | `fun` | [`smll_be_vk.p2p.local.bootstrap.listen`](local/bootstrap.md#listen) | bind an owned local listener socket using REJECT_STALE and owner-only permissions on POSIX FILESYSTEM |
| `close_listener` | `fun` | [`smll_be_vk.p2p.local.bootstrap.close_listener`](local/bootstrap.md#close_listener) | close and reset an owned bootstrap listener socket if active |
| `join_listener` | `fun` | [`smll_be_vk.p2p.local.bootstrap.join_listener`](local/bootstrap.md#join_listener) | join a multi-process group as rank 0 using a pre-bound Listener |
| `join` | `fun` | [`smll_be_vk.p2p.local.bootstrap.join`](local/bootstrap.md#join) | join a local-socket multi-process group (or a socketless single-rank group when world == 1) |
| `mode` | `fun` | [`smll_be_vk.p2p.local.bootstrap.mode`](local/bootstrap.md#mode) | return the negotiated transport mode for a joined local-socket group |
| `peer_gpu_active` | `fun` | [`smll_be_vk.p2p.local.bootstrap.peer_gpu_active`](local/bootstrap.md#peer_gpu_active) | report whether a joined local-socket group is actively running peer-GPU opaque-FD transport |

