[smll_be_vk](README.md) / **operand**

# smll_be_vk.operand

operands of a device command as every kernel sees them: their bindings, storage formats and positions

kernels that share workgroup memory live in modules of their own, because a driver may set aside the workgroup memory
of a whole module for each kernel in it, and what one does not use then limits how many of its workgroups run at once

the modules of products and convolutions let a multiplication and an addition round once. every function in them says so,
because the compiler expands no function into one that permits more, and the kernels are slower with calls left in them

Source: [`src/operand.mach`](../../src/operand.mach)

Uses types from [`smll_be_vk.layout`](layout.md).

| Type | | |
| :--- | :--- | :--- |
| [`Place`](#place) | `rec` | physical positions of one output coordinate in every operand |

| Functions | |
| :--- | :--- |
| [`barrier`](#barrier) | order the workgroup's accesses to its shared memory before every later one |
| [`word`](#word) | |
| [`bits`](#bits) | storage code of an operand, with L.ALIASED where it shares the output buffer |
| [`storage`](#storage) | storage code of an operand |
| [`four`](#four) | |
| [`raise`](#raise) | exact widening of the binary16 values in the upper halves of four words, without a branch |
| [`real`](#real) | |
| [`load`](#load) | element i of an operand in the arithmetic T, whose operands are all int32 when T is i32 |
| [`store_real`](#store_real), [`store`](#store), [`place`](#place-1) | |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `HALF_BITS` | `u32` | `16` |  |
| `HALF_MASK` | `u32` | `0xffff` |  |

## Variables

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `left` | `Words` |  |  |
| `right` | `Words` |  |  |
| `output` | `Words` |  |  |
| `s` | `smll_be_vk.layout.Shape` |  |  |
| `group` | `u32x3` |  |  |
| `groups` | `u32x3` |  |  |
| `lane` | `u32` |  |  |

## Types

### Place

```mach
pub rec Place {
    a: u32;
    b: u32;
    y: u32;
}
```

physical positions of one output coordinate in every operand

## Functions

### barrier

```mach
pub fun barrier()
```

order the workgroup's accesses to its shared memory before every later one

### word

```mach
pub fun word(operand: u32, i: u32) u32
```

### bits

```mach
pub fun bits(operand: u32) u32
```

storage code of an operand, with L.ALIASED where it shares the output buffer

### storage

```mach
pub fun storage(operand: u32) u32
```

storage code of an operand

### four

```mach
pub fun four(x: u32) u32x4
```

### raise

```mach
pub fun raise(h: u32x4) f32x4
```

exact widening of the binary16 values in the upper halves of four words, without a branch

### real

```mach
pub fun real(operand: u32, i: u32) f32
```

### load

```mach
pub fun load[T](operand: u32, i: u32) T
```

element i of an operand in the arithmetic T, whose operands are all int32 when T is i32

### store_real

```mach
pub fun store_real(i: u32, value: f32)
```

### store

```mach
pub fun store[T](i: u32, value: T)
```

### place

```mach
pub fun place(index: u32) Place
```

