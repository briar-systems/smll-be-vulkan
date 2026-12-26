[smll_be_vk](README.md) / **rotate**

# smll_be_vk.rotate

paired rotary turn (RoPE) with one invocation per pair, or two neighbouring pairs per invocation for aligned 16-bit outputs

each pair reads both inputs and both rotation terms before storing either output so in-place turns are safe; paired mode
requires unaliased, even-aligned half or bfloat outputs with y3 == 1 and ystep >= d3 and writes whole words with store_pair

Source: [`src/rotate.mach`](../../src/rotate.mach)

