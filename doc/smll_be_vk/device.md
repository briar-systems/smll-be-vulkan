[smll_be_vk](README.md) / **device**

# smll_be_vk.device

independent Vulkan compute devices. serialize calls to each device and keep its loader alive

Source: [`src/device.mach`](../../src/device.mach)

Uses types from [`smll_be_vk.cooperative`](cooperative.md).

| Type | | |
| :--- | :--- | :--- |
| [`Interop`](#interop) | `rec` | external memory, semaphore, and device identity state captured at open |
| [`QuarantineReq`](#quarantinereq) | `rec` | per-pin timeline semaphore requirement keeping a quarantined allocation alive |
| [`Allocation`](#allocation) | `rec` | one buffer bound to a region of a block or to dedicated driver memory |
| [`FrameFault`](#framefault) | `tag` | terminal or recoverable lifecycle fault recorded on a frame slot |
| [`SemRecord`](#semrecord) | `rec` | device-owned semaphore tracking record allowing zero-alloc deferred destruction |
| [`PipelineRecord`](#pipelinerecord) | `rec` | device-owned P2P pipeline handles retained with generation-bounded retirement until safe to destroy |
| [`Frame`](#frame) | `rec` | one command buffer recorded while earlier ones execute, with its own descriptors and staging range |
| [`Device`](#device) | `rec` | device state owned by an open Vulkan backend handle |
| [`Config`](#config) | `rec` | options for Vulkan devices opened through a driver |
| [`Capabilities`](#capabilities) | `rec` | enabled compute features, independent of which built-in matrix kernels can run |
| [`Program`](#program) | `rec` | custom compute shader and optional pipeline settings, borrowed only through compile |

| Functions | |
| :--- | :--- |
| [`has_fault`](#has_fault) | whether the device has recorded a sticky or frame lifecycle fault |
| [`has_queued_or_fault`](#has_queued_or_fault) | whether the device has any active fault, recording frame, or unproven submission |
| [`mark_device_lost`](#mark_device_lost) | record sticky device loss after Vulkan returns ERROR_DEVICE_LOST |
| [`record_allocator`](#record_allocator) | return the device-owned thread-safe allocator used for tracking records |
| [`alloc_quarantine_req`](#alloc_quarantine_req) | allocate a zero-initialized QuarantineReq from the device record heap |
| [`free_quarantine_req`](#free_quarantine_req) | release a QuarantineReq back to the device record heap |
| [`alloc_sem_record`](#alloc_sem_record) | allocate a zero-initialized SemRecord from the device record heap |
| [`free_sem_record`](#free_sem_record) | release a SemRecord back to the device record heap |
| [`defer_sem_record`](#defer_sem_record) | link a SemRecord onto Device.retained_sems without allocating |
| [`alloc_pipeline_record`](#alloc_pipeline_record) | allocate a zero-initialized PipelineRecord from the device record heap |
| [`free_pipeline_record`](#free_pipeline_record) | destroy all Vulkan handles in r and release it back to the device record heap |
| [`release_pipeline_record`](#release_pipeline_record) | poll completed frames and destroy a P2P pipeline record immediately, or retain it tagged with the current frame generation |
| [`has_frame_sem`](#has_frame_sem) | whether any unproven frame submission still references sem |
| [`end_frame`](#end_frame) | end recording on f, marking the device and frame discarded on failure or prior device loss |
| [`finish_submit`](#finish_submit) | finalize a frame after queue submission without retrying or advancing on error |
| [`has_quarantined_sem`](#has_quarantined_sem) | whether any unproven quarantined allocation still references sem |
| [`quarantine_alloc_req`](#quarantine_alloc_req) | attach a preallocated per-pin timeline requirement and quarantine an allocation |
| [`quarantine_alloc`](#quarantine_alloc) | move an allocation onto the device quarantine list |
| [`reclaim_quarantine_dev`](#reclaim_quarantine_dev) | non-blocking poll of quarantined allocations, freeing only those proven complete by timeline counters |
| [`resolve_device`](#resolve_device) | validate that d is an open Vulkan backend device and return its state |
| [`driver`](#driver) | expose the Vulkan adapters accessible through the supplied loader |
| [`configured`](#configured) | expose the Vulkan adapters accessible through the supplied options |
| [`cache`](#cache) | serialize the device's Vulkan pipeline cache into out |
| [`capabilities`](#capabilities-1) | read the features enabled at open without querying the driver or borrowing device state |
| [`compile`](#compile) | compile a custom SPIR-V compute pipeline on d, reusing its pipeline cache |
| [`kind`](#kind) | first memory type allowed by bits that has every wanted property |
| [`words`](#words) | shader words covering a byte count, at least one so every buffer can be bound |
| [`create_dedicated`](#create_dedicated) | allocate a dedicated buffer and VkDeviceMemory, bypassing the shared 64 MiB block pool |
| [`free_allocation`](#free_allocation) | destroy a buffer and its backing memory without touching any block pool if dedicated |
| [`release_alloc`](#release_alloc) | poll completed frames and release an unpinned, unquarantined allocation back to its owner, or retain it without blocking tagged with the current frame generation |
| [`order_frame`](#order_frame) | order the next command of a frame, reading a, b and w and writing y, after every earlier access it conflicts with |
| [`invalidate_bindings`](#invalidate_bindings) | clear cached pipeline and descriptor bindings so the next backend dispatch rebinds cleanly |
| [`begin_frame`](#begin_frame) | start recording into the current frame, first waiting for its previous submission |
| [`flush_frames`](#flush_frames) | submit the current frame, if any commands were recorded, and move to the next |
| [`settle_frames`](#settle_frames) | submit recorded work and wait until the queue has finished all of it |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `INVALID` | `u32` | `0xffffffff` |  |
| `FRAMES` | `u32` | `3` |  |
| `WORD` | `usize` | `4` |  |
| `HOST_MEMORY` | `u32` | `vk.MEMORY_PROPERTY_HOST_VISIBLE_BIT \| vk.MEMORY_PROPERTY_HOST_COHERENT_BIT` |  |
| `LOCAL` | `u32` | `vk.MEMORY_PROPERTY_DEVICE_LOCAL_BIT` |  |
| `USAGE` | `u32` | `vk.BUFFER_USAGE_STORAGE_BUFFER_BIT \| vk.BUFFER_USAGE_TRANSFER_SRC_BIT \| vk.BUFFER_USAGE_TRANSFER_DST_BIT` |  |

## Types

### Interop

```mach
pub rec Interop {
    exportable:                  u1;
    api_version:                 u32;
    external_memory_fd:          u1;
    external_semaphore_fd:       u1;
    external_memory_win32:       u1;
    external_semaphore_win32:    u1;
    external_memory_dma_buf:     u1;
    pci_bus_info:                u1;
    queue_family_foreign:        u1;
    timeline_semaphore:          u1;
    synchronization2:            u1;
    device_uuid:                 [16]u8;
    driver_uuid:                 [16]u8;
    device_luid:                 [8]u8;
    device_node_mask:            u32;
    device_luid_valid:           u1;
    pci_domain:                  u32;
    pci_bus:                     u32;
    pci_device:                  u32;
    pci_function:                u32;
    buffer_exportable:           u1;
    buffer_importable:           u1;
    buffer_dedicated_only:       u1;
    semaphore_binary_exportable: u1;
    semaphore_binary_importable: u1;
    semaphore_tl_exportable:     u1;
    semaphore_tl_importable:     u1;
}
```

external memory, semaphore, and device identity state captured at open

| Field | Type | |
| :--- | :--- | :--- |
| `exportable` | `u1` | whether Config.exportable was requested at open |
| `api_version` | `u32` | physical device Vulkan API version |
| `external_memory_fd` | `u1` | VK_KHR_external_memory_fd enabled |
| `external_semaphore_fd` | `u1` | VK_KHR_external_semaphore_fd enabled |
| `external_memory_win32` | `u1` | VK_KHR_external_memory_win32 enabled |
| `external_semaphore_win32` | `u1` | VK_KHR_external_semaphore_win32 enabled |
| `external_memory_dma_buf` | `u1` | VK_EXT_external_memory_dma_buf enabled |
| `pci_bus_info` | `u1` | VK_EXT_pci_bus_info enabled |
| `queue_family_foreign` | `u1` | VK_EXT_queue_family_foreign enabled |
| `timeline_semaphore` | `u1` | Vulkan 1.2 or KHR timelineSemaphore enabled |
| `synchronization2` | `u1` | Vulkan 1.3 or KHR synchronization2 enabled |
| `device_uuid` | `[16]u8` | physical device UUID from PhysicalDeviceIDProperties |
| `driver_uuid` | `[16]u8` | driver UUID from PhysicalDeviceIDProperties |
| `device_luid` | `[8]u8` | device LUID from PhysicalDeviceIDProperties |
| `device_node_mask` | `u32` | device node mask from PhysicalDeviceIDProperties |
| `device_luid_valid` | `u1` | whether device_luid and device_node_mask are valid |
| `pci_domain` | `u32` | PCI domain from PhysicalDevicePCIBusInfoPropertiesEXT |
| `pci_bus` | `u32` | PCI bus from PhysicalDevicePCIBusInfoPropertiesEXT |
| `pci_device` | `u32` | PCI device from PhysicalDevicePCIBusInfoPropertiesEXT |
| `pci_function` | `u32` | PCI function from PhysicalDevicePCIBusInfoPropertiesEXT |
| `buffer_exportable` | `u1` | OPAQUE_FD export supported for USAGE buffers |
| `buffer_importable` | `u1` | OPAQUE_FD import supported for USAGE buffers |
| `buffer_dedicated_only` | `u1` | driver requires dedicated memory for OPAQUE_FD buffers |
| `semaphore_binary_exportable` | `u1` | OPAQUE_FD export supported for binary semaphores |
| `semaphore_binary_importable` | `u1` | OPAQUE_FD import supported for binary semaphores |
| `semaphore_tl_exportable` | `u1` | OPAQUE_FD export supported for timeline semaphores |
| `semaphore_tl_importable` | `u1` | OPAQUE_FD import supported for timeline semaphores |

### QuarantineReq

```mach
pub rec QuarantineReq {
    sem:   vk.lib.vk.Semaphore;
    value: u64;
    next:  *QuarantineReq;
}
```

per-pin timeline semaphore requirement keeping a quarantined allocation alive

| Field | Type | |
| :--- | :--- | :--- |
| `sem` | `vk.lib.vk.Semaphore` | timeline semaphore handle proving peer completion |
| `value` | `u64` | timeline counter value required before releasing this requirement |
| `next` | `*QuarantineReq` | next requirement in Allocation.qreqs |

### Allocation

```mach
pub rec Allocation {
    buffer:           vk.lib.vk.Buffer;
    block:            *Block;
    offset:           usize;
    extent:           usize;
    mapped:           ptr;
    size:             usize;
    owner:            *std.allocator.Allocator;
    dev:              *Device;
    memory:           vk.lib.vk.DeviceMemory;
    dedicated:        u1;
    exportable:       u1;
    imported:         u1;
    pins:             u32;
    write_pins:       u32;
    deferred_free:    u1;
    quarantined:      u1;
    indefinite:       u1;
    completion_sem:   vk.lib.vk.Semaphore;
    completion_value: u64;
    qreqs:            *QuarantineReq;
    qnext:            *Allocation;
    retire_gen:       u64;
}
```

one buffer bound to a region of a block or to dedicated driver memory

| Field | Type | |
| :--- | :--- | :--- |
| `buffer` | `vk.lib.vk.Buffer` | storage buffer |
| `block` | `*Block` | block holding its region, nil for dedicated allocations |
| `offset` | `usize` | first byte of the region in the block |
| `extent` | `usize` | bytes of the region |
| `mapped` | `ptr` | host mapping of the region, nil for memory only the device reaches |
| `size` | `usize` | bytes of the buffer, whole words |
| `owner` | `*std.allocator.Allocator` | allocator the record returns to, nil for a buffer the device keeps |
| `dev` | `*Device` | owning internal Vulkan device |
| `memory` | `vk.lib.vk.DeviceMemory` | dedicated driver memory when dedicated is nonzero |
| `dedicated` | `u1` | nonzero when memory is dedicated rather than sub-allocated from a block |
| `exportable` | `u1` | nonzero when created with OPAQUE_FD external memory info |
| `imported` | `u1` | nonzero when memory was imported from an external FD |
| `pins` | `u32` | active pin count preventing writes and immediate release |
| `write_pins` | `u32` | active write-pin count preventing concurrent local reads |
| `deferred_free` | `u1` | nonzero when release detached a pinned or quarantined buffer |
| `quarantined` | `u1` | nonzero when isolated on Device.quarantine after timeout |
| `indefinite` | `u1` | nonzero when quarantined without a complete timeline proof |
| `completion_sem` | `vk.lib.vk.Semaphore` | optional timeline semaphore proving peer completion, nil if unproven |
| `completion_value` | `u64` | timeline value that proves completion_sem finished |
| `qreqs` | `*QuarantineReq` | per-pin timeline semaphore requirements that must all complete |
| `qnext` | `*Allocation` | next quarantined allocation in Device.quarantine |
| `retire_gen` | `u64` | last frame generation that may still reference this retained allocation |

### FrameFault

```mach
pub tag FrameFault: u8 {
    none;
    discarded;
    submit_failed;
    wait_failed;
    reset_failed;
}
```

terminal or recoverable lifecycle fault recorded on a frame slot

| Case | Payload | |
| :--- | :--- | :--- |
| `none` |  | no fault recorded on this frame slot |
| `discarded` |  | command recording failed before submission and was discarded |
| `submit_failed` |  | submission returned an error; execution status is unproven |
| `wait_failed` |  | waiting on the submitted fence failed; execution status is unproven |
| `reset_failed` |  | fence signaled complete, but resetting the fence failed |

### SemRecord

```mach
pub rec SemRecord {
    semaphore: vk.lib.vk.Semaphore;
    deferred:  u1;
    next:      *SemRecord;
}
```

device-owned semaphore tracking record allowing zero-alloc deferred destruction

| Field | Type | |
| :--- | :--- | :--- |
| `semaphore` | `vk.lib.vk.Semaphore` | Vulkan semaphore handle owned by this record |
| `deferred` | `u1` | nonzero once linked onto Device.retained_sems |
| `next` | `*SemRecord` | next retained semaphore record in Device.retained_sems |

### PipelineRecord

```mach
pub rec PipelineRecord {
    set_layout: vk.lib.vk.DescriptorSetLayout;
    layout:     vk.lib.vk.PipelineLayout;
    pipeline:   vk.lib.vk.Pipeline;
    pool:       vk.lib.vk.DescriptorPool;
    next:       *PipelineRecord;
    retire_gen: u64;
}
```

device-owned P2P pipeline handles retained with generation-bounded retirement until safe to destroy

| Field | Type | |
| :--- | :--- | :--- |
| `set_layout` | `vk.lib.vk.DescriptorSetLayout` | descriptor set 0 layout |
| `layout` | `vk.lib.vk.PipelineLayout` | pipeline layout |
| `pipeline` | `vk.lib.vk.Pipeline` | compute pipeline handle |
| `pool` | `vk.lib.vk.DescriptorPool` | descriptor pool handle |
| `next` | `*PipelineRecord` | next retained pipeline record in Device.retained_pipelines |
| `retire_gen` | `u64` | last frame generation that may still reference this retained pipeline |

### Frame

```mach
pub rec Frame {
    pool:          vk.lib.vk.CommandPool;
    cmd:           vk.lib.vk.CommandBuffer;
    descriptors:   vk.lib.vk.DescriptorPool;
    fence:         vk.lib.vk.Fence;
    sets:          u32;
    bindings:      [SETS]Binding;
    dispatches:    u32;
    pipeline:      u32;
    bound:         vk.lib.vk.DescriptorSet;
    beside:        vk.lib.vk.DescriptorSet;
    plan:          u32;
    staged:        usize;
    work:          usize;
    hazards:       Hazards;
    recording:     u1;
    pending:       u1;
    fault:         FrameFault;
    external_wait: u1;
    handoff_sem:   vk.lib.vk.Semaphore;
    queries:       vk.lib.vk.QueryPool;
    query_pairs:   u32;
    fresh_group:   u1;
    query_slots:   [QUERY_PAIRS]QuerySlot;
    gen:           u64;
}
```

one command buffer recorded while earlier ones execute, with its own descriptors and staging range

| Field | Type | |
| :--- | :--- | :--- |
| `pool` | `vk.lib.vk.CommandPool` | command memory reset when the frame is reused |
| `cmd` | `vk.lib.vk.CommandBuffer` | primary command buffer |
| `descriptors` | `vk.lib.vk.DescriptorPool` | descriptor sets for this frame's dispatches |
| `fence` | `vk.lib.vk.Fence` | signalled when the frame's submission completes |
| `sets` | `u32` | descriptor sets allocated while recording |
| `bindings` | `[SETS]Binding` | buffers of each allocated set |
| `dispatches` | `u32` | dispatches recorded |
| `pipeline` | `u32` | pipeline bound in the command buffer, NO_PIPELINE when none |
| `bound` | `vk.lib.vk.DescriptorSet` | descriptor set of the operands bound in the command buffer, nil when none |
| `beside` | `vk.lib.vk.DescriptorSet` | descriptor set bound with it, of a plan and of scratch or a bias |
| `plan` | `u32` | offset of that plan |
| `staged` | `usize` | bytes of the frame's staging range in use |
| `work` | `usize` | estimated multiplication work recorded in the frame |
| `hazards` | `Hazards` | accesses not yet ordered by a barrier |
| `recording` | `u1` | commands are being recorded |
| `pending` | `u1` | submitted and not yet waited on |
| `fault` | `FrameFault` | fault state preventing unsafe reuse or wait retry |
| `external_wait` | `u1` | nonzero when the submission waits on an external semaphore |
| `handoff_sem` | `vk.lib.vk.Semaphore` | external semaphore referenced by this frame's handoff submission, nil if none |
| `queries` | `vk.lib.vk.QueryPool` | timestamp query pool created lazily on first profile_start |
| `query_pairs` | `u32` | query pairs recorded in query_slots |
| `fresh_group` | `u1` | whether the next timed op starts a new barrier-ordered group |
| `query_slots` | `[QUERY_PAIRS]QuerySlot` | metadata for each recorded timestamp pair |
| `gen` | `u64` | monotonic frame generation assigned when recording begins |

### Device

```mach
pub rec Device {
    allocator:            std.allocator.Allocator;
    instance:             vk.lib.vk.Instance;
    api:                  vk.lib.vk.InstanceDispatch;
    physical:             vk.lib.vk.PhysicalDevice;
    device:               vk.lib.vk.Device;
    commands:             vk.lib.vk.DeviceDispatch;
    queue:                vk.lib.vk.Queue;
    family:               u32;
    shared:               u1;
    timestamp_bits:       u32;
    vendor_id:            u32;
    device_id:            u32;
    driver_version:       u32;
    cache_uuid:           [16]u8;
    cache:                vk.lib.vk.PipelineCache;
    shader_hash:          u64;
    has_shader_hash:      u1;
    matrices:             smll_be_vk.cooperative.Offer;
    limits:               vk.lib.vk.PhysicalDeviceLimits;
    memory:               vk.lib.vk.PhysicalDeviceMemoryProperties;
    set_layout:           vk.lib.vk.DescriptorSetLayout;
    plan_layout:          vk.lib.vk.DescriptorSetLayout;
    plan_pool:            vk.lib.vk.DescriptorPool;
    plan_set:             vk.lib.vk.DescriptorSet;
    plans:                Allocation;
    stride:               usize;
    layout:               vk.lib.vk.PipelineLayout;
    modules:              [SHADERS]vk.lib.vk.ShaderModule;
    pipelines:            [PIPELINES * VARIANTS]vk.lib.vk.Pipeline;
    adam_set_layout:      vk.lib.vk.DescriptorSetLayout;
    adam_layout:          vk.lib.vk.PipelineLayout;
    adam_pipeline:        vk.lib.vk.Pipeline;
    sdpa_set_layout:      vk.lib.vk.DescriptorSetLayout;
    sdpa_layout:          vk.lib.vk.PipelineLayout;
    sdpa_modules:         [C.FORMATS]vk.lib.vk.ShaderModule;
    sdpa_verify_modules:  [C.FORMATS]vk.lib.vk.ShaderModule;
    sdpa_pipelines:       [SDPA_MODES * SDPA_PIPELINES]vk.lib.vk.Pipeline;
    sdpa_grad_set_layout: vk.lib.vk.DescriptorSetLayout;
    sdpa_grad_layout:     vk.lib.vk.PipelineLayout;
    sdpa_grad_modules:    [SDPA_MODES][C.FORMATS]vk.lib.vk.ShaderModule;
    sdpa_grad_pipelines:  [SDPA_MODES * SDPA_GRAD_PIPELINES]vk.lib.vk.Pipeline;
    frames:               [FRAMES]Frame;
    current:              u32;
    share:                u32;
    staging:              Allocation;
    scratch:              Allocation;
    capacity:             usize;
    blocks:               *Block;
    profile:              Profile;
    exportable:           u1;
    interop:              Interop;
    quarantine:           *Allocation;
    discarded:            u1;
    submit_failed:        u1;
    device_lost:          u1;
    retained:             *Allocation;
    retained_kernels:     *CustomKernel;
    retained_pipelines:   *PipelineRecord;
    retained_sems:        *SemRecord;
    rec_heap:             *std.allocator.heap.Heap;
    rec_alloc:            std.allocator.Allocator;
    gen:                  u64;
}
```

device state owned by an open Vulkan backend handle

| Field | Type | |
| :--- | :--- | :--- |
| `allocator` | `std.allocator.Allocator` | device-lifetime allocator for internal and exportable records |
| `instance` | `vk.lib.vk.Instance` | Vulkan instance handle |
| `api` | `vk.lib.vk.InstanceDispatch` | resolved instance dispatch table |
| `physical` | `vk.lib.vk.PhysicalDevice` | selected physical device handle |
| `device` | `vk.lib.vk.Device` | Vulkan logical device handle |
| `commands` | `vk.lib.vk.DeviceDispatch` | resolved device dispatch table |
| `queue` | `vk.lib.vk.Queue` | compute queue handle |
| `family` | `u32` | queue family index for compute submissions |
| `shared` | `u1` | nonzero on integrated or CPU devices sharing host memory |
| `timestamp_bits` | `u32` | valid timestamp bits on the compute queue family |
| `vendor_id` | `u32` | PCI vendor identifier |
| `device_id` | `u32` | PCI device identifier |
| `driver_version` | `u32` | driver version encoded by Vulkan |
| `cache_uuid` | `[16]u8` | pipeline cache UUID |
| `cache` | `vk.lib.vk.PipelineCache` | pipeline cache handle or nil |
| `shader_hash` | `u64` | cached FNV-1a hash of loaded SPIR-V modules |
| `has_shader_hash` | `u1` | whether shader_hash has been computed |
| `matrices` | `smll_be_vk.cooperative.Offer` | cooperative matrix and optional compute feature offer |
| `limits` | `vk.lib.vk.PhysicalDeviceLimits` | physical device limits |
| `memory` | `vk.lib.vk.PhysicalDeviceMemoryProperties` | physical device memory properties |
| `set_layout` | `vk.lib.vk.DescriptorSetLayout` | primary descriptor set layout |
| `plan_layout` | `vk.lib.vk.DescriptorSetLayout` | secondary descriptor set layout |
| `plan_pool` | `vk.lib.vk.DescriptorPool` | descriptor pool for plan_set |
| `plan_set` | `vk.lib.vk.DescriptorSet` | descriptor set for uniform plans and scratch |
| `plans` | `Allocation` | uniform plan buffer allocation |
| `stride` | `usize` | aligned stride per plan entry |
| `layout` | `vk.lib.vk.PipelineLayout` | primary pipeline layout |
| `modules` | `[SHADERS]vk.lib.vk.ShaderModule` | compiled SPIR-V shader modules |
| `pipelines` | `[PIPELINES * VARIANTS]vk.lib.vk.Pipeline` | lazily built compute pipelines |
| `adam_set_layout` | `vk.lib.vk.DescriptorSetLayout` | Adam descriptor set layout |
| `adam_layout` | `vk.lib.vk.PipelineLayout` | Adam pipeline layout |
| `adam_pipeline` | `vk.lib.vk.Pipeline` | Adam compute pipeline |
| `sdpa_set_layout` | `vk.lib.vk.DescriptorSetLayout` | forward SDPA descriptor set layout |
| `sdpa_layout` | `vk.lib.vk.PipelineLayout` | forward SDPA pipeline layout |
| `sdpa_modules` | `[C.FORMATS]vk.lib.vk.ShaderModule` | cooperative forward SDPA shader modules |
| `sdpa_verify_modules` | `[C.FORMATS]vk.lib.vk.ShaderModule` | cooperative verify SDPA shader modules |
| `sdpa_pipelines` | `[SDPA_MODES * SDPA_PIPELINES]vk.lib.vk.Pipeline` | forward SDPA compute pipelines |
| `sdpa_grad_set_layout` | `vk.lib.vk.DescriptorSetLayout` | backward SDPA descriptor set layout |
| `sdpa_grad_layout` | `vk.lib.vk.PipelineLayout` | backward SDPA pipeline layout |
| `sdpa_grad_modules` | `[SDPA_MODES][C.FORMATS]vk.lib.vk.ShaderModule` | cooperative backward SDPA shader modules |
| `sdpa_grad_pipelines` | `[SDPA_MODES * SDPA_GRAD_PIPELINES]vk.lib.vk.Pipeline` | backward SDPA compute pipelines |
| `frames` | `[FRAMES]Frame` | ring of command recording frames |
| `current` | `u32` | active frame index in frames |
| `share` | `u32` | current dispatch budget before flush |
| `staging` | `Allocation` | host-visible staging buffer allocation |
| `scratch` | `Allocation` | device-local scratch buffer allocation |
| `capacity` | `usize` | current scratch byte capacity |
| `blocks` | `*Block` | linked list of shared memory blocks |
| `profile` | `Profile` | active profiling state |
| `exportable` | `u1` | nonzero when opened with Config.exportable |
| `interop` | `Interop` | external memory, semaphore, and identity metadata |
| `quarantine` | `*Allocation` | linked list of timeout-quarantined allocations |
| `discarded` | `u1` | sticky flag set when command buffer recording was discarded |
| `submit_failed` | `u1` | sticky flag set when a queue submit failed with unproven status |
| `device_lost` | `u1` | sticky flag set when Vulkan reported ERROR_DEVICE_LOST |
| `retained` | `*Allocation` | allocations held for generation-bounded draining until their tagged generation completes or close |
| `retained_kernels` | `*CustomKernel` | custom kernels held for generation-bounded draining until their tagged generation completes or close |
| `retained_pipelines` | `*PipelineRecord` | P2P pipelines held for generation-bounded draining until their tagged generation completes or close |
| `retained_sems` | `*SemRecord` | semaphores held until unproven submissions settle or close |
| `rec_heap` | `*std.allocator.heap.Heap` | device-owned thread-safe slab heap for tracking records |
| `rec_alloc` | `std.allocator.Allocator` | allocator interface backed by rec_heap |
| `gen` | `u64` | monotonic frame generation counter incremented on each frame begin |

### Config

```mach
pub rec Config {
    loader:     vk.lib.vk.GetInstanceProcAddr;
    cache:      *u8;
    bytes:      usize;
    exportable: u1;
}
```

options for Vulkan devices opened through a driver

config and the bytes config.cache points to stay valid through open, and are
not read after it. a driver that refuses to create any pipeline cache still
opens, with a nil one. data from another device, driver, shader set, or a
damaged file is ignored without error.

| Field | Type | |
| :--- | :--- | :--- |
| `loader` | `vk.lib.vk.GetInstanceProcAddr` | platform vkGetInstanceProcAddr function value |
| `cache` | `*u8` | cached pipeline bytes from an earlier run, nil for none |
| `bytes` | `usize` | length of cache in bytes, zero for none |
| `exportable` | `u1` | nonzero to enable external memory/semaphore extensions and dedicated exportable buffers |

### Capabilities

```mach
pub rec Capabilities {
    lanes:                         u32;
    native_lanes:                  u32;
    min_subgroup:                  u32;
    max_subgroup:                  u32;
    max_workgroup_subgroups:       u32;
    subgroup_supported_stages:     u32;
    subgroup_supported_operations: u32;
    subgroup_size_control:         u1;
    compute_full_subgroups:        u1;
    shader_float16:                u1;
    shader_int8:                   u1;
    storage_buffer_8bit:           u1;
    coop_half_16x16x16:            u1;
    coop_bfloat_16x16x16:          u1;
    coop_int8_16x16x16:            u1;
}
```

enabled compute features, independent of which built-in matrix kernels can run

matrix flags describe non-saturating subgroup operations with equal input types.
they do not imply support for storing those types in buffers.

| Field | Type | |
| :--- | :--- | :--- |
| `lanes` | `u32` | preferred subgroup size, 32 on wide devices that can request it, otherwise native |
| `native_lanes` | `u32` | device subgroupSize, zero if unknown |
| `min_subgroup` | `u32` | smallest required compute subgroup size, zero without control |
| `max_subgroup` | `u32` | largest required compute subgroup size, zero without control |
| `max_workgroup_subgroups` | `u32` | most subgroups in a compute workgroup on Vulkan 1.3 or with compute subgroup control enabled, zero otherwise |
| `subgroup_supported_stages` | `u32` | shader stage bits supporting subgroup operations, zero if unavailable |
| `subgroup_supported_operations` | `u32` | subgroup operation feature bits supported by the device, zero if unavailable |
| `subgroup_size_control` | `u1` | required subgroup sizes enabled for compute |
| `compute_full_subgroups` | `u1` | computeFullSubgroups enabled, independent of subgroup_size_control |
| `shader_float16` | `u1` | shaderFloat16 arithmetic |
| `shader_int8` | `u1` | shaderInt8 arithmetic |
| `storage_buffer_8bit` | `u1` | storageBuffer8BitAccess, independent of shaderInt8 |
| `coop_half_16x16x16` | `u1` | half inputs with single accumulator and result |
| `coop_bfloat_16x16x16` | `u1` | bfloat inputs with single accumulator and result |
| `coop_int8_16x16x16` | `u1` | signed 8-bit inputs with signed 32-bit accumulator and result |

### Program

```mach
pub rec Program {
    code:                   *u8;
    bytes:                  usize;
    entry:                  *u8;
    bindings:               usize;
    param_len:              usize;
    required_subgroup_size: u32;
    require_full_subgroups: u1;
    spec_map:               *vk.lib.vk.SpecializationMapEntry;
    spec_count:             u32;
    spec_data:              ptr;
    spec_bytes:             usize;
}
```

custom compute shader and optional pipeline settings, borrowed only through compile

target Vulkan 1.1 for portability and check capabilities before using optional
features. omit all four spec fields for shader defaults. otherwise provide
unique constantIDs with nonempty byte ranges inside spec_data.

compile performs no SPIR-V reflection. the caller must match shader types and
verify subgroup_supported_stages (including VK_SHADER_STAGE_COMPUTE_BIT) and
subgroup_supported_operations before compiling SPIR-V that uses optional
subgroup operations. after specialization, with require_full_subgroups set,
the local workgroup X dimension must be a multiple of required_subgroup_size
when nonzero (VUID-VkPipelineShaderStageCreateInfo-pNext-02757), or of
native_lanes when zero (VUID-VkPipelineShaderStageCreateInfo-flags-02759).
with required_subgroup_size nonzero, the total local workgroup size
(X * Y * Z) must be \<= required_subgroup_size * max_workgroup_subgroups
(VUID-VkPipelineShaderStageCreateInfo-pNext-02756), in addition to normal
compute workgroup limits.

| Field | Type | |
| :--- | :--- | :--- |
| `code` | `*u8` | 4-byte aligned SPIR-V starting with 0x07230203, use #[align(4)] on embedded bytes |
| `bytes` | `usize` | byte length of code, non-zero multiple of 4 |
| `entry` | `*u8` | NUL-terminated compute entry point name |
| `bindings` | `usize` | number of consecutive storage buffer bindings from binding 0 in set 0 |
| `param_len` | `usize` | push-constant byte length at offset 0, multiple of 4 |
| `required_subgroup_size` | `u32` | zero for no request, otherwise a power of two in the enabled compute range |
| `require_full_subgroups` | `u1` | zero for default behavior, nonzero sets VK_PIPELINE_SHADER_STAGE_CREATE_REQUIRE_FULL_SUBGROUPS_BIT (requires compute_full_subgroups, independent of subgroup_size_control and required_subgroup_size) |
| `spec_map` | `*vk.lib.vk.SpecializationMapEntry` | array of Vulkan specialization map entries |
| `spec_count` | `u32` | number of entries in spec_map |
| `spec_data` | `ptr` | bytes addressed by the map entries |
| `spec_bytes` | `usize` | byte length of spec_data |

## Functions

### has_fault

```mach
pub fun has_fault(d: *Device) u1
```

whether the device has recorded a sticky or frame lifecycle fault

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan device, or nil |
| **returns** | one when any sticky, wait, or reset fault is active on d |

### has_queued_or_fault

```mach
pub fun has_queued_or_fault(d: *Device) u1
```

whether the device has any active fault, recording frame, or unproven submission

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan device, or nil |
| **returns** | one when callers must still synchronize before treating work as complete |

### mark_device_lost

```mach
pub fun mark_device_lost(d: *Device)
```

record sticky device loss after Vulkan returns ERROR_DEVICE_LOST

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan device, or nil |

### record_allocator

```mach
pub fun record_allocator(d: *Device) *std.allocator.Allocator
```

return the device-owned thread-safe allocator used for tracking records

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan device |
| **returns** | pointer to Device.rec_alloc when initialized, or Device.allocator as fallback |

### alloc_quarantine_req

```mach
pub fun alloc_quarantine_req(d: *Device) *QuarantineReq
```

allocate a zero-initialized QuarantineReq from the device record heap

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan device |
| **returns** | new QuarantineReq pointer, or nil on error |

### free_quarantine_req

```mach
pub fun free_quarantine_req(d: *Device, req: *QuarantineReq)
```

release a QuarantineReq back to the device record heap

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan device |
| `req` | requirement node to free, ignored when nil |

### alloc_sem_record

```mach
pub fun alloc_sem_record(d: *Device) *SemRecord
```

allocate a zero-initialized SemRecord from the device record heap

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan device |
| **returns** | new SemRecord pointer, or nil on error |

### free_sem_record

```mach
pub fun free_sem_record(d: *Device, r: *SemRecord)
```

release a SemRecord back to the device record heap

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan device |
| `r` | semaphore record to free, ignored when nil |

### defer_sem_record

```mach
pub fun defer_sem_record(d: *Device, r: *SemRecord)
```

link a SemRecord onto Device.retained_sems without allocating

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan device |
| `r` | semaphore record to defer until unproven references clear |

### alloc_pipeline_record

```mach
pub fun alloc_pipeline_record(d: *Device) *PipelineRecord
```

allocate a zero-initialized PipelineRecord from the device record heap

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan device |
| **returns** | new PipelineRecord pointer, or nil on error |

### free_pipeline_record

```mach
pub fun free_pipeline_record(d: *Device, r: *PipelineRecord)
```

destroy all Vulkan handles in r and release it back to the device record heap

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan device |
| `r` | pipeline record to destroy and free, ignored when nil |

### release_pipeline_record

```mach
pub fun release_pipeline_record(d: *Device, r: *PipelineRecord)
```

poll completed frames and destroy a P2P pipeline record immediately, or retain it tagged with the current frame generation

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan device |
| `r` | initialized pipeline record to release |

### has_frame_sem

```mach
pub fun has_frame_sem(d: *Device, sem: vk.lib.vk.Semaphore) u1
```

whether any unproven frame submission still references sem

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan device |
| `sem` | semaphore handle to test |
| **returns** | one when sem must remain alive for frame tracking |

### end_frame

```mach
pub fun end_frame(d: *Device, f: *Frame) u1
```

end recording on f, marking the device and frame discarded on failure or prior device loss

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan device |
| `f` | recording frame to end |
| **returns** | one when vkEndCommandBuffer succeeded, zero otherwise |

### finish_submit

```mach
pub fun finish_submit(d: *Device, f: *Frame, result: i32, external_wait: u1, handoff_sem: vk.lib.vk.Semaphore) u1
```

finalize a frame after queue submission without retrying or advancing on error

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan device |
| `f` | submitted frame slot |
| `result` | Vulkan result returned by vkQueueSubmit or vkQueueSubmit2 |
| `external_wait` | nonzero when the submission waits on an external semaphore |
| `handoff_sem` | external semaphore referenced by the submission, or nil |
| **returns** | one when submission succeeded, zero otherwise |

### has_quarantined_sem

```mach
pub fun has_quarantined_sem(d: *Device, sem: vk.lib.vk.Semaphore) u1
```

whether any unproven quarantined allocation still references sem

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan device |
| `sem` | semaphore handle to test |
| **returns** | one when sem must remain alive for quarantine tracking |

### quarantine_alloc_req

```mach
pub fun quarantine_alloc_req(d: *Device, w: *Allocation, req: *QuarantineReq, sem: vk.lib.vk.Semaphore, value: u64)
```

attach a preallocated per-pin timeline requirement and quarantine an allocation

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan device |
| `w` | allocation to quarantine |
| `req` | preallocated QuarantineReq node from alloc_quarantine_req, or nil |
| `sem` | timeline semaphore proving completion, or nil for indefinite quarantine |
| `value` | timeline counter value proving completion |

### quarantine_alloc

```mach
pub fun quarantine_alloc(d: *Device, w: *Allocation, sem: vk.lib.vk.Semaphore, value: u64)
```

move an allocation onto the device quarantine list

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan device |
| `w` | allocation to quarantine |
| `sem` | optional timeline semaphore proving completion, nil if unproven forever |
| `value` | timeline counter value proving completion |

### reclaim_quarantine_dev

```mach
pub fun reclaim_quarantine_dev(d: *Device) usize
```

non-blocking poll of quarantined allocations, freeing only those proven complete by timeline counters

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan device |
| **returns** | number of allocations reclaimed |

### resolve_device

```mach
pub fun resolve_device(d: *smll.backend.Device) *Device
```

validate that d is an open Vulkan backend device and return its state

| Parameter | |
| :--- | :--- |
| `d` | backend device handle |
| **returns** | internal Device pointer, or nil for nil, closed, or foreign devices |

### driver

```mach
pub fun driver(loader: *vk.lib.vk.GetInstanceProcAddr) smll.backend.Driver
```

expose the Vulkan adapters accessible through the supplied loader

| Parameter | |
| :--- | :--- |
| `loader` | pointer to the platform vkGetInstanceProcAddr function value, valid through open |
| **returns** | driver producing independently owned compute devices storing binary32, binary16, bfloat16, int32 and optionally int8 and uint8 |

### configured

```mach
pub fun configured(config: *Config) smll.backend.Driver
```

expose the Vulkan adapters accessible through the supplied options

config and the bytes config.cache points to stay valid through open, and are
not read after it. a driver that refuses to create any pipeline cache still
opens, with a nil one. data from another device, driver, shader set, or a
damaged file is ignored without error.

| Parameter | |
| :--- | :--- |
| `config` | loader and optional pipeline cache bytes from an earlier run |
| **returns** | driver producing independently owned compute devices storing binary32, binary16, bfloat16, int32 and optionally int8 and uint8 |

### cache

```mach
pub fun cache(d: *smll.backend.Device, out: *Vector[u8]) u1
```

serialize the device's Vulkan pipeline cache into out

appends to out, as encode does, and leaves out unchanged on failure. it has
to be called before the device is closed. returns zero for a device of
another backend, or one whose driver refused to create a pipeline cache.

| Parameter | |
| :--- | :--- |
| `d` | Vulkan device opened through driver or configured |
| `out` | byte vector receiving the cache envelope and payload |
| **returns** | one when the serialized cache was appended, zero otherwise |

### capabilities

```mach
pub fun capabilities(d: *smll.backend.Device) Capabilities
```

read the features enabled at open without querying the driver or borrowing device state

| Parameter | |
| :--- | :--- |
| `d` | Vulkan device opened through driver or configured |
| **returns** | snapshot by value, all zero for nil, closed or foreign devices |

### compile

```mach
pub fun compile(d: *smll.backend.Device, program: *Program, out: *smll.backend.Kernel) u1
```

compile a custom SPIR-V compute pipeline on d, reusing its pipeline cache

attaches to d via B.attach so B.close stays blocked until B.release_kernel
releases the returned kernel. leaves @out untouched on error.

| Parameter | |
| :--- | :--- |
| `d` | Vulkan device opened through driver or configured |
| `program` | shader, layout and optional subgroup size, full subgroups and specialization constants |
| `out` | receives the compiled kernel on success |
| **returns** | one on success, zero otherwise |

### kind

```mach
pub fun kind(d: *Device, bits: u32, want: u32) u32
```

first memory type allowed by bits that has every wanted property

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan device |
| `bits` | memoryTypeBits bitmask from memory requirements |
| `want` | required VkMemoryPropertyFlags |
| **returns** | matching memory type index or INVALID |

### words

```mach
pub fun words(bytes: usize) usize
```

shader words covering a byte count, at least one so every buffer can be bound

| Parameter | |
| :--- | :--- |
| `bytes` | logical byte count |
| **returns** | number of 4-byte words required |

### create_dedicated

```mach
pub fun create_dedicated(d: *Device, w: *Allocation, bytes: usize, usage: u32, host: u1, exportable: u1) u1
```

allocate a dedicated buffer and VkDeviceMemory, bypassing the shared 64 MiB block pool

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan device |
| `w` | allocation record to populate |
| `bytes` | logical byte length |
| `usage` | VkBufferUsageFlags |
| `host` | nonzero to prefer host-visible coherent cached memory |
| `exportable` | nonzero to chain OPAQUE_FD external memory create and export infos |
| **returns** | one on success, zero otherwise (leaving w for free_allocation to clean up) |

### free_allocation

```mach
pub fun free_allocation(d: *Device, w: *Allocation)
```

destroy a buffer and its backing memory without touching any block pool if dedicated

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan device |
| `w` | allocation record to release and clear |

### release_alloc

```mach
pub fun release_alloc(d: *Device, w: *Allocation)
```

poll completed frames and release an unpinned, unquarantined allocation back to its owner,
or retain it without blocking tagged with the current frame generation

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan device |
| `w` | allocation record to free and deallocate |

### order_frame

```mach
pub fun order_frame(d: *Device, f: *Frame, a: vk.lib.vk.Buffer, b: vk.lib.vk.Buffer, w: vk.lib.vk.Buffer, y: vk.lib.vk.Buffer)
```

order the next command of a frame, reading a, b and w and writing y, after every earlier access it conflicts with.
a barrier precedes it when it reads or writes a buffer an unordered command wrote, or writes one it read

| Parameter | |
| :--- | :--- |
| `d` | device owning the frame |
| `f` | recording frame |
| `a` | first read buffer or nil |
| `b` | second read buffer or nil |
| `w` | third read buffer or nil |
| `y` | written buffer or nil |

### invalidate_bindings

```mach
pub fun invalidate_bindings(f: *Frame)
```

clear cached pipeline and descriptor bindings so the next backend dispatch rebinds cleanly

| Parameter | |
| :--- | :--- |
| `f` | recording frame whose cached bindings are invalidated |

### begin_frame

```mach
pub fun begin_frame(d: *Device) u1
```

start recording into the current frame, first waiting for its previous submission

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan device |
| **returns** | one on success, zero otherwise |

### flush_frames

```mach
pub fun flush_frames(d: *Device) u1
```

submit the current frame, if any commands were recorded, and move to the next

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan device |
| **returns** | one on success, zero otherwise |

### settle_frames

```mach
pub fun settle_frames(d: *Device) u1
```

submit recorded work and wait until the queue has finished all of it

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan device |
| **returns** | one on success, zero otherwise |

