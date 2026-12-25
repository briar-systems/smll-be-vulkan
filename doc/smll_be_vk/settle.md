[smll_be_vk](README.md) / **settle**

# smll_be_vk.settle

reduce split-K partial sums left in scratch in single and store the outputs

each invocation sums s.chunks partial results from scratch for one output (or two adjacent outputs in pair mode),
applies alpha/beta and writes to the destination storage format

Source: [`src/settle.mach`](../../src/settle.mach)

