[smll_be_vk](README.md) / **sweep**

# smll_be_vk.sweep

lower convolution commands to sweeps of filters over a source

Source: [`src/sweep.mach`](../../src/sweep.mach)

Uses types from [`smll_be_vk.layout`](layout.md).

| Type | | |
| :--- | :--- | :--- |
| [`Plan`](#plan) | `rec` | how a sweep is divided among workgroups |

| Functions | |
| :--- | :--- |
| [`plan`](#plan-1) | divide a convolution command among workgroups |
| [`product`](#product) | rewrite a convolution of single taps in place as the product it is, one for every group and batch |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `LARGE` | `u32` | `0` | kernels of a sweep, in the order of their pipelines |
| `BROAD` | `u32` | `1` | tiled, many maps |
| `NARROW` | `u32` | `2` | tiled, some maps |
| `LARGE_DEEP` | `u32` | `3` | the tiled ones again, staging the source along the contraction |
| `BROAD_DEEP` | `u32` | `4` |  |
| `NARROW_DEEP` | `u32` | `5` |  |
| `FEWER` | `u32` | `6` | untiled, few maps |
| `SINGLY` | `u32` | `7` | untiled, one map |
| `KERNELS` | `u32` | `8` |  |

## Types

### Plan

```mach
pub rec Plan {
    sweep:  smll_be_vk.layout.Sweep;
    kernel: u32;
    total:  usize;
    rounds: usize;
    cost:   usize;
}
```

how a sweep is divided among workgroups

a contraction in one part goes to the target itself. several parts leave partial sums, sweep.chunks of them for every
target element, and each of the rounds adds a chunk to every partial sum

| Field | Type | |
| :--- | :--- | :--- |
| `sweep` | `smll_be_vk.layout.Sweep` | the sweep, with the first round's origin |
| `kernel` | `u32` | kernel to run |
| `total` | `usize` | workgroups of a round |
| `rounds` | `usize` | passes over the partial sums |
| `cost` | `usize` | multiplications of one workgroup at most |

## Functions

### plan

```mach
pub fun plan(c: *smll.backend.Command, p: *Plan) u1
```

divide a convolution command among workgroups

| Parameter | |
| :--- | :--- |
| `c` | validated convolution command |
| `p` | receives the plan on success |
| **returns** | 1, or 0 when positions or workgroups cannot be counted in a word |

### product

```mach
pub fun product(c: *smll.backend.Command, p: *smll.backend.Command) u1
```

rewrite a convolution of single taps in place as the product it is, one for every group and batch

a product reads its operands more directly, but each covers the pixels of one image, so small images stay a sweep

| Parameter | |
| :--- | :--- |
| `c` | validated convolution command |
| `p` | receives the product |
| **returns** | whether it was rewritten |

