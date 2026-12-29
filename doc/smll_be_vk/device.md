[smll_be_vk](README.md) / **device**

# smll_be_vk.device

independent Vulkan compute devices. serialize calls to each device and keep its loader alive

Source: [`src/device.mach`](../../src/device.mach)

| Type | | |
| :--- | :--- | :--- |
| [`Config`](#config) | `rec` | options for Vulkan devices opened through a driver |
| [`Program`](#program) | `rec` | compiled custom compute shader program description |

| Functions | |
| :--- | :--- |
| [`driver`](#driver) | expose the Vulkan adapters accessible through the supplied loader |
| [`configured`](#configured) | expose the Vulkan adapters accessible through the supplied options |
| [`cache`](#cache) | serialize the device's Vulkan pipeline cache into out |
| [`compile`](#compile) | compile a custom SPIR-V compute pipeline on d, reusing its pipeline cache |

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

### Program

```mach
pub rec Program {
    code:      *u8;
    bytes:     usize;
    entry:     *u8;
    bindings:  usize;
    param_len: usize;
}
```

compiled custom compute shader program description

code must be 4-byte aligned (use #[align(4)] on embedded [_]u8), start with
SPIR-V magic 0x07230203, and have a non-zero byte length that is a multiple of
four. shaders must target Vulkan 1.1 with no optional device features,
matching how the device is opened. bindings maps to consecutive STORAGE_BUFFER
descriptors 0..bindings-1 in set 0, and param_len maps to a single COMPUTE_BIT
push-constant range at offset 0.

| Field | Type | |
| :--- | :--- | :--- |
| `code` | `*u8` | 4-byte aligned SPIR-V bytecode bytes |
| `bytes` | `usize` | byte length of code, non-zero multiple of 4 |
| `entry` | `*u8` | NUL-terminated compute entry point name |
| `bindings` | `usize` | number of consecutive storage buffer bindings in descriptor set 0 |
| `param_len` | `usize` | push-constant block length in bytes, multiple of 4 |

## Functions

### driver

```mach
pub fun driver(loader: *vk.lib.vk.GetInstanceProcAddr) smll.backend.Driver
```

expose the Vulkan adapters accessible through the supplied loader

| Parameter | |
| :--- | :--- |
| `loader` | pointer to the platform vkGetInstanceProcAddr function value, valid through open |
| **returns** | driver producing independently owned compute devices storing binary32, binary16, bfloat16, int32, and int8 and uint8 where supported |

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
| **returns** | driver producing independently owned compute devices storing binary32, binary16, bfloat16, int32, and int8 and uint8 where supported |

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
| `program` | SPIR-V bytecode, entry point, binding count and push-constant length |
| `out` | receives the compiled kernel on success |
| **returns** | one on success, zero otherwise |

