# smll-be-vulkan

The Vulkan backend for [SMLL](https://github.com/briar-systems/smll), the machine learning library for [Mach](https://github.com/briar-systems/mach). Add it to a project that should run on a GPU. SMLL alone runs on the CPU and does not depend on this package.

## Use it

In a project that already [depends on SMLL](https://github.com/briar-systems/smll/blob/main/doc/install.md):

```sh
mach dep add . smll_be_vk --git https://github.com/briar-systems/smll-be-vulkan
```

This also pins the Vulkan bindings and the shader library. The program links the system's Vulkan loader, which takes three changes to `mach.toml`:

1. Add `env = "gnu"` to `[target.linux-x86_64]` and `[target.linux-aarch64]`, which lets a Linux target link system libraries.
2. Add `link = ["vulkan-linux", "vulkan-windows", "vulkan-darwin"]` to your `[artifact.app]` table.
3. Copy the three `[link.vulkan-*]` tables from [the Vulkan demo's manifest](https://github.com/briar-systems/smll/blob/main/demo/vulkan/mach.toml).

[The demo's source](https://github.com/briar-systems/smll/blob/main/demo/vulkan/src/main.mach) shows the `vkGetInstanceProcAddr` declaration and how to open a device. SMLL's [device guide](https://github.com/briar-systems/smll/blob/main/doc/devices.md) covers placing tapes and models on it. On Linux a program that links system libraries starts no CPU worker threads until it installs a host-thread backend, as that guide explains.

SMLL's demos use this backend for chat, training, images and speech.

## What it does

The backend requires Vulkan 1.1 and no optional device feature. It uses cooperative matrices where a device has them. It stores `single`, `half`, `bfloat` and `int32` tensors, and no `double`, `int8` or `uint8`. Commands whose operands are all `int32` compute in exact 32-bit integers, and the 16-bit precisions pack two elements per word and compute in `single`. One device runs one command stream at a time.

Tensors live in device-local memory, or in mapped memory on devices that share it with the host. Commands, zero fills and uploads are recorded into a ring of frames, each with its own command buffer, descriptor pool, staging range and fence, so a training step queues without host round trips until something is read back. Each frame tracks the buffers it has read and written and places a barrier only where a command depends on an earlier one. Buffers are bound to regions of shared 64 MiB memory blocks, so allocating a tensor rarely reaches the driver, and emptied blocks are kept up to a fixed budget.

Elementwise operations, gathers and scatters use one invocation per output. A scale and shift of an image, as in batch normalization by running statistics, has an entry point of its own that reads and writes the image once. Row normalization (`RMSNorm` and `LayerNorm`) runs in a dedicated kernel (`src/norm.mach`) with 256 invocations per row and a two-barrier radix-16 shared-memory reduction: rows up to 4096 elements stay cached in four `f32x4` registers per invocation, read with vectorized loads, and write aligned `single` outputs in 128-bit stores and aligned 16-bit outputs as pairs without atomic read-modify-writes; longer rows fall back to streaming over the same reduction. Sparse cross-entropy processes one row per workgroup. So do the probabilities of a softmax and their gradient, which read the scores, their causal limit and any terms added to them once and leave no buffer in between. Where there are thousands of rows of up to 64 scores, or 32 in the gradient, an invocation takes a row by itself, and a row of more than 2048 is shared by several workgroups in two passes, which leave the peak and sum of each part in the scratch buffer. Affine LayerNorm first broadcasts the bias into the result, then the row kernel accumulates the scaled normalized values. Dense products run in a register-blocked kernel that keeps each invocation's outputs in registers and streams operand slabs through shared memory. Non-aliased row-major `single` products have dedicated double-buffered kernels (`128x128`, `64x128` and `64x64`) when the device exposes at least 25 KiB of compute shared memory (`maxComputeSharedMemorySize >= 25088`), falling back to the generic tiled product below that. Multi-row products with packed `q4`, `q4_min` or `q8` weights run in a dedicated tiled kernel (`src/quant.mach`) that fetches each 32-weight quantization block once per column with coalesced per-column lanes, decodes sub-slabs of eight contracted elements through shared memory while prefetching activations and the next block, selects 128x128, 64x64 or 16x64 tiles with split-K reduction via `settle.mach` when few tiles fill the device, and specializes separate entry points per tile shape. A product of one row or one column has no operand to share across a tile, so it runs in kernels that read a vector of elements at a time and split each output among a few invocations. They need both operands in real precisions, starts and strides in multiples of eight elements, and weights contiguous along the inner axis or along the outputs. Single-row packed weights run there too. Other products of that shape, reductions and long contractions use one workgroup per output with a shared-memory tree, and split very long inner axes into two passes through a device scratch buffer.

On a device with Vulkan 1.3 and `VK_KHR_cooperative_matrix`, dense products of two `half` operands with at least 65536 multiplications and 1024 outputs in each matrix run on its matrix units. So do those of two `bfloat` operands where the device also has `VK_KHR_shader_bfloat16`. They multiply in the precision of the operands and add in `single`. The kernel stages both operands through shared memory as packed `u32` pairs across multiple subgroups (needing no 16-bit shared-memory capability), swizzles tile order for L2 reuse, prefetches aligned slabs in registers, and settles the `f32` sums directly to the output with optional bias. When few tiles fill the device, it splits the contraction across workgroups, writes unpadded `f32` partial sums to scratch, and reduces them in `settle.mach`. The device lists the matrix sizes it multiplies, and the backend picks the advertised size with the largest multiply-accumulate volume per instruction (breaking ties by driver order) that has a module here: `16x16x16`, `16x8x16` and `8x8x16` in both `half` and `bfloat`. Every other product runs as described above, a product of `half` by `bfloat` among them, and so does every product on a device without the extensions, without a feature its shaders need or without a size that has a module.

A convolution, its image gradient and its filter gradient are all one sweep of filters over a source, which [the planner](src/sweep.mach) derives from the command. Non-aliased `single` 3x3 stride-1 pitch-1 forward convolutions with at least 32 input and output channels and 16 output tiles whose transformed buffers fit the scratch cap run through Winograd F(2x2, 3x3) (`src/winograd.mach`), using `{0, +1, -1, +0.5, -0.5}` coefficients and tiled products. With many filters a workgroup tiles filters and positions like a product and stages the image elements each tap meets, so no matrix of patches is stored. With few filters, as in depthwise layers, each invocation reads its elements directly. Neighbouring invocations take neighbouring positions, or neighbouring groups of an image with channels last, so together they read whole cache lines. Long contractions over few outputs are divided among workgroups through the scratch buffer, a frame is submitted after a bounded number of multiplications, and unit filters over large images run as products. A bias joins the sums in the pass that stores them, whether that is a sweep, a product or the pass that joins partial sums. Kernels that can take one are specialized with and without it, so a convolution without a bias pays nothing for the choice.

The maxima of windows and their gradient are sweeps too, whose filters are windows without weights. The gradient takes two passes. The first leaves the greatest value of every window and the share each of its ties receives in the scratch buffer. The second adds up, for every pixel, the shares of the windows it ties in, reading them by tap or by window, whichever are fewer. Long windows are divided among invocations like long contractions, and a gradient whose windows do not fit the scratch buffer runs as ranges of them, one after the other.

On devices that allow at least five storage buffers per stage (`maxPerStageDescriptorStorageBuffers >= 5`), Adam and AdamW updates and overflow checks run in a single fused kernel over `single` parameters and moments with `single`, `half` or `bfloat` gradients. Devices with only four storage buffers fall back to the separate operations.

A driver compiles the kernels once for each storage format, and again for a bias, when a command first needs them. To avoid recompiling them on later runs, a caller can pass cached bytes back through `Config` and `configured` and read the updated bytes out with `cache`; the backend does no file I/O of its own.

Callers can also compile custom Mach SPIR-V compute shaders through `Program` and `compile`, reusing the device's pipeline cache and attaching to the device until released with `release_kernel`. Embedded `[_]u8` bytecode must carry `#[align(4)]` so `Program.code` is 4-byte aligned, start with the SPIR-V magic `0x07230203`, and target Vulkan 1.1 with no optional device features to match how the device is opened. Bindings map to consecutive storage buffer descriptors in set 0, and parameters map to a single compute push-constant range at offset 0.

For batched decode with `smll.models.llama_batch`, `smll_be_vk.paged` provides an opt-in FlashDecoding paged-KV attention hook (`open`, `close`, and `decode`) backed by `src/paged_attention.mach`. It stays separate from `smll_be_vk.device` so callers that do not import it do not pay for it.

On queues that support timestamps, a caller can time GPU commands and staged transfers through SMLL's `profile_start`, `profile_label` and `profile_stop` hooks; nothing is recorded or read when profiling is off. Host-mapped copies on shared-memory devices and the zero fills of newly allocated buffers are not timed, so those fills appear as gaps between samples. A sample's start excludes barrier waits before a command begins, while its end waits for all earlier work to finish, so a short command overlapping a long one never ends before it, and some drivers, such as NVIDIA's, serialize overlapping work while timestamps are recorded. On small kernels of about 5 microseconds, profiling adds roughly 7 to 9 percent overhead.

Tiled products, products read a vector at a time, convolutions and the scale and shift compute in `f32` and permit a multiplication and the addition that follows to round once, as a fused operation. Their results can therefore differ from the CPU's in the last place, besides what a different order of the sum changes. They are equal where every product and partial sum is exact in `f32`. No other kernel permits it. How cooperative matrices round their sums is up to the device: some, such as a Radeon 8060S under RADV, are off by a few units in the last place of `f32` even where every product and partial sum is exact in `f32`, so a `half` output can hold a tiny subnormal value in place of zero.

## Work on it

```sh
mach dep pull .
mach build .
mach test .
```

- [Device implementation](src/device.mach) · [Paged decode hook](src/paged.mach) · [Cooperative matrices](src/cooperative.mach) · Shaders: [general](src/compute.mach), [normalization](src/norm.mach), [tiled products](src/tile.mach), [tiled quantized products](src/quant.mach), [products of one row](src/vector.mach), [products by cooperative matrices](src/matrix/block.mach) and [split-K reduction](src/settle.mach), [tiled convolutions](src/conv.mach), [Winograd convolutions](src/winograd.mach), [convolutions with few filters](src/thin.mach), [bias](src/bias.mach), [maxima of windows](src/pool.mach), [rows of probabilities](src/softmax.mach), [paged attention](src/paged_attention.mach), [Adam](src/adam.mach) · [Reference](doc/smll_be_vk/README.md)

The unit tests need no GPU. SMLL's [Vulkan demo](https://github.com/briar-systems/smll/tree/main/demo/vulkan) checks every mode, every precision, hazard ordering, gradients, host callbacks and a full AdamW training run against the CPU. To run it against a change here, set its `[dep.smll_be_vk]` to `path` with your checkout and run `mach dep pull`.

Edit API comments in `src/` and regenerate the reference with `mach doc .`. Contributions follow the [organization's guide](https://github.com/briar-systems/.github/blob/main/CONTRIBUTING.md).

## License

Released under the [MIT License](LICENSE).
