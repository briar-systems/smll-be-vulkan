[smll_be_vk](README.md) / **device**

# smll_be_vk.device

independent Vulkan compute devices. serialize calls to each device and keep its loader alive

Source: [`src/device.mach`](../../src/device.mach)

| Type | | |
| :--- | :--- | :--- |
| [`Config`](#config) | `rec` | options for Vulkan devices opened through a driver |

| Functions | |
| :--- | :--- |
| [`driver`](#driver) | expose the Vulkan adapters accessible through the supplied loader |
| [`configured`](#configured) | expose the Vulkan adapters accessible through the supplied options |
| [`cache`](#cache) | serialize the device's Vulkan pipeline cache into out |

---

## Types

### Config

```mach
pub rec Config {
    loader: vk.lib.vk.GetInstanceProcAddr;
    cache:  *u8;
    bytes:  usize;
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

## Functions

### driver

```mach
pub fun driver(loader: *vk.lib.vk.GetInstanceProcAddr) smll.backend.Driver
```

expose the Vulkan adapters accessible through the supplied loader

| Parameter | |
| :--- | :--- |
| `loader` | pointer to the platform vkGetInstanceProcAddr function value, valid through open |
| **returns** | driver producing independently owned compute devices storing binary32, binary16, bfloat16 and int32 |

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
| **returns** | driver producing independently owned compute devices storing binary32, binary16, bfloat16 and int32 |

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

