[smll_be_vk](README.md) / **operand**

# smll_be_vk.operand

operands of a device command as every kernel sees them: their bindings, storage formats and positions

kernels that share workgroup memory live in modules of their own, because a driver may set aside the workgroup memory
of a whole module for each kernel in it, and what one does not use then limits how many of its workgroups run at once

the modules of products and convolutions let a multiplication and an addition round once. every function in them says
so, and element here, because the compiler expands no function into one that permits more, and the kernels are slower
with calls left in them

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
| [`widen`](#widen) | exact widening of binary16 bits |
| [`four`](#four) | |
| [`raise`](#raise) | exact widening of the binary16 values in the upper halves of four words, without a branch |
| [`is_nan`](#is_nan) | bit-exact NaN test safe under relaxed float-contract compilation |
| [`widen_half`](#widen_half) | branchless exact widening of binary16 bits, safe to inline into float-contract shaders |
| [`widen_half4`](#widen_half4) | branchless exact widening of four binary16 values in the upper halves of words, safe for float-contract shaders |
| [`half`](#half) | binary16 bits nearest to x, ties to even, with quiet NaN |
| [`bfloat`](#bfloat) | upper half of x rounded to nearest with ties to even, with quiet NaN, as the host stores bfloat |
| [`real`](#real) | |
| [`element`](#element) | element i of an input |
| [`load`](#load) | element i of an operand in the arithmetic T, whose operands are all int32 when T is i32 |
| [`store_real`](#store_real) | |
| [`store_pair`](#store_pair) | store two neighbouring elements, the first at an even position in 16-bit storage, whose word this invocation owns |
| [`store`](#store), [`place`](#place-1) | |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `HALF_BITS` | `u32` | `16` |  |
| `HALF_MASK` | `u32` | `0xffff` |  |
| `QNAN` | `u32` | `0x7fc00000` |  |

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
#[inline("always")]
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

### widen

```mach
pub fun widen(h: u32) f32
```

exact widening of binary16 bits

### four

```mach
pub fun four(x: u32) u32x4
```

### raise

```mach
pub fun raise(h: u32x4) f32x4
```

exact widening of the binary16 values in the upper halves of four words, without a branch

### is_nan

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun is_nan(x: f32) u1
```

bit-exact NaN test safe under relaxed float-contract compilation

### widen_half

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun widen_half(h: u32) f32
```

branchless exact widening of binary16 bits, safe to inline into float-contract shaders

### widen_half4

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun widen_half4(hi4: u32x4) f32x4
```

branchless exact widening of four binary16 values in the upper halves of words, safe for float-contract shaders

### half

```mach
pub fun half(x: f32) u32
```

binary16 bits nearest to x, ties to even, with quiet NaN

### bfloat

```mach
pub fun bfloat(x: f32) u32
```

upper half of x rounded to nearest with ties to even, with quiet NaN, as the host stores bfloat

### real

```mach
pub fun real(operand: u32, i: u32) f32
```

### element

```mach
#[relax("float-contract")]
pub fun element($code: u32, operand: u32, i: u32) f32
```

element i of an input. inputs that share a storage code are read as it says. L.MIXED instead tests on every load the code
and whether the output shares the buffer, which a driver compiles into slower code for the rest of the kernel too

### load

```mach
pub fun load[T](operand: u32, i: u32) T
```

element i of an operand in the arithmetic T, whose operands are all int32 when T is i32

### store_real

```mach
pub fun store_real(i: u32, value: f32)
```

### store_pair

```mach
pub fun store_pair(i: u32, first: f32, second: f32)
```

store two neighbouring elements, the first at an even position in 16-bit storage, whose word this invocation owns

### store

```mach
pub fun store[T](i: u32, value: T)
```

### place

```mach
pub fun place(index: u32) Place
```

