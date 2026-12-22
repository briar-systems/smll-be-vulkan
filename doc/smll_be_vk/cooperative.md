[smll_be_vk](README.md) / **cooperative**

# smll_be_vk.cooperative

cooperative matrices of a device, which products of half operands run on where it has a size the shaders are built for

the matrix sizes a device multiplies differ between vendors, and a shader states its size in its types. so each size in
use is one module in matrix/ and one row of SIZES. a device lists its sizes with the fastest first, and gets the first
one that has a module. everything about a size is in its row, and the shader body, the pass after it and the choice of a
product read it from there

Source: [`src/cooperative.mach`](../../src/cooperative.mach)

| Type | | |
| :--- | :--- | :--- |
| [`Size`](#size) | `rec` | one size of matrices, as a product of rows by contracted elements with contracted elements by columns |
| [`Offer`](#offer) | `rec` | what a device offers |
| [`Features`](#features) | `rec` | features of a device, chained in a query of what it has or in a request for what the matrices need |

| Functions | |
| :--- | :--- |
| [`request`](#request) | ask for the features the matrices need, in a chain for the creation of a device |
| [`offer`](#offer-1) | what a device offers, which is nothing without the extension, a feature its shaders need or a size with a module |
| [`padded`](#padded) | places along an axis of outputs that whole blocks of matrices take |
| [`way`](#way) | the way cooperative matrices read a tiled product, or NONE where another kernel takes it |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `WAYS` | `u32` | `4` | how the matrices are read, by whether the elements of each operand lie side by side along the contraction or the outputs |
| `NONE` | `u32` | `WAYS` |  |
| `SUMS` | `usize` | `8388608` | sums scratch holds at most, a larger product running as ranges of its rows |
| `ALIGNMENT` | `usize` | `16` | bytes a device may want rows and columns of matrices aligned to, and as many elements of half |

## Types

### Size

```mach
pub rec Size {
    high:  u32;
    deep:  u32;
    wide:  u32;
    code:  ptr;
    bytes: usize;
}
```

one size of matrices, as a product of rows by contracted elements with contracted elements by columns

| Field | Type | |
| :--- | :--- | :--- |
| `high` | `u32` | rows of the first matrix and of the sums |
| `deep` | `u32` | columns of the first matrix and rows of the second |
| `wide` | `u32` | columns of the second matrix and of the sums |
| `code` | `ptr` | words of its module |
| `bytes` | `usize` | bytes of its module |

### Offer

```mach
pub rec Offer {
    size:  *Size;
    lanes: u32;
}
```

what a device offers

| Field | Type | |
| :--- | :--- | :--- |
| `size` | `*Size` | matrices it multiplies fastest among those with a module, nil when it has none |
| `lanes` | `u32` | invocations of a subgroup, which share each matrix |

### Features

```mach
pub rec Features {
    matrix: vk.lib.vk.PhysicalDeviceCooperativeMatrixFeaturesKHR;
    newest: vk.lib.vk.PhysicalDeviceVulkan13Features;
    newer:  vk.lib.vk.PhysicalDeviceVulkan12Features;
    older:  vk.lib.vk.PhysicalDeviceVulkan11Features;
}
```

features of a device, chained in a query of what it has or in a request for what the matrices need

## Functions

### request

```mach
pub fun request(f: *Features) ptr
```

ask for the features the matrices need, in a chain for the creation of a device

### offer

```mach
pub fun offer(api: *vk.lib.vk.InstanceDispatch, physical: vk.lib.vk.PhysicalDevice, version: u32, scratch: *smll.tensor.Tape) Offer
```

what a device offers, which is nothing without the extension, a feature its shaders need or a size with a module

| Parameter | |
| :--- | :--- |
| `version` | Vulkan version of the device |
| `scratch` | tape for the lists the driver fills |

### padded

```mach
pub fun padded(n: usize, side: u32) usize
```

places along an axis of outputs that whole blocks of matrices take

### way

```mach
pub fun way(c: *smll.backend.Command, size: *Size) u32
```

the way cooperative matrices read a tiled product, or NONE where another kernel takes it

| Parameter | |
| :--- | :--- |
| `c` | product without a bias, its operands shared across the outputs of a tile |
| `size` | matrices of the device, or nil |

