[smll_be_vk](README.md) / **quant**

# smll_be_vk.quant

tiled products with packed four-bit (symmetric or scale+min) and eight-bit weights

each K step processes one full quantization block of P.GROUP (32) weights in sub-slabs of SLAB_K (8) using small
shared memory panels (8 KB total). each workgroup computes BM x BN outputs with TM x TN register blocking per thread;
activations are loaded with vectorized u32x4 loads when aligned and weights are decoded straight from packed words into
shared memory, shared across the BM activation rows. when split == 0 outputs settle directly to y; when split != 0
unpadded f32 partial sums go to scratch for settle.mach to reduce across K splits

Source: [`src/quant.mach`](../../src/quant.mach)

