[smll_be_vk](../README.md) / **p2p**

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

The directory's root module is [`smll_be_vk.p2p`](../p2p.md).

| Module | |
| :--- | :--- |
| [`math`](math.md) | software IEEE-754 and integer reduction arithmetic matching p2p_reduce.mach and smll.dist |
| [`pipeline`](pipeline.md) | embedded p2p_reduce SPIR-V compute pipeline and per-frame descriptor ring |

