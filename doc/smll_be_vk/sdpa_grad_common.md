[smll_be_vk](README.md) / **sdpa_grad_common**

# smll_be_vk.sdpa_grad_common

shared bindings and operand helpers for fused backward SDPA compute shaders

Source: [`src/sdpa_grad_common.mach`](../../src/sdpa_grad_common.mach)

Uses types from [`smll_be_vk.layout`](layout.md).

| Type | | |
| :--- | :--- | :--- |
| [`Words`](#words) | `rec` | 32-bit word view of a storage buffer |
| [`Quads`](#quads) | `rec` | 128-bit vector view of a storage buffer |
| [`Elements`](#elements) | `rec` | 16-bit element view of a storage buffer |

| Functions | |
| :--- | :--- |
| [`biased`](#biased) | whether the compiled pipeline adds a broadcastable additive attention bias |
| [`sdpa_barrier`](#sdpa_barrier) | workgroup execution and shared-memory barrier |
| [`slot_code`](#slot_code) | storage code for one SdpaGrad slot |
| [`is_nan`](#is_nan) | whether x is NaN by raw IEEE-754 bits (unaffected by float-contract) |
| [`prob_from_lse4`](#prob_from_lse4) | softmax probability exp2(z - lse) with NaN lse taking precedence over -inf scores |
| [`bias_read`](#bias_read) | load element i of the additive attention bias as f32 |
| [`bias_not_neg_inf`](#bias_not_neg_inf) | whether bias element i has a raw bit pattern other than -inf |
| [`bias_read4`](#bias_read4) | load four consecutive key bias values at [key0..key0+3], zeroing lanes >= vis |
| [`bias_any4`](#bias_any4) | whether any visible key in [key0..key0+3] has a bias bit pattern other than -inf |
| [`bias_read4_rows`](#bias_read4_rows) | load bias values for four consecutive query rows [row0..row0+3] at one key, zeroing invisible or OOB rows |
| [`bias_any4_rows`](#bias_any4_rows) | whether any visible row in [row0..row0+3] at key has a bias bit pattern other than -inf |
| [`add_bias4`](#add_bias4) | add bias * log2(e) to score lanes, forcing lanes with bit-exact -inf bias to -inf |
| [`mask_neg_inf4`](#mask_neg_inf4) | zero lanes where the pre-exp2 score z is bit-exact -inf |
| [`read_f32`](#read_f32) | read one element from input binding slot as f32 |
| [`read_u16_slot`](#read_u16_slot) | read one 16-bit raw element word from input binding slot (Q, K, V, or dY) |
| [`write_out_u32`](#write_out_u32) | |
| [`store_out`](#store_out) | scale, optional blend, and store one f32 gradient element to out0 (which = 0) or out1 (which = 1) |
| [`store_out_pair`](#store_out_pair) | store two neighbouring gradient outputs starting at aligned even element i |
| [`row_visible`](#row_visible) | visible key prefix count for query row r |
| [`first_visible_row`](#first_visible_row) | first query row that can see any key >= k_base under causal masking |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `NEG_INF` | `u32` | `0xff800000` |  |
| `QNAN` | `u32` | `O.QNAN` |  |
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
| `v_buf` | `Words` |  | binding 2 holds V in dkv/dq passes and forward Y in prep |
| `v_quads` | `Quads` |  |  |
| `v_u16` | `Elements` |  |  |
| `dy_buf` | `Words` |  |  |
| `dy_quads` | `Quads` |  |  |
| `dy_u16` | `Elements` |  |  |
| `dlse_buf` | `Words` |  | contiguous f32 pairs [D, lse] per (b, h, r) written by prep and read by dkv/dq |
| `out0_buf` | `Words` |  | binding 5 holds lse (readonly use) in prep, dK in dkv, and dQ in dq |
| `out0_quads` | `Quads` |  |  |
| `out1_buf` | `Words` |  | binding 6 holds dV in dkv and a live placeholder buffer in prep/dq |
| `out1_quads` | `Quads` |  |  |
| `bias_buf` | `Words` |  | optional broadcastable additive attention bias |
| `bias_quads` | `Quads` |  |  |
| `p` | `smll_be_vk.layout.SdpaGrad` |  |  |
| `has_bias` | `u32` | `0` |  |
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

### sdpa_barrier

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun sdpa_barrier()
```

workgroup execution and shared-memory barrier

### slot_code

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun slot_code(slot: u32) u32
```

storage code for one SdpaGrad slot

### is_nan

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun is_nan(x: f32) u1
```

whether x is NaN by raw IEEE-754 bits (unaffected by float-contract)

### prob_from_lse4

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun prob_from_lse4(z: f32x4, lse: f32x4) f32x4
```

softmax probability exp2(z - lse) with NaN lse taking precedence over -inf scores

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

### bias_read4_rows

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun bias_read4_rows(bh_base: u32, row0: u32, key: u32) f32x4
```

load bias values for four consecutive query rows [row0..row0+3] at one key, zeroing invisible or OOB rows

### bias_any4_rows

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun bias_any4_rows(bh_base: u32, row0: u32, key: u32) u1
```

whether any visible row in [row0..row0+3] at key has a bias bit pattern other than -inf

### add_bias4

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun add_bias4(z: f32x4, b: f32x4, log2e4: f32x4) f32x4
```

add bias * log2(e) to score lanes, forcing lanes with bit-exact -inf bias to -inf

### mask_neg_inf4

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun mask_neg_inf4(p_val: f32x4, z_val: f32x4) f32x4
```

zero lanes where the pre-exp2 score z is bit-exact -inf

### read_f32

```mach
#[relax("float-contract")]
pub fun read_f32(slot: u32, i: u32) f32
```

read one element from input binding slot as f32

### read_u16_slot

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun read_u16_slot(slot: u32, i: u32) u32
```

read one 16-bit raw element word from input binding slot (Q, K, V, or dY)

### write_out_u32

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun write_out_u32(which: u32, i: u32, v: u32)
```

### store_out

```mach
#[relax("float-contract")]
pub fun store_out(which: u32, slot: u32, i: u32, value: f32)
```

scale, optional blend, and store one f32 gradient element to out0 (which = 0) or out1 (which = 1)

### store_out_pair

```mach
#[relax("float-contract")]
pub fun store_out_pair(which: u32, slot: u32, i: u32, first: f32, second: f32)
```

store two neighbouring gradient outputs starting at aligned even element i

### row_visible

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun row_visible(row: u32) u32
```

visible key prefix count for query row r

### first_visible_row

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun first_visible_row(k_base: u32) u32
```

first query row that can see any key >= k_base under causal masking

