[smll_be_vk](../README.md) / [p2p](README.md) / **math**

# smll_be_vk.p2p.math

software IEEE-754 and integer reduction arithmetic matching p2p_reduce.mach and smll.dist

provides pure 32-bit-word binary64, signed 64-bit, binary16, and bfloat16
helpers so unit tests verify the exact shader algorithms without a GPU, plus
fixed-rank-order host-staged reductions for Mode.host_staged and double tensors

Source: [`src/p2p/math.mach`](../../../src/p2p/math.mach)

| Type | | |
| :--- | :--- | :--- |
| [`U64`](#u64) | `rec` | 64-bit word pair stored as two 32-bit halves without requiring Int64 or Float64 |

| Functions | |
| :--- | :--- |
| [`min_f32_bits`](#min_f32_bits) | IEEE-754-2019 minimum on raw binary32 bits (-0.0 \< +0.0, canonical quiet NaN) |
| [`max_f32_bits`](#max_f32_bits) | IEEE-754-2019 maximum on raw binary32 bits (-0.0 \< +0.0, canonical quiet NaN) |
| [`f16_to_f32_bits`](#f16_to_f32_bits) | exact bit-level binary16 to binary32 widening without subnormal flush-to-zero |
| [`f32_to_f16_bits`](#f32_to_f16_bits) | exact IEEE-754 round-to-nearest-even binary32 to binary16 conversion |
| [`bf16_to_f32_bits`](#bf16_to_f32_bits) | exact bfloat16 to binary32 widening |
| [`f32_to_bf16_bits`](#f32_to_bf16_bits) | exact IEEE-754 round-to-nearest-even binary32 to bfloat16 matching smll.dist.rendezvous |
| [`f32_to_f64`](#f32_to_f64) | exact IEEE-754 binary32 to software binary64 conversion |
| [`f64_add`](#f64_add) | exact IEEE-754 round-to-nearest-even software binary64 addition |
| [`f64_div_u32`](#f64_div_u32) | exact IEEE-754 round-to-nearest-even software binary64 division by positive integer d |
| [`f64_to_f32_bits`](#f64_to_f32_bits) | exact IEEE-754 round-to-nearest-even software binary64 to binary32 conversion |
| [`i64_add_i32`](#i64_add_i32) | software signed 64-bit addition of an int32 value |
| [`i32_to_i64`](#i32_to_i64) | sign-extend an int32 bit pattern into a software signed 64-bit accumulator |
| [`i64_clamp_i32_bits`](#i64_clamp_i32_bits) | clamp a software signed 64-bit accumulator once to [INT32_MIN, INT32_MAX] |
| [`i64_div_u32_bits`](#i64_div_u32_bits) | exact sign-magnitude signed 64-bit division by positive u32 truncating toward zero |
| [`shader_dtype_code`](#shader_dtype_code) | map a backend dtype to its p2p_reduce shader dtype code |
| [`reduce_staged`](#reduce_staged) | reduce host-staged rank buffers in fixed rank order 0..world-1 into staged[0] |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `OP_SUM` | `u32` | `0` | reduction operation codes matching p2p_reduce.mach push constants |
| `OP_MEAN` | `u32` | `1` |  |
| `OP_MIN` | `u32` | `2` |  |
| `OP_MAX` | `u32` | `3` |  |
| `DTYPE_SINGLE` | `u32` | `0` | reduction dtype codes matching p2p_reduce.mach push constants |
| `DTYPE_HALF` | `u32` | `1` |  |
| `DTYPE_BFLOAT` | `u32` | `2` |  |
| `DTYPE_INT32` | `u32` | `3` |  |

## Types

### U64

```mach
pub rec U64 {
    lo: u32;
    hi: u32;
}
```

64-bit word pair stored as two 32-bit halves without requiring Int64 or Float64

| Field | Type | |
| :--- | :--- | :--- |
| `lo` | `u32` | low 32 bits |
| `hi` | `u32` | high 32 bits |

## Functions

### min_f32_bits

```mach
pub fun min_f32_bits(a: u32, b: u32) u32
```

IEEE-754-2019 minimum on raw binary32 bits (-0.0 \< +0.0, canonical quiet NaN)

| Parameter | |
| :--- | :--- |
| `a` | first binary32 bit pattern |
| `b` | second binary32 bit pattern |
| **returns** | minimum binary32 bit pattern |

### max_f32_bits

```mach
pub fun max_f32_bits(a: u32, b: u32) u32
```

IEEE-754-2019 maximum on raw binary32 bits (-0.0 \< +0.0, canonical quiet NaN)

| Parameter | |
| :--- | :--- |
| `a` | first binary32 bit pattern |
| `b` | second binary32 bit pattern |
| **returns** | maximum binary32 bit pattern |

### f16_to_f32_bits

```mach
pub fun f16_to_f32_bits(h: u32) u32
```

exact bit-level binary16 to binary32 widening without subnormal flush-to-zero

| Parameter | |
| :--- | :--- |
| `h` | binary16 value in the low 16 bits |
| **returns** | exact binary32 bit pattern |

### f32_to_f16_bits

```mach
pub fun f32_to_f16_bits(bits: u32) u32
```

exact IEEE-754 round-to-nearest-even binary32 to binary16 conversion

| Parameter | |
| :--- | :--- |
| `bits` | binary32 bit pattern |
| **returns** | binary16 bit pattern in the low 16 bits |

### bf16_to_f32_bits

```mach
pub fun bf16_to_f32_bits(b: u32) u32
```

exact bfloat16 to binary32 widening

| Parameter | |
| :--- | :--- |
| `b` | bfloat16 value in the low 16 bits |
| **returns** | exact binary32 bit pattern |

### f32_to_bf16_bits

```mach
pub fun f32_to_bf16_bits(bits: u32) u32
```

exact IEEE-754 round-to-nearest-even binary32 to bfloat16 matching smll.dist.rendezvous

| Parameter | |
| :--- | :--- |
| `bits` | binary32 bit pattern |
| **returns** | bfloat16 bit pattern in the low 16 bits |

### f32_to_f64

```mach
pub fun f32_to_f64(bits: u32) U64
```

exact IEEE-754 binary32 to software binary64 conversion

| Parameter | |
| :--- | :--- |
| `bits` | binary32 bit pattern |
| **returns** | exact software binary64 word pair |

### f64_add

```mach
pub fun f64_add(a_in: U64, b_in: U64) U64
```

exact IEEE-754 round-to-nearest-even software binary64 addition

| Parameter | |
| :--- | :--- |
| `a_in` | first binary64 word pair |
| `b_in` | second binary64 word pair |
| **returns** | exact rounded sum as a binary64 word pair |

### f64_div_u32

```mach
pub fun f64_div_u32(a: U64, d: u32) U64
```

exact IEEE-754 round-to-nearest-even software binary64 division by positive integer d

| Parameter | |
| :--- | :--- |
| `a` | dividend binary64 word pair |
| `d` | positive integer divisor |
| **returns** | exact rounded quotient as a binary64 word pair |

### f64_to_f32_bits

```mach
pub fun f64_to_f32_bits(a: U64) u32
```

exact IEEE-754 round-to-nearest-even software binary64 to binary32 conversion

| Parameter | |
| :--- | :--- |
| `a` | software binary64 word pair |
| **returns** | binary32 bit pattern |

### i64_add_i32

```mach
pub fun i64_add_i32(a: U64, v: i32) U64
```

software signed 64-bit addition of an int32 value

| Parameter | |
| :--- | :--- |
| `a` | signed 64-bit accumulator stored as (lo, hi) |
| `v` | signed 32-bit addend |
| **returns** | updated signed 64-bit accumulator |

### i32_to_i64

```mach
pub fun i32_to_i64(bits: u32) U64
```

sign-extend an int32 bit pattern into a software signed 64-bit accumulator

| Parameter | |
| :--- | :--- |
| `bits` | raw two's complement 32-bit signed integer |
| **returns** | sign-extended 64-bit accumulator |

### i64_clamp_i32_bits

```mach
pub fun i64_clamp_i32_bits(a: U64) u32
```

clamp a software signed 64-bit accumulator once to [INT32_MIN, INT32_MAX]

| Parameter | |
| :--- | :--- |
| `a` | signed 64-bit accumulator stored as (lo, hi) |
| **returns** | clamped two's complement int32 bit pattern |

### i64_div_u32_bits

```mach
pub fun i64_div_u32_bits(a: U64, d: u32) u32
```

exact sign-magnitude signed 64-bit division by positive u32 truncating toward zero

| Parameter | |
| :--- | :--- |
| `a` | signed 64-bit accumulator stored as (lo, hi) |
| `d` | positive integer divisor |
| **returns** | truncated quotient as a two's complement int32 bit pattern |

### shader_dtype_code

```mach
pub fun shader_dtype_code(dt: smll.backend.DType, out: *u32) u1
```

map a backend dtype to its p2p_reduce shader dtype code

| Parameter | |
| :--- | :--- |
| `dt` | backend dtype (single, half, bfloat, or int32) |
| `out` | receives the shader dtype code on success |
| **returns** | one when supported by p2p_reduce, zero otherwise |

### reduce_staged

```mach
pub fun reduce_staged(staged: **u64, world: usize, count: usize, dtype: smll.backend.DType, rop: u32)
```

reduce host-staged rank buffers in fixed rank order 0..world-1 into staged[0]

| Parameter | |
| :--- | :--- |
| `staged` | array of world host-staged buffer pointers |
| `world` | number of participating ranks |
| `count` | number of elements per buffer |
| `dtype` | reduction dtype (double, single, half, bfloat, or int32) |
| `rop` | reduction operation code (OP_SUM, OP_MEAN, OP_MIN, or OP_MAX) |

