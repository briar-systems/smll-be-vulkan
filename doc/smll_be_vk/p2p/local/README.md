[smll_be_vk](../../README.md) / [p2p](../README.md) / **local**

# smll_be_vk.p2p.local

local-socket multi-process Vulkan peer-to-peer transport implementing smll.dist.Group

coordinates independent OS processes over std.net.local streams using same-UID
authentication, a deterministic full-mesh handshake for world > 2, and framed
opaque-FD handoff when all ranks share one exportable physical GPU and driver.
non-matching UUIDs, non-exportable devices, or clean import/export failures
select host-staged execution over the same local streams.

The directory's root module is [`smll_be_vk.p2p.local`](../local.md).

| Module | |
| :--- | :--- |
| [`bootstrap`](bootstrap.md) | local-socket multi-process bootstrap, peer authentication, mesh connect, and opaque-FD handoff |
| [`exec`](exec.md) | local-socket multi-process collective, point-to-point, and teardown executors |
| [`io`](io.md) | deadline-bounded local-socket I/O, FD-marker framing, and peer health polling |
| [`wire`](wire.md) | wire framing and little-endian codecs for local-socket P2P coordination and FD handoff |

