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
| [`sdpa_barrier`](#sdpa_barrier) | workgroup execution and shared-memory barrier |
| [`slot_bits`](#slot_bits) | storage code and alias bit for one SDPA slot |
| [`slot_code`](#slot_code) | storage code for one SDPA slot |
| [`sdpa_read`](#sdpa_read) | load element i of an SDPA operand as f32 |
| [`sdpa_store`](#sdpa_store) | scale, optional blend, and store one f32 value to output element i |
| [`sdpa_store_pair`](#sdpa_store_pair) | store two neighbouring outputs starting at even index i for 16-bit outputs or any aligned pair |
| [`row_visible`](#row_visible) | visible key prefix count for query row r |
| [`sdpa_store_lse`](#sdpa_store_lse) | store natural-log log-sum-exp for one query row when SDPA_SAVE_LSE is requested |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `NEG_INF` | `u32` | `0xff800000` |  |
| `LN2` | `f32` | `0.6931472f32` |  |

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
| `p` | `smll_be_vk.layout.Sdpa` |  |  |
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

### row_visible

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun row_visible(row: u32) u32
```

visible key prefix count for query row r

### sdpa_store_lse

```mach
#[relax("float-contract")]
pub fun sdpa_store_lse(b: u32, h: u32, row: u32, m_log2: f32, l_tot: f32, valid: u1)
```

store natural-log log-sum-exp for one query row when SDPA_SAVE_LSE is requested

