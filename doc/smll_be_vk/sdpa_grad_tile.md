[smll_be_vk](README.md) / **sdpa_grad_tile**

# smll_be_vk.sdpa_grad_tile

shared 64x32 register-tiled backward SDPA helpers and kernels for head depths up to 64

Source: [`src/sdpa_grad_tile.mach`](../../src/sdpa_grad_tile.mach)

| Functions | |
| :--- | :--- |
| [`dot4`](#dot4), [`splat`](#splat), [`load_row4`](#load_row4) | |
| [`dkv_run`](#dkv_run) | 64x32 register-tiled backward dK and dV kernel (256 threads) |
| [`dq_run`](#dq_run) | 64x32 register-tiled backward dQ kernel (256 threads) |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `PLAIN` | `u32` | `L.SDPA_PLAIN` | prefix visibility only |
| `BIASED` | `u32` | `L.SDPA_ADDITIVE` | additive score bias |
| `PACKED` | `u32` | `L.SDPA_PACKED` | causal visibility within each document |

## Variables

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `sh_c` | `[512]f32x4` |  |  |

## Functions

### dot4

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun dot4(a: f32x4, b: f32x4) f32
```

### splat

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun splat(x: f32) f32x4
```

### load_row4

```mach
#[inline("always")]
#[relax("float-contract")]
pub fun load_row4($all_f32: u1, slot: u32, off: u32, limit: u32, col: u32, quad_ok: u1) f32x4
```

### dkv_run

```mach
#[relax("float-contract")]
pub fun dkv_run($all_f32: u1, $mode: u32)
```

64x32 register-tiled backward dK and dV kernel (256 threads)

| Parameter | |
| :--- | :--- |
| `$all_f32` | enable aligned f32 quad loads and stores |
| `$mode` | PLAIN, BIASED or PACKED visibility |

### dq_run

```mach
#[relax("float-contract")]
pub fun dq_run($all_f32: u1, $mode: u32)
```

64x32 register-tiled backward dQ kernel (256 threads)

| Parameter | |
| :--- | :--- |
| `$all_f32` | enable aligned f32 quad loads and stores |
| `$mode` | PLAIN, BIASED or PACKED visibility |

