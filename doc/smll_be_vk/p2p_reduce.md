[smll_be_vk](README.md) / **p2p_reduce**

# smll_be_vk.p2p_reduce

pure Vulkan 1.1 compute shader for peer-to-peer collective reductions

executes in three phases (init for rank 0, fold for ranks 1..world-1, finish
writing packed output) with zero Float64, Int64, or Float16 SPIR-V extensions.
single sum/mean uses software IEEE-754 binary64 (lo, hi) words, int32
sum/mean uses software signed 64-bit (lo, hi) words with one-shot clamping on
sum and sign-magnitude truncation toward zero on mean, and half/bfloat use
exact bit-level widening, f32 accumulation, and RNE packing with race-free
two-element word writes in finish

Source: [`src/p2p_reduce.mach`](../../src/p2p_reduce.mach)

