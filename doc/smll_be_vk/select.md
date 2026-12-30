[smll_be_vk](README.md) / **select**

# smll_be_vk.select

rowwise argmax and top-k selection with one workgroup of 256 invocations per row or split part

uses strictly Vulkan 1.1 core features (no optional extensions): defines its own bindings so binding 1 stays writable
for indices without pulling operand's readonly right buffer, order_key places all NaN bit patterns equal at the lowest
key (last in descending argmax/topk selection) and maps -0.0 and +0.0 equally, and pair_before breaks all ties (equal
values, signed zeros, and NaNs) by lower index. Ignores s.alpha and s.beta. Preserves original value bits in single
outputs except on the unaliased half fast path where operand.raise (OpFSub - 0.0) may quiet or canonicalize half
signaling NaN payloads; for matching 16-bit outputs (half -> half, bfloat -> bfloat), preserves -0.0, +0.0,
subnormals, and +-inf while operand.half and operand.bfloat quiet signaling NaNs.

Source: [`src/select.mach`](../../src/select.mach)

