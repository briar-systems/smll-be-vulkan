[smll_be_vk](README.md) / **norm**

# smll_be_vk.norm

row normalization (RMSNorm and LayerNorm) with one workgroup of 256 invocations per row

rows up to 4096 elements stay cached in four f32x4 registers per invocation so the input is read once, reduced with a
two-barrier radix-16 tree in shared memory (Vulkan 1.1, no optional features), and stored without atomic read-modify-
writes on aligned single and 16-bit outputs. longer rows fall back to a streaming pass over the same reduction

Source: [`src/norm.mach`](../../src/norm.mach)

