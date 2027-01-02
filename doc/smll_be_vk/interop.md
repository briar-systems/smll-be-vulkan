[smll_be_vk](README.md) / **interop**

# smll_be_vk.interop

opt-in external memory and semaphore interop, pinning, and timeout quarantine

opaque FD memory and semaphore handoff requires the same physical device
and driver. compare device_uuid and driver_uuid from info before import. POSIX
opaque-FD ownership follows Vulkan rules: export_*_fd returns a fresh
caller-owned FD (or leaves out_fd at -1 on failure). import_*_fd takes fd by
pointer and sets @fd to -1 the moment the driver accepts ownership, even if a
subsequent step fails. callers simply check if (fd >= 0) before calling
std.system.os.close so double-closing is structurally impossible.

Source: [`src/interop.mach`](../../src/interop.mach)

Uses types from [`smll_be_vk.device`](device.md).

| Type | | |
| :--- | :--- | :--- |
| [`Info`](#info) | `rec` | read-only snapshot of external memory, semaphore, and identity metadata enabled at open |
| [`Access`](#access) | `tag` | access mode granted by a buffer pin during external handoff |
| [`ExternalBuffer`](#externalbuffer) | `rec` | standalone dedicated buffer for external memory export or import |
| [`ExternalSemaphore`](#externalsemaphore) | `rec` | exportable or imported binary or timeline semaphore handle |
| [`Pin`](#pin) | `rec` | active pin holding a backend buffer allocation alive across external handoff |

| Functions | |
| :--- | :--- |
| [`info`](#info-1) | return a read-only snapshot of external interop metadata captured at device open |
| [`alloc_exportable`](#alloc_exportable) | allocate a standalone dedicated exportable buffer backed by OPAQUE_FD memory |
| [`export_memory_fd`](#export_memory_fd) | export a fresh POSIX opaque FD referencing buf's dedicated memory |
| [`import_memory_fd`](#import_memory_fd) | import a dedicated buffer backed by a POSIX opaque FD |
| [`free_external_buffer`](#free_external_buffer) | release an ExternalBuffer unless quarantined or still pinned |
| [`copy_to_external`](#copy_to_external) | record a GPU copy from a backend buffer into an ExternalBuffer |
| [`copy_from_external`](#copy_from_external) | record a GPU copy from an ExternalBuffer into a backend buffer |
| [`copy_external_to_external`](#copy_external_to_external) | record a GPU copy from an ExternalBuffer into another ExternalBuffer |
| [`create_exportable_semaphore`](#create_exportable_semaphore) | create an exportable binary or timeline semaphore backed by OPAQUE_FD |
| [`export_semaphore_fd`](#export_semaphore_fd) | export a fresh POSIX opaque FD referencing sem |
| [`import_semaphore_fd`](#import_semaphore_fd) | import a binary or timeline semaphore permanently from a POSIX opaque FD |
| [`query_semaphore`](#query_semaphore) | read the current counter value of a timeline semaphore without blocking |
| [`wait_semaphore`](#wait_semaphore) | wait for a timeline semaphore to reach at least value |
| [`destroy_semaphore`](#destroy_semaphore) | destroy an ExternalSemaphore unless still referenced by an unproven quarantine entry or frame submission |
| [`release_to_external`](#release_to_external) | flush pending work and release buffer ownership to VK_QUEUE_FAMILY_EXTERNAL, signaling signal_sem |
| [`acquire_from_external`](#acquire_from_external) | wait on wait_sem and acquire buffer ownership from VK_QUEUE_FAMILY_EXTERNAL |
| [`release_external_buffer`](#release_external_buffer) | flush pending work and release an ExternalBuffer range to VK_QUEUE_FAMILY_EXTERNAL, signaling signal_sem |
| [`acquire_external_buffer`](#acquire_external_buffer) | wait on wait_sem and acquire an ExternalBuffer range from VK_QUEUE_FAMILY_EXTERNAL |
| [`pin_buffer`](#pin_buffer) | pin a backend buffer allocation so release defers freeing and incompatible local ops are rejected |
| [`unpin_buffer`](#unpin_buffer) | release a Pin and free the underlying allocation if release was deferred while pinned |
| [`export_pinned_fd`](#export_pinned_fd) | export a fresh POSIX opaque FD referencing a pinned exportable buffer's dedicated memory |
| [`quarantine_pin`](#quarantine_pin) | quarantine a pinned buffer after timeout and detach it from its B.Buffer handle |
| [`quarantine_external`](#quarantine_external) | quarantine a standalone ExternalBuffer after timeout and detach the caller handle |
| [`reclaim_quarantine`](#reclaim_quarantine) | non-blocking poll of quarantined allocations, freeing only those proven complete |

---

## Types

### Info

```mach
pub rec Info {
    exportable:                    u1;
    api_version:                   u32;
    external_memory_fd:            u1;
    external_semaphore_fd:         u1;
    external_memory_win32:         u1;
    external_semaphore_win32:      u1;
    external_memory_dma_buf:       u1;
    pci_bus_info:                  u1;
    queue_family_foreign:          u1;
    timeline_semaphore:            u1;
    synchronization2:              u1;
    device_uuid:                   [16]u8;
    driver_uuid:                   [16]u8;
    device_luid:                   [8]u8;
    device_node_mask:              u32;
    device_luid_valid:             u1;
    pci_domain:                    u32;
    pci_bus:                       u32;
    pci_device:                    u32;
    pci_function:                  u32;
    buffer_exportable:             u1;
    buffer_importable:             u1;
    buffer_dedicated_only:         u1;
    semaphore_binary_exportable:   u1;
    semaphore_binary_importable:   u1;
    semaphore_timeline_exportable: u1;
    semaphore_timeline_importable: u1;
}
```

read-only snapshot of external memory, semaphore, and identity metadata enabled at open

| Field | Type | |
| :--- | :--- | :--- |
| `exportable` | `u1` | nonzero when the device was opened with Config.exportable |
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
| `semaphore_timeline_exportable` | `u1` | OPAQUE_FD export supported for timeline semaphores |
| `semaphore_timeline_importable` | `u1` | OPAQUE_FD import supported for timeline semaphores |

### Access

```mach
pub tag Access: u8 {
    read;
    write;
}
```

access mode granted by a buffer pin during external handoff

| Case | Payload | |
| :--- | :--- | :--- |
| `read` |  | allows concurrent local reads while blocking writes and immediate frees |
| `write` |  | blocks concurrent local reads, writes, and immediate frees |

### ExternalBuffer

```mach
pub rec ExternalBuffer {
    buffer:      vk.lib.vk.Buffer;
    memory:      vk.lib.vk.DeviceMemory;
    size:        usize;
    mapped:      ptr;
    dedicated:   u1;
    exportable:  u1;
    imported:    u1;
    quarantined: u1;
    alloc:       *smll_be_vk.device.Allocation;
}
```

standalone dedicated buffer for external memory export or import

| Field | Type | |
| :--- | :--- | :--- |
| `buffer` | `vk.lib.vk.Buffer` | Vulkan buffer handle bound to dedicated memory |
| `memory` | `vk.lib.vk.DeviceMemory` | dedicated Vulkan device memory handle |
| `size` | `usize` | allocated byte size, rounded up to whole shader words |
| `mapped` | `ptr` | host mapping when backed by coherent host-visible memory, else nil |
| `dedicated` | `u1` | always nonzero for external buffers |
| `exportable` | `u1` | nonzero when created with OPAQUE_FD export info |
| `imported` | `u1` | nonzero when imported from an external opaque FD |
| `quarantined` | `u1` | nonzero after timeout quarantine detached ownership |
| `alloc` | `*smll_be_vk.device.Allocation` | device-owned allocation record participating in quarantine tracking |

### ExternalSemaphore

```mach
pub rec ExternalSemaphore {
    semaphore:  vk.lib.vk.Semaphore;
    timeline:   u1;
    exportable: u1;
    imported:   u1;
    record:     *smll_be_vk.device.SemRecord;
}
```

exportable or imported binary or timeline semaphore handle

single-owner and move-only: pass a live handle only to the device that created
or imported it, and transfer ownership cleanly rather than aliasing copies.

| Field | Type | |
| :--- | :--- | :--- |
| `semaphore` | `vk.lib.vk.Semaphore` | Vulkan semaphore handle |
| `timeline` | `u1` | nonzero for timeline semaphores, zero for binary semaphores |
| `exportable` | `u1` | nonzero when created with OPAQUE_FD export info |
| `imported` | `u1` | nonzero when imported from an external opaque FD |
| `record` | `*smll_be_vk.device.SemRecord` | device-owned tracking record enabling zero-alloc deferred destruction |

### Pin

```mach
pub rec Pin {
    device: *smll.backend.Device;
    dev:    *smll_be_vk.device.Device;
    buffer: *smll.backend.Buffer;
    alloc:  *smll_be_vk.device.Allocation;
    access: Access;
    req:    *smll_be_vk.device.QuarantineReq;
    active: u1;
}
```

active pin holding a backend buffer allocation alive across external handoff

single-owner and move-only: keep exactly one copy alive, pass it only to the
device that acquired it, and end its lifetime once via unpin_buffer or quarantine_pin.

| Field | Type | |
| :--- | :--- | :--- |
| `device` | `*smll.backend.Device` | backend device handle that acquired and retains this pin |
| `dev` | `*smll_be_vk.device.Device` | internal Vulkan device matching device |
| `buffer` | `*smll.backend.Buffer` | backend buffer handle observed when the pin was acquired |
| `alloc` | `*smll_be_vk.device.Allocation` | device-owned allocation kept alive until unpinned or reclaimed |
| `access` | `Access` | read or write access mode enforced by the pin |
| `req` | `*smll_be_vk.device.QuarantineReq` | preallocated per-pin timeline quarantine requirement node |
| `active` | `u1` | nonzero while this pin has not been unpinned or quarantined |

## Functions

### info

```mach
pub fun info(d: *smll.backend.Device) Info
```

return a read-only snapshot of external interop metadata captured at device open

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan backend device |
| **returns** | metadata snapshot by value, all zero for nil, closed, foreign, or non-exportable devices |

### alloc_exportable

```mach
pub fun alloc_exportable(d: *smll.backend.Device, bytes: usize, usage: u32, host_visible: u1, out: *ExternalBuffer) u1
```

allocate a standalone dedicated exportable buffer backed by OPAQUE_FD memory

never sub-allocates from a shared 64 MiB block pool, so neighboring slices
cannot be exposed or prematurely recycled. the backing allocation record is
owned by dev.allocator so it survives tensor tape teardown when quarantined.

| Parameter | |
| :--- | :--- |
| `d` | open exportable Vulkan backend device |
| `bytes` | logical byte length to allocate |
| `usage` | VkBufferUsageFlags, or zero for the default backend USAGE mask |
| `host_visible` | nonzero to prefer host-visible coherent cached memory |
| `out` | receives the created ExternalBuffer on success, cleared on failure |
| **returns** | one on success, zero otherwise |

### export_memory_fd

```mach
pub fun export_memory_fd(d: *smll.backend.Device, buf: *ExternalBuffer, out_fd: *i32) u1
```

export a fresh POSIX opaque FD referencing buf's dedicated memory

on success, out_fd receives a caller-owned FD. on failure, out_fd is set to
-1 and no valid FD exists.

| Parameter | |
| :--- | :--- |
| `d` | open exportable Vulkan backend device |
| `buf` | exportable buffer created on d |
| `out_fd` | receives the exported FD on success, or -1 on failure |
| **returns** | one on success, zero otherwise |

### import_memory_fd

```mach
pub fun import_memory_fd(d: *smll.backend.Device, fd: *i32, bytes: usize, usage: u32, out: *ExternalBuffer) u1
```

import a dedicated buffer backed by a POSIX opaque FD

the caller must verify that device_uuid and driver_uuid match the exporter.
sets @fd to -1 as soon as vkAllocateMemory succeeds and takes ownership of the
descriptor, even if vkBindBufferMemory subsequently fails. when @fd remains
non-negative on failure or abandonment, the caller still owns it and closes it
with std.system.os.close.

| Parameter | |
| :--- | :--- |
| `d` | open exportable Vulkan backend device |
| `fd` | pointer to a non-negative POSIX opaque FD produced by export_memory_fd or export_pinned_fd, cleared to -1 once consumed |
| `bytes` | logical byte length matching the exported buffer |
| `usage` | VkBufferUsageFlags, or zero for the default backend USAGE mask |
| `out` | receives the imported ExternalBuffer on success, cleared on failure |
| **returns** | one on success, zero otherwise |

### free_external_buffer

```mach
pub fun free_external_buffer(d: *smll.backend.Device, buf: *ExternalBuffer)
```

release an ExternalBuffer unless quarantined or still pinned

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan backend device owning buf |
| `buf` | external buffer handle to release and clear |

### copy_to_external

```mach
pub fun copy_to_external(d: *smll.backend.Device, dst: *ExternalBuffer, dst_offset: usize, src: *smll.backend.Buffer, src_offset: usize, size: usize) u1
```

record a GPU copy from a backend buffer into an ExternalBuffer

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan backend device |
| `dst` | destination external buffer on d |
| `dst_offset` | byte offset into dst |
| `src` | source backend buffer on d |
| `src_offset` | byte offset into src |
| `size` | number of bytes to copy |
| **returns** | one on success, zero otherwise |

### copy_from_external

```mach
pub fun copy_from_external(d: *smll.backend.Device, src: *ExternalBuffer, src_offset: usize, dst: *smll.backend.Buffer, dst_offset: usize, size: usize) u1
```

record a GPU copy from an ExternalBuffer into a backend buffer

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan backend device |
| `src` | source external buffer on d |
| `src_offset` | byte offset into src |
| `dst` | destination backend buffer on d |
| `dst_offset` | byte offset into dst |
| `size` | number of bytes to copy |
| **returns** | one on success, zero otherwise |

### copy_external_to_external

```mach
pub fun copy_external_to_external(d: *smll.backend.Device, dst: *ExternalBuffer, dst_offset: usize, src: *ExternalBuffer, src_offset: usize, size: usize) u1
```

record a GPU copy from an ExternalBuffer into another ExternalBuffer

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan backend device |
| `dst` | destination external buffer on d |
| `dst_offset` | byte offset into dst |
| `src` | source external buffer on d |
| `src_offset` | byte offset into src |
| `size` | number of bytes to copy |
| **returns** | one on success, zero otherwise |

### create_exportable_semaphore

```mach
pub fun create_exportable_semaphore(d: *smll.backend.Device, timeline: u1, initial_value: u64, out: *ExternalSemaphore) u1
```

create an exportable binary or timeline semaphore backed by OPAQUE_FD

| Parameter | |
| :--- | :--- |
| `d` | open exportable Vulkan backend device |
| `timeline` | nonzero for a timeline semaphore, zero for a binary semaphore |
| `initial_value` | initial counter value for timeline semaphores, ignored for binary |
| `out` | receives the created ExternalSemaphore on success, cleared on failure |
| **returns** | one on success, zero otherwise |

### export_semaphore_fd

```mach
pub fun export_semaphore_fd(d: *smll.backend.Device, sem: *ExternalSemaphore, out_fd: *i32) u1
```

export a fresh POSIX opaque FD referencing sem

on success, out_fd receives a caller-owned FD. on failure, out_fd is set to
-1 and no valid FD exists.

| Parameter | |
| :--- | :--- |
| `d` | open exportable Vulkan backend device |
| `sem` | exportable semaphore created on d |
| `out_fd` | receives the exported FD on success, or -1 on failure |
| **returns** | one on success, zero otherwise |

### import_semaphore_fd

```mach
pub fun import_semaphore_fd(d: *smll.backend.Device, fd: *i32, timeline: u1, out: *ExternalSemaphore) u1
```

import a binary or timeline semaphore permanently from a POSIX opaque FD

the caller must verify that device_uuid and driver_uuid match the exporter.
sets @fd to -1 as soon as vkImportSemaphoreFdKHR succeeds and transfers
ownership to the importing Vulkan driver. when @fd remains non-negative on
failure or abandonment, the caller still owns it and closes it with
std.system.os.close.

| Parameter | |
| :--- | :--- |
| `d` | open exportable Vulkan backend device |
| `fd` | pointer to a non-negative POSIX opaque FD produced by export_semaphore_fd, cleared to -1 once consumed |
| `timeline` | nonzero for a timeline semaphore, zero for a binary semaphore |
| `out` | receives the imported ExternalSemaphore on success, cleared on failure |
| **returns** | one on success, zero otherwise |

### query_semaphore

```mach
pub fun query_semaphore(d: *smll.backend.Device, sem: *ExternalSemaphore, out_value: *u64) u1
```

read the current counter value of a timeline semaphore without blocking

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan backend device |
| `sem` | timeline semaphore handle |
| `out_value` | receives the counter value on success |
| **returns** | one on success, zero otherwise |

### wait_semaphore

```mach
pub fun wait_semaphore(d: *smll.backend.Device, sem: *ExternalSemaphore, value: u64, timeout_ns: u64) u1
```

wait for a timeline semaphore to reach at least value

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan backend device |
| `sem` | timeline semaphore handle |
| `value` | target timeline counter value |
| `timeout_ns` | wait timeout in nanoseconds |
| **returns** | one when reached before timeout, zero on timeout or error |

### destroy_semaphore

```mach
pub fun destroy_semaphore(d: *smll.backend.Device, sem: *ExternalSemaphore)
```

destroy an ExternalSemaphore unless still referenced by an unproven quarantine entry or frame submission

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan backend device owning sem |
| `sem` | semaphore handle to destroy and clear |

### release_to_external

```mach
pub fun release_to_external(
    d: *smll.backend.Device,
    buffer: *smll.backend.Buffer,
    offset: usize,
    size: usize,
    signal_sem: *ExternalSemaphore,
    signal_value: u64,
    timeline: u1) u1
```

flush pending work and release buffer ownership to VK_QUEUE_FAMILY_EXTERNAL, signaling signal_sem

uses vkQueueSubmit2 and BufferMemoryBarrier2 when synchronization2 is enabled,
falling back to vkCmdPipelineBarrier and vkQueueSubmit on Vulkan 1.1/1.2.

| Parameter | |
| :--- | :--- |
| `d` | open exportable Vulkan backend device |
| `buffer` | backend buffer to release (may be pinned, must not be detached or quarantined) |
| `offset` | byte offset of the released range |
| `size` | byte length of the released range, or zero with offset zero for the whole buffer |
| `signal_sem` | exported binary or timeline semaphore to signal |
| `signal_value` | signal counter value when timeline is nonzero |
| `timeline` | nonzero for timeline semaphore signaling, zero for binary |
| **returns** | one on success, zero otherwise |

### acquire_from_external

```mach
pub fun acquire_from_external(
    d: *smll.backend.Device,
    buffer: *smll.backend.Buffer,
    offset: usize,
    size: usize,
    wait_sem: *ExternalSemaphore,
    wait_value: u64,
    timeline: u1) u1
```

wait on wait_sem and acquire buffer ownership from VK_QUEUE_FAMILY_EXTERNAL

uses vkQueueSubmit2 and BufferMemoryBarrier2 when synchronization2 is enabled,
falling back to vkCmdPipelineBarrier and vkQueueSubmit on Vulkan 1.1/1.2.

| Parameter | |
| :--- | :--- |
| `d` | open exportable Vulkan backend device |
| `buffer` | backend buffer to acquire (may be pinned, must not be detached or quarantined) |
| `offset` | byte offset of the acquired range |
| `size` | byte length of the acquired range, or zero with offset zero for the whole buffer |
| `wait_sem` | imported binary or timeline semaphore to wait on |
| `wait_value` | wait counter value when timeline is nonzero |
| `timeline` | nonzero for timeline semaphore waiting, zero for binary |
| **returns** | one on success, zero otherwise |

### release_external_buffer

```mach
pub fun release_external_buffer(
    d: *smll.backend.Device,
    buf: *ExternalBuffer,
    offset: usize,
    size: usize,
    signal_sem: *ExternalSemaphore,
    signal_value: u64,
    timeline: u1) u1
```

flush pending work and release an ExternalBuffer range to VK_QUEUE_FAMILY_EXTERNAL, signaling signal_sem

uses vkQueueSubmit2 and BufferMemoryBarrier2 when synchronization2 is enabled,
falling back to vkCmdPipelineBarrier and vkQueueSubmit on Vulkan 1.1/1.2.

| Parameter | |
| :--- | :--- |
| `d` | open exportable Vulkan backend device |
| `buf` | external buffer to release (must not be quarantined) |
| `offset` | byte offset of the released range |
| `size` | byte length of the released range, or zero with offset zero for the whole buffer |
| `signal_sem` | exported binary or timeline semaphore to signal |
| `signal_value` | signal counter value when timeline is nonzero |
| `timeline` | nonzero for timeline semaphore signaling, zero for binary |
| **returns** | one on success, zero otherwise |

### acquire_external_buffer

```mach
pub fun acquire_external_buffer(
    d: *smll.backend.Device,
    buf: *ExternalBuffer,
    offset: usize,
    size: usize,
    wait_sem: *ExternalSemaphore,
    wait_value: u64,
    timeline: u1) u1
```

wait on wait_sem and acquire an ExternalBuffer range from VK_QUEUE_FAMILY_EXTERNAL

uses vkQueueSubmit2 and BufferMemoryBarrier2 when synchronization2 is enabled,
falling back to vkCmdPipelineBarrier and vkQueueSubmit on Vulkan 1.1/1.2.

| Parameter | |
| :--- | :--- |
| `d` | open exportable Vulkan backend device |
| `buf` | external buffer to acquire (must not be quarantined) |
| `offset` | byte offset of the acquired range |
| `size` | byte length of the acquired range, or zero with offset zero for the whole buffer |
| `wait_sem` | imported binary or timeline semaphore to wait on |
| `wait_value` | wait counter value when timeline is nonzero |
| `timeline` | nonzero for timeline semaphore waiting, zero for binary |
| **returns** | one on success, zero otherwise |

### pin_buffer

```mach
pub fun pin_buffer(d: *smll.backend.Device, buffer: *smll.backend.Buffer, access: Access, out_pin: *Pin) u1
```

pin a backend buffer allocation so release defers freeing and incompatible local ops are rejected

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan backend device |
| `buffer` | live, unquarantined backend buffer to pin |
| `access` | read (blocks writes/free) or write (blocks reads/writes/free) |
| `out_pin` | receives the active Pin on success, cleared on failure |
| **returns** | one on success, zero otherwise |

### unpin_buffer

```mach
pub fun unpin_buffer(d: *smll.backend.Device, pin: *Pin)
```

release a Pin and free the underlying allocation if release was deferred while pinned

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan backend device |
| `pin` | active pin to release, safe to call on inactive or nil pins |

### export_pinned_fd

```mach
pub fun export_pinned_fd(d: *smll.backend.Device, pin: *Pin, out_fd: *i32) u1
```

export a fresh POSIX opaque FD referencing a pinned exportable buffer's dedicated memory

on success, out_fd receives a caller-owned FD. on failure, out_fd is set to
-1 and no valid FD exists.

| Parameter | |
| :--- | :--- |
| `d` | open exportable Vulkan backend device |
| `pin` | active pin holding an exportable buffer |
| `out_fd` | receives the exported FD on success, or -1 on failure |
| **returns** | one on success, zero otherwise |

### quarantine_pin

```mach
pub fun quarantine_pin(d: *smll.backend.Device, pin: *Pin, completion_sem: *ExternalSemaphore, completion_value: u64)
```

quarantine a pinned buffer after timeout and detach it from its B.Buffer handle

neither the original tensor, any alias sharing the B.Buffer, tensor tape
reset recycling, drop, nor dnit can ever read, write, clear, or free the
quarantined allocation. pass nil for completion_sem to hold it indefinitely.

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan backend device |
| `pin` | active pin whose allocation timed out |
| `completion_sem` | optional timeline semaphore proving completion, or nil |
| `completion_value` | counter value required before reclamation |

### quarantine_external

```mach
pub fun quarantine_external(d: *smll.backend.Device, buf: *ExternalBuffer, completion_sem: *ExternalSemaphore, completion_value: u64)
```

quarantine a standalone ExternalBuffer after timeout and detach the caller handle

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan backend device |
| `buf` | external buffer whose handoff timed out |
| `completion_sem` | optional timeline semaphore proving completion, or nil |
| `completion_value` | counter value required before reclamation |

### reclaim_quarantine

```mach
pub fun reclaim_quarantine(d: *smll.backend.Device) usize
```

non-blocking poll of quarantined allocations, freeing only those proven complete

| Parameter | |
| :--- | :--- |
| `d` | open Vulkan backend device |
| **returns** | number of quarantined allocations reclaimed |

