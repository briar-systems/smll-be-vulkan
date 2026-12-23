[smll_be_vk](README.md) / **sweep**

# smll_be_vk.sweep

lower convolution and pooling commands to sweeps of filters over a source

Source: [`src/sweep.mach`](../../src/sweep.mach)

Uses types from [`smll_be_vk.layout`](layout.md).

| Type | | |
| :--- | :--- | :--- |
| [`Mode`](#mode) | `tag` | which convolution or pooling sweep a command lowers to |
| [`Plan`](#plan) | `rec` | how a sweep is divided among workgroups |

| Functions | |
| :--- | :--- |
| [`channeled`](#channeled) | whether the channels of a pixel lie closer together than its neighbours |
| [`plan`](#plan-1) | divide a convolution command, or a pass of a pooling command, among workgroups |
| [`product`](#product) | rewrite a convolution of single taps in place as the product it is, one for every group and batch |
| [`halve`](#halve) | divide the gradient of an image among two ranges of its windows, to run one after the other |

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
| `MAXIMA` | `u32` | `8` | untiled, windows without weights |
| `MEASURED` | `u32` | `9` |  |
| `GIVEN` | `u32` | `10` |  |
| `FEWER_DEEP` | `u32` | `11` | untiled, few maps, channels of a tap summed first |
| `SINGLY_DEEP` | `u32` | `12` | untiled, one map, channels of a tap summed first |
| `KERNELS` | `u32` | `13` |  |
| `HELD` | `usize` | `33554432` | words of scratch held at once at most, 128 MiB of them |

## Types

### Mode

```mach
pub tag Mode: u8 {
    conv_output;
    conv_image;
    conv_filter;
    pool_output;
    pool_image;
}
```

which convolution or pooling sweep a command lowers to

| Case | Payload | |
| :--- | :--- | :--- |
| `conv_output` |  | output channels from an image in a and filters in b |
| `conv_image` |  | gradient of the image from an output in a and filters in b |
| `conv_filter` |  | gradient of the filters from an image in a and an output in b |
| `pool_output` |  | greatest pixel of every window over an image in a |
| `pool_image` |  | gradient of the image from that of its greatest pixels |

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
target element, and each of the rounds adds a chunk to every partial sum. maxima leave as many partial maxima, in one
round

| Field | Type | |
| :--- | :--- | :--- |
| `sweep` | `smll_be_vk.layout.Sweep` | the sweep, with the first round's origin |
| `kernel` | `u32` | kernel to run |
| `total` | `usize` | workgroups of a round |
| `rounds` | `usize` | passes over the partial sums |
| `cost` | `usize` | multiplications of one workgroup at most |

## Functions

### channeled

```mach
pub fun channeled(v: *smll.backend.View) u1
```

whether the channels of a pixel lie closer together than its neighbours

### plan

```mach
pub fun plan(c: *smll.backend.Command, mode: Mode, k: *smll.backend.Convolution, wide: usize, p: *Plan) u1
```

divide a convolution command, or a pass of a pooling command, among workgroups

| Parameter | |
| :--- | :--- |
| `c` | validated command, a pooling command being a pass as lower takes it |
| `mode` | sweep mode matching the command |
| `k` | convolution or pooling shape of the command |
| `wide` | words of scratch each partial result takes |
| `p` | receives the plan on success |
| **returns** | 1, or 0 when positions or workgroups cannot be counted in a word |

### product

```mach
pub fun product(c: *smll.backend.Command, target: smll.backend.ConvolveTarget, k: *smll.backend.Convolution, p: *smll.backend.Command) u1
```

rewrite a convolution of single taps in place as the product it is, one for every group and batch

a product reads its operands more directly, but each covers the pixels of one image, so small images stay a sweep

| Parameter | |
| :--- | :--- |
| `c` | validated convolution command |
| `target` | operand the convolution writes |
| `k` | convolution shape of the command |
| `p` | receives the product |
| **returns** | whether it was rewritten |

### halve

```mach
pub fun halve(c: *smll.backend.Command, k: *smll.backend.Convolution, parts: *smll.backend.Command) u1
```

divide the gradient of an image among two ranges of its windows, to run one after the other

ranges of images or channels write apart. ranges of rows or columns add to the pixels where they meet, so the second
keeps what the first left. it writes only the pixels its windows can reach, and there may be none

| Parameter | |
| :--- | :--- |
| `c` | validated pool_image command of two windows or more |
| `k` | pooling shape of the command |
| `parts` | pointer to two, receiving both commands with their shapes by value |
| **returns** | whether there is a second one |

