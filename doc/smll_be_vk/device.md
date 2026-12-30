[smll_be_vk](README.md) / **device**

# smll_be_vk.device

independent Vulkan compute devices. serialize calls to each device and keep its loader alive

Source: [`src/device.mach`](../../src/device.mach)

| Type | | |
| :--- | :--- | :--- |
| [`Config`](#config) | `rec` | options for Vulkan devices opened through a driver |
| [`Capabilities`](#capabilities) | `rec` | enabled compute features, independent of which built-in matrix kernels can run |
| [`Program`](#program) | `rec` | custom compute shader and optional pipeline settings, borrowed only through compile |

| Functions | |
| :--- | :--- |
| [`driver`](#driver) | expose the Vulkan adapters accessible through the supplied loader |
| [`configured`](#configured) | expose the Vulkan adapters accessible through the supplied options |
| [`cache`](#cache) | serialize the device's Vulkan pipeline cache into out |
| [`capabilities`](#capabilities-1) | read the features enabled at open without querying the driver or borrowing device state |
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

