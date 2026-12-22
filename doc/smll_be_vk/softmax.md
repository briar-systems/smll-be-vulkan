[smll_be_vk](README.md) / **softmax**

# smll_be_vk.softmax

rows of probabilities and their gradient

a row belongs to a workgroup, whose neighbouring invocations take neighbouring pairs of elements, placed so that a pair
fills a word of 16-bit storage. a strip of the row fits the registers of the workgroup, so a row of one strip is read
once. rows that fit one invocation belong to one each, and a long row is shared by several workgroups in two passes

Source: [`src/softmax.mach`](../../src/softmax.mach)

