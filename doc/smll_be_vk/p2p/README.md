[smll_be_vk](../README.md) / **p2p**

# smll_be_vk.p2p

in-process single-host Vulkan peer-to-peer transport implementing smll.dist.Group

independent handles on the same physical GPU and driver can exchange opaque
FDs for buffers and timeline semaphores using VK_QUEUE_FAMILY_EXTERNAL
ownership transfers and the Vulkan 1.1 p2p_reduce shader. distinct GPUs use
host staging. collectives check every rank before exchanging descriptors.
send and recv also check their endpoints when they run before a collective.
unavailable interop or a failed import selects host staging as well.

The directory's root module is [`smll_be_vk.p2p`](../p2p.md).

| Module | |
| :--- | :--- |
| [`gpu`](gpu.md) | rank-local Vulkan GPU P2P execution, identity checks, validation, and link state |
| [`local`](local.md) | local-socket multi-process Vulkan peer-to-peer transport implementing smll.dist.Group |
| [`math`](math.md) | software IEEE-754 and integer reduction arithmetic matching p2p_reduce.mach and smll.dist |
| [`pipeline`](pipeline.md) | embedded p2p_reduce SPIR-V compute pipeline and per-frame descriptor ring |

| Directory | |
| :--- | :--- |
| [`local/`](local/README.md) | local-socket multi-process Vulkan peer-to-peer transport implementing smll.dist.Group |

