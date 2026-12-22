[smll_be_vk](README.md) / **walk**

# smll_be_vk.walk

how the kernels of a convolution walk the sweep they are given, see Sweep in the layout

Source: [`src/walk.mach`](../../src/walk.mach)

Uses types from [`smll_be_vk.layout`](layout.md).

| Type | | |
| :--- | :--- | :--- |
| [`Line`](#line) | `rec` | one axis in one phase |
| [`Part`](#part) | `rec` | the part of a sweep one workgroup or invocation settles besides its maps and places |
| [`Spots`](#spots) | `rec` | where an invocation that settles a few places is in its sweep |
| [`Tap`](#tap) | `rec` | a contracted element as its channel and tap |
| [`Seat`](#seat) | `rec` | where a place reads its first tap, not live when no plane has it |
| [`Row`](#row) | `rec` | where a place reads the first tap of a row of taps, not live when that row is outside the source |
| [`Spot`](#spot) | `rec` | the target element of map 0 at a place, not live when outside the target |

| Functions | |
| :--- | :--- |
| [`part`](#part-1) | the part numbered i, with a group past the last for a number past every part |
| [`spots`](#spots-1) | neighbouring invocations take neighbouring places, or groups where the sweep is woven, so that together they read whole cache lines |
| [`tap`](#tap-1) | |
| [`after`](#after) | the element by contracted elements after t |
| [`seat`](#seat-1) | place j of a part, counting over planes, rows and columns |
| [`row`](#row-1), [`spot`](#spot-1), [`source`](#source), [`filter`](#filter) | |

---

## Variables

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `plan` | `smll_be_vk.layout.Sweep` |  |  |

## Types

### Line

```mach
pub rec Line {
    start: i32;
    first: u32;
    count: u32;
}
```

one axis in one phase

| Field | Type | |
| :--- | :--- | :--- |
| `start` | `i32` | source position of the first place and tap it meets |
| `first` | `u32` | that tap |
| `count` | `u32` | taps it meets |

### Part

```mach
pub rec Part {
    group: u32;
    q_y:   u32;
    q_x:   u32;
    slot:  u32;
    k:     u32;
    last:  u32;
    y:     Line;
    x:     Line;
}
```

the part of a sweep one workgroup or invocation settles besides its maps and places

| Field | Type | |
| :--- | :--- | :--- |
| `slot` | `u32` | chunk of the contraction in this dispatch |
| `k` | `u32` | first contracted element |
| `last` | `u32` | contracted element after the last one |

### Spots

```mach
pub rec Spots {
    b:    Part;
    m:    u32;
    j:    u32;
    turn: u32;
}
```

where an invocation that settles a few places is in its sweep

| Field | Type | |
| :--- | :--- | :--- |
| `b` | `Part` | part it belongs to |
| `m` | `u32` | which of the invocations that share the maps of its places |
| `j` | `u32` | first of its places, the others a turn apart |
| `turn` | `u32` | places between two of its own |

### Tap

```mach
pub rec Tap {
    deep: u32;
    v:    u32;
    u:    u32;
}
```

a contracted element as its channel and tap

### Seat

```mach
pub rec Seat {
    base: u32;
    y:    i32;
    x:    i32;
    live: u32;
}
```

where a place reads its first tap, not live when no plane has it

### Row

```mach
pub rec Row {
    base: u32;
    x:    i32;
    live: u32;
}
```

where a place reads the first tap of a row of taps, not live when that row is outside the source

### Spot

```mach
pub rec Spot {
    base: u32;
    live: u32;
}
```

the target element of map 0 at a place, not live when outside the target

## Functions

### part

```mach
#[relax("float-contract")]
pub fun part(p: smll_be_vk.layout.Sweep, i: u32) Part
```

the part numbered i, with a group past the last for a number past every part

### spots

```mach
#[relax("float-contract")]
pub fun spots(p: smll_be_vk.layout.Sweep, tall: u32) Spots
```

neighbouring invocations take neighbouring places, or groups where the sweep is woven, so that together they read
whole cache lines

| Parameter | |
| :--- | :--- |
| `tall` | invocations that share the maps of a place |

### tap

```mach
#[relax("float-contract")]
pub fun tap(b: Part, k: u32) Tap
```

### after

```mach
#[relax("float-contract")]
pub fun after(b: Part, t: Tap, by: Tap) Tap
```

the element by contracted elements after t

### seat

```mach
#[relax("float-contract")]
pub fun seat(p: smll_be_vk.layout.Sweep, b: Part, j: u32) Seat
```

place j of a part, counting over planes, rows and columns

### row

```mach
#[relax("float-contract")]
pub fun row(p: smll_be_vk.layout.Sweep, at: Seat, deep: u32, down: i32) Row
```

### spot

```mach
#[relax("float-contract")]
pub fun spot(p: smll_be_vk.layout.Sweep, b: Part, j: u32) Spot
```

### source

```mach
#[relax("float-contract")]
pub fun source($code: u32, i: u32) f32
```

### filter

```mach
#[relax("float-contract")]
pub fun filter($code: u32, i: u32) f32
```

