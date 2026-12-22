[smll_be_vk](README.md) / **settle**

# smll_be_vk.settle

outputs of a product from the sums its cooperative matrices left in scratch, in single and padded to whole blocks

a pass of its own, because a shader's barriers do not order a matrix it stores with what other invocations load
(briar-systems/mirl#1476), and a barrier between commands does

Source: [`src/settle.mach`](../../src/settle.mach)

