[smll_be_vk](README.md) / **layout**

# smll_be_vk.layout

shared host and SPIR-V command encoding

Source: [`src/layout.mach`](../../src/layout.mach)

| Type | | |
| :--- | :--- | :--- |
| [`Blocking`](#blocking) | `rec` | blocking of a tiled kernel, specialized per pipeline as constants numbered in field order |
| [`Shape`](#shape) | `rec` | push constants in physical elements, mirroring the backend command |
| [`Axis`](#axis) | `rec` | one spatial axis of a sweep, along which taps meet a source at regular distances |
| [`Walk`](#walk) | `rec` | strides of one operand of a sweep besides those along its axes, in elements |
| [`Sweep`](#sweep) | `rec` | a convolution or pooling command as filters swept over a source, whichever of its operands it writes |
| [`Adam`](#adam) | `rec` | uniform block of a fused Adam/AdamW update or overflow check |
| [`Attend`](#attend) | `rec` | one paged attention of a row for each sequence, over keys and values that lie in blocks |
| [`Combine`](#combine) | `rec` | the partial results of a paged attention summed to its result |
| [`Sdpa`](#sdpa) | `rec` | uniform block of fused forward scaled dot-product attention over 4-D strided tensors |
| [`SdpaGrad`](#sdpagrad) | `rec` | uniform block of fused backward scaled dot-product attention over 4-D strided tensors |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `TILE` | `u32` | `8` | product tile width and height |
| `GROUP` | `u32` | `TILE * TILE` | invocations per workgroup of every kernel but the tiled product |
| `BLOCK_M` | `u32` | `128` | largest product output rows per workgroup |
| `BLOCK_N` | `u32` | `128` | largest product output columns per workgroup |
| `BLOCK_K` | `u32` | `8` | largest inner elements staged per step |
| `THREAD_M` | `u32` | `8` | largest product output rows per invocation |
| `THREAD_N` | `u32` | `8` | largest product output columns per invocation |
| `THREADS` | `u32` | `256` | invocations per product workgroup in every blocking |
| `SMALL_GROUPS` | `u32` | `4` | subgroups of a workgroup that multiplies cooperative matrices, by the size of its tile, and the words both share |
| `LARGE_GROUPS` | `u32` | `8` |  |
| `STAGED` | `u32` | `5120` |  |
| `LARGE` | `Blocking` | `Blocking{...}` |  |
| `SMALL` | `Blocking` | `Blocking{...}` |  |
| `QUANT_LARGE` | `Blocking` | `Blocking{...}` | blockings of tiled quantized products (BK = 32 = P.GROUP) |
| `QUANT_MEDIUM` | `Blocking` | `Blocking{...}` |  |
| `QUANT_SMALL` | `Blocking` | `Blocking{...}` |  |
| `QUANT_MEDIUM_SPLIT` | `Blocking` | `Blocking{...}` |  |
| `QUANT_SMALL_SPLIT` | `Blocking` | `Blocking{...}` |  |
| `NORM_RMS` | `Blocking` | `Blocking{...}` | specialization of norm.mach selecting rms (0) or centered layer (1) normalization |
| `NORM_LAYER` | `Blocking` | `Blocking{...}` |  |
| `WINOGRAD` | `Blocking` | `Blocking{...}` | specialization of winograd.mach output stage (bias selected via spec id 6) |
| `ROTATE_SINGLE` | `Blocking` | `Blocking{...}` | specialization of rotate.mach selecting single-pair (0) or paired-output (1) execution |
| `ROTATE_PAIRED` | `Blocking` | `Blocking{...}` |  |
| `DROPOUT_SINGLE` | `Blocking` | `Blocking{...}` | specialization of dropout.mach selecting single-element (0) or paired-output (1) execution |
| `DROPOUT_PAIRED` | `Blocking` | `Blocking{...}` |  |
| `COMPUTE_SINGLE` | `Blocking` | `Blocking{...}` | specialization of compute.mach selecting single-element (0) or paired-output (1) execution |
| `COMPUTE_PAIRED` | `Blocking` | `Blocking{...}` |  |
| `BROAD` | `Blocking` | `Blocking{...}` | blockings of a sweep, by maps and places |
| `MEDIUM` | `Blocking` | `Blocking{...}` |  |
| `NARROW` | `Blocking` | `Blocking{...}` |  |
| `CONV_SMALL` | `Blocking` | `Blocking{...}` |  |
| `SLIM` | `Blocking` | `Blocking{...}` |  |
| `TINY` | `Blocking` | `Blocking{...}` |  |
| `LARGE_DEEP` | `Blocking` | `Blocking{...}` |  |
| `BROAD_DEEP` | `Blocking` | `Blocking{...}` |  |
| `MEDIUM_DEEP` | `Blocking` | `Blocking{...}` |  |
| `NARROW_DEEP` | `Blocking` | `Blocking{...}` |  |
| `CONV_SMALL_DEEP` | `Blocking` | `Blocking{...}` |  |
| `SLIM_DEEP` | `Blocking` | `Blocking{...}` |  |
| `TINY_DEEP` | `Blocking` | `Blocking{...}` |  |
| `SINGLY` | `Blocking` | `Blocking{...}` | maps of an untiled sweep's invocation, which uses no other field except deep for summing a tap's channels first |
| `FEWER` | `Blocking` | `Blocking{...}` |  |
| `SINGLY_DEEP` | `Blocking` | `Blocking{...}` |  |
| `FEWER_DEEP` | `Blocking` | `Blocking{...}` |  |
| `HELD` | `u32` | `16` | elements of a row an invocation of the softmax kernels holds |
| `STRIP` | `u32` | `HELD * GROUP` | elements of a row a workgroup of them holds |
| `SCORES` | `u32` | `0` | what a row of the softmax kernels is |
| `BIASED` | `u32` | `1` | scores and the terms added to them |
| `GRADIENT` | `u32` | `2` | probabilities and their gradient |
| `WHOLE` | `u32` | `0` | what computes a row of the softmax kernels |
| `LONE` | `u32` | `1` | one invocation |
| `MEASURE` | `u32` | `2` | several workgroups, each first leaving in scratch what its part adds to the row |
| `SETTLE` | `u32` | `3` | the same workgroups, joining what all of them left |
| `WAYS` | `u32` | `4` |  |
| `SCORES_WHOLE` | `Blocking` | `Blocking{...}` | specializations of the softmax kernels, what a row is in m and what computes it in n, which use no other field |
| `SCORES_LONE` | `Blocking` | `Blocking{...}` |  |
| `SCORES_MEASURE` | `Blocking` | `Blocking{...}` |  |
| `SCORES_SETTLE` | `Blocking` | `Blocking{...}` |  |
| `BIASED_WHOLE` | `Blocking` | `Blocking{...}` |  |
| `BIASED_LONE` | `Blocking` | `Blocking{...}` |  |
| `BIASED_MEASURE` | `Blocking` | `Blocking{...}` |  |
| `BIASED_SETTLE` | `Blocking` | `Blocking{...}` |  |
| `GRADIENT_WHOLE` | `Blocking` | `Blocking{...}` |  |
| `GRADIENT_LONE` | `Blocking` | `Blocking{...}` |  |
| `GRADIENT_MEASURE` | `Blocking` | `Blocking{...}` |  |
| `GRADIENT_SETTLE` | `Blocking` | `Blocking{...}` |  |
| `MAXIMA` | `u32` | `0` | what the kernels of windows leave |
| `MEASURED` | `u32` | `1` | that and the share of the gradient a tap receives, or the taps that tie in a part of it |
| `JOINED` | `u32` | `2` | the same from what every part left |
| `GIVEN` | `u32` | `3` | the gradient of the pixels |
| `WINDOW_MAXIMA` | `Blocking` | `Blocking{...}` | specializations of those kernels, which use no other field |
| `WINDOW_MEASURED` | `Blocking` | `Blocking{...}` |  |
| `WINDOW_JOINED` | `Blocking` | `Blocking{...}` |  |
| `WINDOW_GIVEN` | `Blocking` | `Blocking{...}` |  |
| `SELECT_ARGMAX` | `u32` | `0` | what the selection kernels compute |
| `SELECT_TOPK_64` | `u32` | `1` | top k values and indices per row, buffer width 64 |
| `SELECT_TOPK_256` | `u32` | `2` | top k values and indices per row, buffer width 256 |
| `SELECT_DIRECT` | `u32` | `0` | how the selection kernels partition a row |
| `SELECT_SPLIT` | `u32` | `1` | several workgroups each write a part's pairs to scratch |
| `SELECT_MERGE` | `u32` | `2` | one workgroup reduces the parts' pairs from scratch |
| `SELECT_ARGMAX_DIRECT` | `Blocking` | `Blocking{...}` | specializations of the selection kernels, kind in m and way in n, which use no other field |
| `SELECT_ARGMAX_SPLIT` | `Blocking` | `Blocking{...}` |  |
| `SELECT_ARGMAX_MERGE` | `Blocking` | `Blocking{...}` |  |
| `SELECT_TOPK64_DIRECT` | `Blocking` | `Blocking{...}` |  |
| `SELECT_TOPK64_SPLIT` | `Blocking` | `Blocking{...}` |  |
| `SELECT_TOPK64_MERGE` | `Blocking` | `Blocking{...}` |  |
| `SELECT_TOPK256_DIRECT` | `Blocking` | `Blocking{...}` |  |
| `SELECT_TOPK256_SPLIT` | `Blocking` | `Blocking{...}` |  |
| `SELECT_TOPK256_MERGE` | `Blocking` | `Blocking{...}` |  |
| `MATRIX_OUTER_OUTER` | `Blocking` | `Blocking{...}` | specializations of the products by cooperative matrices, by whether elements of the first operand and of the second lie side by side along the contraction |
| `MATRIX_OUTER_INNER` | `Blocking` | `Blocking{...}` |  |
| `MATRIX_INNER_OUTER` | `Blocking` | `Blocking{...}` |  |
| `MATRIX_INNER_INNER` | `Blocking` | `Blocking{...}` |  |
| `MATRIX_SPLIT_OUTER_OUTER` | `Blocking` | `Blocking{...}` |  |
| `MATRIX_SPLIT_OUTER_INNER` | `Blocking` | `Blocking{...}` |  |
| `MATRIX_SPLIT_INNER_OUTER` | `Blocking` | `Blocking{...}` |  |
| `MATRIX_SPLIT_INNER_INNER` | `Blocking` | `Blocking{...}` |  |
| `RUN` | `u32` | `4` | places an invocation of the untiled sweep settles |
| `FILL` | `u32` | `0` | alpha everywhere |
| `COPY` | `u32` | `1` | identity |
| `ADD` | `u32` | `2` | addition |
| `SUB` | `u32` | `3` | subtraction |
| `MUL` | `u32` | `4` | multiplication |
| `DIV` | `u32` | `5` | division |
| `RELU` | `u32` | `6` | rectification |
| `STEP` | `u32` | `7` | one where positive |
| `SIGMOID` | `u32` | `8` | logistic activation |
| `TANH` | `u32` | `9` | hyperbolic tangent |
| `EXP` | `u32` | `10` | natural exponential |
| `LOG` | `u32` | `11` | natural logarithm |
| `SQRT` | `u32` | `12` | square root |
| `PRODUCT` | `u32` | `13` | contraction over the inner axis |
| `SUM` | `u32` | `14` | sum over the inner axis |
| `MAXIMUM` | `u32` | `15` | maximum over the inner axis, propagating NaN |
| `GATHER` | `u32` | `16` | indexed rows |
| `SCATTER` | `u32` | `17` | segmented row sums |
| `WEIGHT` | `u32` | `18` | product with a zero mask suppressing the first input |
| `SILU` | `u32` | `19` | sigmoid linear unit |
| `GELU` | `u32` | `20` | tanh GELU |
| `ERF` | `u32` | `21` | error function |
| `GELU_ERF` | `u32` | `22` | Gaussian GELU |
| `SILU_GRAD` | `u32` | `23` | silu backward |
| `GELU_GRAD` | `u32` | `24` | gelu backward |
| `ERF_GRAD` | `u32` | `25` | erf backward |
| `GELU_ERF_GRAD` | `u32` | `26` | gelu_erf backward |
| `RMS` | `u32` | `27` | root mean square normalization with gain |
| `LAYER` | `u32` | `28` | centered layer normalization with gain |
| `ENTROPY` | `u32` | `29` | sparse negative log likelihood from logits |
| `ENTROPY_GRAD` | `u32` | `30` | softmax minus the target indicator |
| `ADAPTIVE` | `u32` | `31` | normalized optimizer direction |
| `Q4` | `u32` | `32` | product with packed four-bit weights |
| `Q8` | `u32` | `33` | product with packed eight-bit weights |
| `CONVOLVE` | `u32` | `34` | sweep of filters over a source, see Sweep |
| `AFFINE` | `u32` | `35` | scale and shift, both read from the second input |
| `SOFTMAX` | `u32` | `36` | probabilities of a row of scores |
| `SOFTMAX_GRAD` | `u32` | `37` | gradient of the scores from the probabilities and their gradient |
| `POOL_MAX` | `u32` | `38` | greatest pixel of every window, a sweep without weights |
| `POOL_MAX_GRAD` | `u32` | `39` | gradient of the image from that of its greatest pixels |
| `TOTAL` | `u32` | `40` | sum over the inner axis with a term of the second input |
| `Q4_MIN` | `u32` | `41` | product with packed asymmetric four-bit weights (scale and min) |
| `ROTATE` | `u32` | `42` | paired rotary turn of each element and its partner a step away |
| `SDPA` | `u32` | `43` | fused scaled dot-product attention |
| `DROPOUT` | `u32` | `44` | deterministic Philox4x32-10 dropout mask over logical row-major coordinates |
| `ARGMAX` | `u32` | `45` | greatest value and lowest index along the inner axis |
| `TOPK` | `u32` | `46` | k greatest values and indices along the inner axis |
| `SDPA_PLAIN` | `u32` | `0` | forward specialization 1 and backward shader module order |
| `SDPA_ADDITIVE` | `u32` | `1` | additive score bias |
| `SDPA_PACKED` | `u32` | `2` | causal attention within each document |
| `SDPA_Q` | `u32` | `0` | query binding in Sdpa.types |
| `SDPA_K` | `u32` | `1` | key binding in Sdpa.types |
| `SDPA_V` | `u32` | `2` | value binding in Sdpa.types |
| `SDPA_Y` | `u32` | `3` | output binding in Sdpa.types |
| `SDPA_BIAS` | `u32` | `4` | bias binding in Sdpa.types |
| `SDPA_CAUSAL` | `u32` | `2` | rows grow monotonically visible within keys |
| `SDPA_SAVE_LSE` | `u32` | `4` | write per-row natural log-sum-exp to lse |
| `SDPA_BIASED` | `u32` | `8` | add broadcastable attention bias to scores |
| `SDPA_GRAD_Q` | `u32` | `0` | query binding in SdpaGrad.types0 |
| `SDPA_GRAD_K` | `u32` | `1` | key binding in SdpaGrad.types0 |
| `SDPA_GRAD_V` | `u32` | `2` | value binding in SdpaGrad.types0 |
| `SDPA_GRAD_DY` | `u32` | `3` | output gradient binding in SdpaGrad.types0 |
| `SDPA_GRAD_Y` | `u32` | `4` | forward output binding in SdpaGrad.types0 |
| `SDPA_GRAD_LSE` | `u32` | `5` | forward lse binding in SdpaGrad.types0 |
| `SDPA_GRAD_DQ` | `u32` | `6` | dQ destination binding in SdpaGrad.types0 |
| `SDPA_GRAD_DK` | `u32` | `7` | dK destination binding in SdpaGrad.types0 |
| `SDPA_GRAD_DV` | `u32` | `8` | dV destination binding in SdpaGrad.types1 |
| `SDPA_GRAD_BIAS` | `u32` | `9` | bias binding in SdpaGrad.types1 |
| `SDPA_GRAD_CAUSAL` | `u32` | `2` | rows grow monotonically visible within keys |
| `SDPA_GRAD_DO_DQ` | `u32` | `4` | write dQ |
| `SDPA_GRAD_DO_DK` | `u32` | `8` | write dK |
| `SDPA_GRAD_DO_DV` | `u32` | `16` | write dV |
| `SDPA_GRAD_SPLIT_GQA` | `u32` | `32` | write per-query-head f32 partials for GQA reduce_dkv |
| `SDPA_GRAD_BIASED` | `u32` | `64` | add broadcastable attention bias to scores |
| `ELEMENT` | `u32` | `0` | one invocation per output element |
| `GROUPED` | `u32` | `1` | one workgroup per output and inner chunk |
| `ROW` | `u32` | `2` | one workgroup per dense row |
| `PAIR` | `u32` | `3` | one invocation per two neighbouring outputs |
| `LOT` | `u32` | `8` | consecutive elements the vector kernels read together, whole vectors in every precision |
| `SINGLE` | `u32` | `0` | binary32 storage |
| `INT32` | `u32` | `1` | two's complement 32-bit storage |
| `HALF` | `u32` | `2` | binary16 storage, two elements per word with the first in the low half |
| `BFLOAT` | `u32` | `3` | upper half of a binary32, packed like half |
| `MIXED` | `u32` | `4` | inputs of a kernel that differ in storage, or share 16-bit words with the output |
| `INT8` | `u32` | `5` | native signed byte storage |
| `UINT8` | `u32` | `6` | native unsigned byte storage |
| `A` | `u32` | `0` | first input binding |
| `B` | `u32` | `1` | second input binding |
| `Y` | `u32` | `2` | output binding |
| `BIAS` | `u32` | `3` | bias, which the second set binds |
| `TYPE_WIDTH` | `u32` | `4` | bits per binding in types, at binding times width |
| `TYPE_MASK` | `u32` | `0x7` | storage code within a binding's bits |
| `ALIASED` | `u32` | `0x8` | an input shares the output buffer, so its 16-bit words are read atomically |
| `REAL` | `u32` | `0` | binary32 arithmetic, converting on load and store |
| `INTEGER` | `u32` | `1` | exact two's complement arithmetic over int32 operands |
| `PAGE` | `u32` | `16` | positions in a block of the paged attention, those of a batch in SMLL |
| `PAGE_HEADS` | `u32` | `4` | most query heads that share the keys and values one workgroup reads |
| `PAGE_DEPTH` | `u32` | `256` | most elements of a head in the paged attention |
| `PART_HEAD` | `u32` | `2` | words before the values of a partial result, its highest score and its sum of weights |

## Types

### Blocking

```mach
pub rec Blocking {
    m:    u32;
    n:    u32;
    k:    u32;
    rows: u32;
    cols: u32;
    deep: u32;
    bias: u32;
}
```

blocking of a tiled kernel, specialized per pipeline as constants numbered in field order.
rows divide m and cols divide n, with m / rows * n / cols equal to THREADS, and each field at most its maximum

| Field | Type | |
| :--- | :--- | :--- |
| `m` | `u32` | output rows per workgroup |
| `n` | `u32` | output columns per workgroup |
| `k` | `u32` | inner elements staged per step |
| `rows` | `u32` | output rows per invocation |
| `cols` | `u32` | output columns per invocation |
| `deep` | `u32` | whether neighbouring invocations of a sweep stage neighbouring contracted elements of the source, and not places |
| `bias` | `u32` | whether the kernel adds a bias, which every blocking leaves to the pipeline built from it |

### Shape

```mach
pub rec Shape {
    op:     u32;
    mode:   u32;
    types:  u32;
    number: u32;
    inner:  u32;
    d0:     u32;
    d1:     u32;
    d2:     u32;
    d3:     u32;
    chunk:  u32;
    chunks: u32;
    alpha:  u32;
    beta:   u32;
    a:      u32;
    a0:     u32;
    a1:     u32;
    a2:     u32;
    a3:     u32;
    astep:  u32;
    b:      u32;
    b0:     u32;
    b1:     u32;
    b2:     u32;
    b3:     u32;
    bstep:  u32;
    y:      u32;
    y0:     u32;
    y1:     u32;
    y2:     u32;
    y3:     u32;
    ystep:  u32;
    bias:   u32;
}
```

push constants in physical elements, mirroring the backend command

| Field | Type | |
| :--- | :--- | :--- |
| `op` | `u32` | operation code |
| `mode` | `u32` | invocation layout of the general kernel, or rotation direction for rotate (0 forward, 1 inverse) |
| `types` | `u32` | storage code of each operand at its shift |
| `number` | `u32` | arithmetic, real or integer |
| `inner` | `u32` | contraction, reduction or plan length |
| `d0` | `u32` | outermost extent |
| `d1` | `u32` | second extent |
| `d2` | `u32` | third extent, product rows |
| `d3` | `u32` | innermost extent, product columns |
| `chunk` | `u32` | inner elements per workgroup in grouped mode, epsilon bits in row mode, invocations per output in the vector kernels, or per lot of outputs in their columns entry, bits of the scale of a softmax, inner elements that whole cooperative matrices cover |
| `chunks` | `u32` | workgroups per output in grouped mode, elements the first row of each matrix sees in a softmax |
| `alpha` | `u32` | bits of the result scale or fill value, binary32 for real and two's complement for integer arithmetic |
| `beta` | `u32` | bits of the previous output scale, encoded like alpha |
| `a` | `u32` | first input offset |
| `a0` | `u32` | first input stride along d0 |
| `a1` | `u32` | first input stride along d1 |
| `a2` | `u32` | first input stride along d2 |
| `a3` | `u32` | first input stride along d3 |
| `astep` | `u32` | first input stride along the inner axis, or pair-half stride for rotate |
| `b` | `u32` | second input offset |
| `b0` | `u32` | second input stride along d0 |
| `b1` | `u32` | second input stride along d1 |
| `b2` | `u32` | second input stride along d2 |
| `b3` | `u32` | second input stride along d3 |
| `bstep` | `u32` | second input stride along the inner axis, from a scale to its shift, or pair-half stride for rotate |
| `y` | `u32` | output offset |
| `y0` | `u32` | output stride along d0 |
| `y1` | `u32` | output stride along d1 |
| `y2` | `u32` | output stride along d2 |
| `y3` | `u32` | output stride along d3 |
| `ystep` | `u32` | output stride per inner chunk, or per row for scatter, or strips of a softmax row per workgroup that shares it, or distance of neighbouring terms of a bias, or rows of a cooperative matrix of sums, or pair-half stride for rotate |
| `bias` | `u32` | offset of the bias, or columns of a cooperative matrix of sums |

### Axis

```mach
pub rec Axis {
    places: u32;
    taps:   u32;
    extent: u32;
    lead:   i32;
    step:   i32;
    hop:    i32;
    phases: u32;
    pitch:  u32;
    every:  u32;
    skip:   u32;
    reach:  u32;
    source: u32;
    filter: u32;
    target: u32;
    across: u32;
    spare:  u32;
}
```

one spatial axis of a sweep, along which taps meet a source at regular distances

target positions that are phases apart meet the same taps, so they form one phase of places. place p of phase q writes
target position q + p * phases - skip, when it is below reach. of the taps, phase q meets the first v below every with
(q - v * pitch) divisible by phases and each one every further on. tap t of those reads source position
lead + (q - v * pitch) / phases + p * step + t * hop, or zero outside the extent

pixels may instead be read for by window, where there are fewer of those than taps. the two then change places, so that
windows are what an axis calls taps and a position is one within the window, and the tap decides the source element

| Field | Type | |
| :--- | :--- | :--- |
| `places` | `u32` | target positions in each phase, some outside the target |
| `taps` | `u32` | filter positions |
| `extent` | `u32` | source positions |
| `lead` | `i32` | source position of the first place and tap |
| `step` | `i32` | source positions between neighbouring places |
| `hop` | `i32` | source positions between neighbouring taps a phase meets |
| `phases` | `u32` | target positions between neighbouring places |
| `pitch` | `u32` | distance of neighbouring taps, in units of a phase |
| `every` | `u32` | filter positions between neighbouring taps a phase meets |
| `skip` | `u32` | target positions before the first one |
| `reach` | `u32` | target positions |
| `source` | `u32` | source elements between neighbouring positions |
| `filter` | `u32` | filter elements between neighbouring positions |
| `target` | `u32` | target elements between neighbouring positions |
| `across` | `u32` | source elements between neighbouring taps, for pixels read for by window, and source is zero then |
| `spare` | `u32` | unused, as a uniform block places records at multiples of 16 bytes |

### Walk

```mach
pub rec Walk {
    offset: u32;
    group:  u32;
    free:   u32;
    deep:   u32;
}
```

strides of one operand of a sweep besides those along its axes, in elements

| Field | Type | |
| :--- | :--- | :--- |
| `offset` | `u32` | first element |
| `group` | `u32` | between groups |
| `free` | `u32` | between maps of the filters and target, or planes of the source |
| `deep` | `u32` | between contracted channels, or planes of the target |

### Sweep

```mach
pub rec Sweep {
    y:      Axis;
    x:      Axis;
    source: Walk;
    filter: Walk;
    target: Walk;
    groups: u32;
    maps:   u32;
    planes: u32;
    depth:  u32;
    origin: u32;
    chunk:  u32;
    chunks: u32;
    part:   u32;
    first:  u32;
    woven:  u32;
}
```

a convolution or pooling command as filters swept over a source, whichever of its operands it writes

in each group, map m of the target at plane f and a place sums filter m times source plane f over depth and taps

| Field | Type | |
| :--- | :--- | :--- |
| `y` | `Axis` | rows |
| `x` | `Axis` | columns |
| `source` | `Walk` | first input |
| `filter` | `Walk` | second input. windows have no weights, so there it walks the operand that lies like the target, with its planes in free |
| `target` | `Walk` | output |
| `groups` | `u32` | separate groups |
| `maps` | `u32` | filters in each group |
| `planes` | `u32` | source planes that every filter visits |
| `depth` | `u32` | channels contracted besides the taps |
| `origin` | `u32` | contracted elements before the first chunk |
| `chunk` | `u32` | contracted elements per workgroup |
| `chunks` | `u32` | workgroups that share the contraction of an output |
| `part` | `u32` | target elements between the partial sums of neighbouring chunks |
| `first` | `u32` | workgroup this dispatch starts from |
| `woven` | `u32` | whether neighbouring invocations of an untiled kernel take neighbouring groups instead of places, for channels last |

### Adam

```mach
pub rec Adam {
    d0:           u32;
    d1:           u32;
    d2:           u32;
    d3:           u32;
    y:            u32;
    y0:           u32;
    y1:           u32;
    y2:           u32;
    y3:           u32;
    m:            u32;
    m0:           u32;
    m1:           u32;
    m2:           u32;
    m3:           u32;
    v:            u32;
    v0:           u32;
    v1:           u32;
    v2:           u32;
    v3:           u32;
    g:            u32;
    g0:           u32;
    g1:           u32;
    g2:           u32;
    g3:           u32;
    flag:         u32;
    grad:         u32;
    check:        u32;
    limit:        u32;
    scale:        f32;
    penalty:      f32;
    keep:         f32;
    beta1:        f32;
    one_minus_b1: f32;
    beta2:        f32;
    one_minus_b2: f32;
    step:         f32;
    epsilon:      f32;
}
```

uniform block of a fused Adam/AdamW update or overflow check

| Field | Type | |
| :--- | :--- | :--- |
| `d0` | `u32` | outermost extent |
| `d1` | `u32` | second extent |
| `d2` | `u32` | third extent |
| `d3` | `u32` | innermost extent |
| `y` | `u32` | parameter offset |
| `y0` | `u32` | parameter stride along d0 |
| `y1` | `u32` | parameter stride along d1 |
| `y2` | `u32` | parameter stride along d2 |
| `y3` | `u32` | parameter stride along d3 |
| `m` | `u32` | first moment offset |
| `m0` | `u32` | first moment stride along d0 |
| `m1` | `u32` | first moment stride along d1 |
| `m2` | `u32` | first moment stride along d2 |
| `m3` | `u32` | first moment stride along d3 |
| `v` | `u32` | second moment offset |
| `v0` | `u32` | second moment stride along d0 |
| `v1` | `u32` | second moment stride along d1 |
| `v2` | `u32` | second moment stride along d2 |
| `v3` | `u32` | second moment stride along d3 |
| `g` | `u32` | gradient offset |
| `g0` | `u32` | gradient stride along d0 |
| `g1` | `u32` | gradient stride along d1 |
| `g2` | `u32` | gradient stride along d2 |
| `g3` | `u32` | gradient stride along d3 |
| `flag` | `u32` | sticky overflow flag offset |
| `grad` | `u32` | gradient storage code |
| `check` | `u32` | nonzero when checking overflow into flag instead of updating state |
| `limit` | `u32` | exclusive IEEE-754 ties-to-even overflow ceiling for the checked precision, as binary32 bits |
| `scale` | `f32` | factor applied to the incoming gradient |
| `penalty` | `f32` | L2 weight decay added into the effective gradient |
| `keep` | `f32` | multiplicative shrinkage kept on the parameter before the update |
| `beta1` | `f32` | first moment decay |
| `one_minus_b1` | `f32` | one minus beta1, computed in f64 before narrowing |
| `beta2` | `f32` | second moment decay |
| `one_minus_b2` | `f32` | one minus beta2, computed in f64 before narrowing |
| `step` | `f32` | bias-corrected step size subtracted from the parameter |
| `epsilon` | `f32` | bias-corrected stabilizer added to the root of the second moment |

### Attend

```mach
pub rec Attend {
    batch:        u32;
    heads:        u32;
    shared:       u32;
    depth:        u32;
    max_blocks:   u32;
    splits:       u32;
    q_offset:     u32;
    k_offset:     u32;
    v_offset:     u32;
    table_offset: u32;
    len_offset:   u32;
    out_offset:   u32;
    scale:        f32;
    q_code:       u32;
    kv_code:      u32;
    g_tile:       u32;
}
```

one paged attention of a row for each sequence, over keys and values that lie in blocks

| Field | Type | |
| :--- | :--- | :--- |
| `batch` | `u32` | number of sequences |
| `heads` | `u32` | query heads |
| `shared` | `u32` | key and value heads |
| `depth` | `u32` | elements of a head, even |
| `max_blocks` | `u32` | blocks a sequence has in the table |
| `splits` | `u32` | parts the blocks of a sequence are divided into, one for a result without combine |
| `q_offset` | `u32` | offset of the queries |
| `k_offset` | `u32` | offset of the keys |
| `v_offset` | `u32` | offset of the values |
| `table_offset` | `u32` | offset of the block table |
| `len_offset` | `u32` | offset of the positions of each sequence |
| `out_offset` | `u32` | offset of the result, or of the partial results when there are several parts |
| `scale` | `f32` | factor applied to the queries |
| `q_code` | `u32` | storage code of the queries and the result |
| `kv_code` | `u32` | storage code of the keys and values |
| `g_tile` | `u32` | most query heads of a workgroup |

### Combine

```mach
pub rec Combine {
    batch:      u32;
    heads:      u32;
    depth:      u32;
    splits:     u32;
    out_offset: u32;
    out_code:   u32;
}
```

the partial results of a paged attention summed to its result

| Field | Type | |
| :--- | :--- | :--- |
| `batch` | `u32` | number of sequences |
| `heads` | `u32` | query heads |
| `depth` | `u32` | elements of a head, even |
| `splits` | `u32` | partial results of each head |
| `out_offset` | `u32` | offset of the result |
| `out_code` | `u32` | storage code of the result |

### Sdpa

```mach
pub rec Sdpa {
    d0:         u32;
    d1:         u32;
    d2:         u32;
    d3:         u32;
    inner:      u32;
    depth:      u32;
    visible:    u32;
    group:      u32;
    types:      u32;
    flags:      u32;
    scale:      f32;
    scale_log2: f32;
    alpha:      f32;
    beta:       f32;
    q:          u32;
    q0:         u32;
    q1:         u32;
    q2:         u32;
    q3:         u32;
    k:          u32;
    k0:         u32;
    k1:         u32;
    k2:         u32;
    k3:         u32;
    v:          u32;
    v0:         u32;
    v1:         u32;
    v2:         u32;
    v3:         u32;
    y:          u32;
    y0:         u32;
    y1:         u32;
    y2:         u32;
    y3:         u32;
    lse:        u32;
    lse0:       u32;
    lse1:       u32;
    lse2:       u32;
    splits:     u32;
    g_tile:     u32;
    bias:       u32;
    bias0:      u32;
    bias1:      u32;
    bias2:      u32;
    bias3:      u32;
}
```

uniform block of fused forward scaled dot-product attention over 4-D strided tensors

| Field | Type | |
| :--- | :--- | :--- |
| `d0` | `u32` | batch count |
| `d1` | `u32` | query head count |
| `d2` | `u32` | query row count |
| `d3` | `u32` | value depth |
| `inner` | `u32` | key count |
| `depth` | `u32` | query and key depth |
| `visible` | `u32` | visible keys for query row zero |
| `group` | `u32` | query heads per key/value head |
| `types` | `u32` | storage code (plus ALIASED bit) of each operand at its slot shift |
| `flags` | `u32` | option bitmask (SDPA_CAUSAL, SDPA_SAVE_LSE, SDPA_BIASED) |
| `scale` | `f32` | softmax score scale factor |
| `scale_log2` | `f32` | scale divided by ln(2) for exp2 evaluation |
| `alpha` | `f32` | output multiplier |
| `beta` | `f32` | prior output multiplier |
| `q` | `u32` | query offset |
| `q0` | `u32` | query batch stride |
| `q1` | `u32` | query head stride |
| `q2` | `u32` | query row stride |
| `q3` | `u32` | query depth stride |
| `k` | `u32` | key offset |
| `k0` | `u32` | key batch stride |
| `k1` | `u32` | key head stride |
| `k2` | `u32` | key row stride |
| `k3` | `u32` | key depth stride |
| `v` | `u32` | value offset |
| `v0` | `u32` | value batch stride |
| `v1` | `u32` | value head stride |
| `v2` | `u32` | value row stride |
| `v3` | `u32` | value depth stride |
| `y` | `u32` | output offset |
| `y0` | `u32` | output batch stride |
| `y1` | `u32` | output head stride |
| `y2` | `u32` | output row stride |
| `y3` | `u32` | output depth stride |
| `lse` | `u32` | optional log-sum-exp offset |
| `lse0` | `u32` | lse batch stride |
| `lse1` | `u32` | lse head stride |
| `lse2` | `u32` | lse row stride |
| `splits` | `u32` | split-K partitions for short-query decode (1 when direct) |
| `g_tile` | `u32` | query heads grouped per decode workgroup |
| `bias` | `u32` | offset of additive bias or packed int32 document starts |
| `bias0` | `u32` | mask batch stride |
| `bias1` | `u32` | mask query head stride |
| `bias2` | `u32` | mask row stride, one for packed starts |
| `bias3` | `u32` | mask key stride, zero for packed starts |

### SdpaGrad

```mach
pub rec SdpaGrad {
    d0:      u32;
    d1:      u32;
    d2:      u32;
    d3:      u32;
    inner:   u32;
    depth:   u32;
    visible: u32;
    group:   u32;
    types0:  u32;
    types1:  u32;
    flags:   u32;
    pad0:    u32;
    scale:   f32;
    alpha:   f32;
    beta:    f32;
    pad1:    f32;
    q:       u32;
    q0:      u32;
    q1:      u32;
    q2:      u32;
    k:       u32;
    k0:      u32;
    k1:      u32;
    k2:      u32;
    k3:      u32;
    v:       u32;
    v0:      u32;
    v1:      u32;
    v2:      u32;
    dy:      u32;
    dy0:     u32;
    dy1:     u32;
    dy2:     u32;
    y:       u32;
    y0:      u32;
    y1:      u32;
    y2:      u32;
    lse:     u32;
    lse0:    u32;
    lse1:    u32;
    lse2:    u32;
    dq:      u32;
    dq0:     u32;
    dq1:     u32;
    dq2:     u32;
    dk:      u32;
    dk0:     u32;
    dk1:     u32;
    dk2:     u32;
    dv:      u32;
    dv0:     u32;
    dv1:     u32;
    dv2:     u32;
    bias:    u32;
    bias0:   u32;
    bias1:   u32;
    bias2:   u32;
    bias3:   u32;
}
```

uniform block of fused backward scaled dot-product attention over 4-D strided tensors

| Field | Type | |
| :--- | :--- | :--- |
| `d0` | `u32` | batch count |
| `d1` | `u32` | query head count |
| `d2` | `u32` | query row count |
| `d3` | `u32` | value depth |
| `inner` | `u32` | key count |
| `depth` | `u32` | query and key depth |
| `visible` | `u32` | visible keys for query row zero |
| `group` | `u32` | query heads per key/value head |
| `types0` | `u32` | storage code of slots 0..7 at slot * TYPE_WIDTH |
| `types1` | `u32` | storage code of slot 8 (dV) at shift 0 and slot 9 (bias) at shift TYPE_WIDTH |
| `flags` | `u32` | option bitmask (SDPA_GRAD_CAUSAL, SDPA_GRAD_DO_DQ/DK/DV, SDPA_GRAD_SPLIT_GQA, SDPA_GRAD_BIASED) |
| `pad0` | `u32` | explicit 4-byte padding |
| `scale` | `f32` | softmax score scale factor |
| `alpha` | `f32` | output multiplier |
| `beta` | `f32` | prior output multiplier |
| `pad1` | `f32` | explicit 4-byte padding |
| `q` | `u32` | query offset (followed by batch/head/row strides for q, k, v, dy, y, lse, dq, dk, dv, and bias) |
| `bias` | `u32` | offset of additive bias or packed int32 document starts, with the same strides as Sdpa |

