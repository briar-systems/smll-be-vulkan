[smll_be_vk](README.md) / **sdpa_common**

# smll_be_vk.sdpa_common

shared bindings and operand helpers for fused forward SDPA compute shaders

Source: [`src/sdpa_common.mach`](../../src/sdpa_common.mach)

Uses types from [`smll_be_vk.layout`](layout.md).

| Type | | |
| :--- | :--- | :--- |
| [`Words`](#words) | `rec` | 32-bit word view of a storage buffer |
| [`Quads`](#quads) | `rec` | 128-bit vector view of a storage buffer |
| [`Elements`](#elements) | `rec` | 16-bit element view of a storage buffer |

| Functions | |
| :--- | :--- |
| [`biased`](#biased) | whether the compiled pipeline adds a broadcastable additive attention bias |
| [`packed`](#packed) | whether the compiled pipeline reads packed document starts |
| [`is_nan`](#is_nan) | bit-exact NaN test safe under relaxed float-contract compilation |
| [`max_score`](#max_score) | score maximum propagating NaN when biased, using GLSL NMax otherwise |
| [`any_nan4`](#any_nan4) | whether any lane of v is NaN |
| [`sdpa_barrier`](#sdpa_barrier) | workgroup execution and shared-memory barrier |
| [`slot_bits`](#slot_bits) | storage code and alias bit for one SDPA slot |
| [`slot_code`](#slot_code) | storage code for one SDPA slot |
| [`sdpa_read`](#sdpa_read) | load element i of an SDPA operand as f32 |
| [`bias_read`](#bias_read) | load element i of the additive attention bias as f32 |
| [`bias_not_neg_inf`](#bias_not_neg_inf) | whether bias element i has a raw bit pattern other than -inf |
| [`bias_read4`](#bias_read4) | load four consecutive key bias values at [key0..key0+3], zeroing lanes >= vis |
| [`bias_any4`](#bias_any4) | whether any visible key in [key0..key0+3] has a bias bit pattern other than -inf |
| [`sdpa_store`](#sdpa_store) | scale, optional blend, and store one f32 value to output element i |
| [`sdpa_store_pair`](#sdpa_store_pair) | store two neighbouring outputs starting at even index i for 16-bit outputs or any aligned pair |
| [`row_start`](#row_start) | first visible key, zero for plain and additive attention or padded rows |
| [`mask4`](#mask4) | mask four scores or weights outside the visible interval |
| [`row_visible`](#row_visible) | exclusive causal upper bound for query row r |
| [`sdpa_store_lse`](#sdpa_store_lse) | store natural-log log-sum-exp for one query row when SDPA_SAVE_LSE is requested |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `NEG_INF` | `u32` | `0xff800000` |  |
| `QNAN` | `u32` | `O.QNAN` |  |
| `LN2` | `f32` | `0.6931472f32` |  |
| `LOG2E` | `f32` | `1.442695f32` |  |

## Variables

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `q_buf` | `Words` |  |  |
| `q_quads` | `Quads` |  |  |
| `q_u16` | `Elements` |  |  |
| `k_buf` | `Words` |  |  |
| `k_quads` | `Quads` |  |  |
| `k_u16` | `Elements` |  |  |
| `v_buf` | `Words` |  |  |
| `v_quads` | `Quads` |  |  |
| `v_u16` | `Elements` |  |  |
| `y_buf` | `Words` |  |  |
| `y_quads` | `Quads` |  |  |
| `scratch_buf` | `Words` |  | split-K partial accumulator scratch buffer |
| `bias_buf` | `Words` |  | optional broadcastable additive attention bias or packed document starts |
| `bias_quads` | `Quads` |  |  |
| `p` | `smll_be_vk.layout.Sdpa` |  |  |
| `bias_mode` | `u32` | `L.SDPA_PLAIN` | 0 plain, 1 additive bias, 2 packed causal documents |
| `group` | `u32x3` |  |  |
| `groups` | `u32x3` |  |  |
| `lane` | `u32` |  |  |

## Types

### Words

```mach
pub rec Words {
    values: []u32;
}
```

32-bit word view of a storage buffer

### Quads

```mach
pub rec Quads {
    values: []u32x4;
}
```

128-bit vector view of a storage buffer

### Elements

```mach
pub rec Elements {
    data: []u16;
}
```

16-bit element view of a storage buffer

## Functions

### biased

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun biased() u1
```

whether the compiled pipeline adds a broadcastable additive attention bias

### packed

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun packed() u1
```

whether the compiled pipeline reads packed document starts

### is_nan

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun is_nan(x: f32) u1
```

bit-exact NaN test safe under relaxed float-contract compilation

### max_score

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun max_score(a: f32, b: f32) f32
```

score maximum propagating NaN when biased, using GLSL NMax otherwise

### any_nan4

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun any_nan4(v: f32x4) u1
```

whether any lane of v is NaN

### sdpa_barrier

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun sdpa_barrier()
```

workgroup execution and shared-memory barrier

### slot_bits

```mach
#[relax("float-contract")]
pub fun slot_bits(slot: u32) u32
```

storage code and alias bit for one SDPA slot

### slot_code

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun slot_code(slot: u32) u32
```

storage code for one SDPA slot

### sdpa_read

```mach
#[relax("float-contract")]
pub fun sdpa_read(slot: u32, i: u32) f32
```

load element i of an SDPA operand as f32

### bias_read

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun bias_read(i: u32) f32
```

load element i of the additive attention bias as f32

### bias_not_neg_inf

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun bias_not_neg_inf(i: u32) u1
```

whether bias element i has a raw bit pattern other than -inf

### bias_read4

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun bias_read4(row_base: u32, key0: u32, vis: u32) f32x4
```

load four consecutive key bias values at [key0..key0+3], zeroing lanes >= vis

### bias_any4

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun bias_any4(row_base: u32, key0: u32, vis: u32) u1
```

whether any visible key in [key0..key0+3] has a bias bit pattern other than -inf

### sdpa_store

```mach
#[relax("float-contract")]
pub fun sdpa_store(i: u32, value: f32)
```

scale, optional blend, and store one f32 value to output element i

### sdpa_store_pair

```mach
#[relax("float-contract")]
pub fun sdpa_store_pair(i: u32, first: f32, second: f32)
```

store two neighbouring outputs starting at even index i for 16-bit outputs or any aligned pair

### row_start

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun row_start(b: u32, h: u32, row: u32) u32
```

first visible key, zero for plain and additive attention or padded rows

| Parameter | |
| :--- | :--- |
| `b` | batch index |
| `h` | query head index |
| `row` | query row index |
| **returns** | document start in key coordinates |

### mask4

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun mask4(v: f32x4, col: u32, span: u32, fill: f32) f32x4
```

mask four scores or weights outside the visible interval

| Parameter | |
| :--- | :--- |
| `v` | scores or weights in key order |
| `col` | first key minus the row start, wrapping unsigned for earlier keys |
| `span` | visible key count from the row start |
| `fill` | negative infinity for scores, zero for weights |
| **returns** | lanes with relative index below span, fill elsewhere |

### row_visible

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun row_visible(row: u32) u32
```

exclusive causal upper bound for query row r

### sdpa_store_lse

```mach
#[relax("float-contract")]
pub fun sdpa_store_lse(b: u32, h: u32, row: u32, m_log2: f32, l_tot: f32, valid: u1)
```

store natural-log log-sum-exp for one query row when SDPA_SAVE_LSE is requested

