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
| [`sdpa_barrier`](#sdpa_barrier) | workgroup execution and shared-memory barrier |
| [`slot_code`](#slot_code) | storage code for one SdpaGrad slot |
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
| `p` | `smll_be_vk.layout.SdpaGrad` |  |  |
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

### sdpa_barrier

```mach
#[inline("always")]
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

