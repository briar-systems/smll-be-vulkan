[smll_be_vk](README.md) / **dropout**

# smll_be_vk.dropout

deterministic Philox4x32-10 dropout over logical row-major coordinates, single or packed 16-bit pairs

reads surviving inputs before storing so in-place views are safe; paired mode requires even-aligned half
or bfloat outputs with y3 == 1 and unshifted inputs and writes whole words with store_pair

Source: [`src/dropout.mach`](../../src/dropout.mach)

