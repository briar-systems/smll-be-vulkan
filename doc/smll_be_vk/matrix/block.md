[smll_be_vk](../README.md) / [matrix](README.md) / **block**

# smll_be_vk.matrix.block

products of 16-bit operands by cooperative matrices of any size, one workgroup per block of outputs

the subgroup that is the workgroup multiplies matrices of high rows, wide columns and deep contracted elements. a block
is BLOCK of them each way, and its sums go to scratch in single, where settle.mach finds them. scratch pads both axes of
outputs to whole blocks. where the outputs end within a matrix, it covers the last ones that fill it instead, so every
element read lies in an operand, and what matrices past the end sum is the same again and nobody reads it

Source: [`src/matrix/block.mach`](../../../src/matrix/block.mach)

| Functions | |
| :--- | :--- |
| [`block`](#block) | |

---

## Variables

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `lanes` | `u32` | `32` | invocations of a subgroup |

## Functions

### block

```mach
pub fun block[Left, Right, Sum](high: u32, wide: u32, deep: u32)
```

