# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Each release groups its entries under `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed` and `Security`, and marks a breaking change inside the entry.

## [Unreleased]

### Added

- Convolutions run in kernels of their own instead of through a matrix of patches, for the output, the image and the filters, in every real precision and in any mix of them ([#7](https://github.com/briar-systems/smll-be-vulkan/issues/7)). This needs SMLL at or after [44ba168](https://github.com/briar-systems/smll/commit/44ba1683a763a75fe3ec7679b54d1887f4ebdcf3).

### Changed

- A pipeline is built when a command first needs it. Opening a device is quicker, and the first use of each kernel takes longer where the driver has no cached build of it.

## [0.1.1] - 2026-12-22

Makes text generation with dense weights faster. It works with SMLL 0.1.0.

### Changed

- Products of one row or one column with `single`, `half` and `bfloat` weights read whole vectors of elements, as packed weights already did in part. On an RTX 2080 SUPER one row through 8192 by 2048 `bfloat` weights takes a fifth of the time it did ([#9](https://github.com/briar-systems/smll-be-vulkan/issues/9)).
- Products of packed weights read `half` and `bfloat` activations as whole vectors, which was only done for `single`.
- The shaders of tiled products and of one-row products are modules of their own, so their workgroup memory no longer limits how many workgroups the other kernels run at once.
- Mach 8.20.3 or newer in the 8 series is required, because earlier compilers can use wrong values in optimized x86-64 builds ([mirl#1456](https://github.com/briar-systems/mirl/issues/1456)).

## [0.1.0] - 2026-12-21

The first release, for [SMLL 0.1.0](https://github.com/briar-systems/smll/releases/tag/v0.1.0). It needs Mach 8.20.2 or newer in the 8 series, as SMLL does.

### Added

- A Vulkan 1.1 device for SMLL that needs no optional device feature and runs every command SMLL records, for training and inference.
- Tensors in binary32, binary16, bfloat16 and 32-bit integers.
- Products with INT8 and INT4 weights, for inference.
- Uploads, commands and downloads recorded into a ring of frames, so a training step queues without waiting for the device until something is read back.
