[smll_be_vk](README.md) / **winograd**

# smll_be_vk.winograd

Winograd F(2x2, 3x3) transforms for 3x3 stride-1 pitch-1 convolutions

uses only {0, +1, -1, +0.5, -0.5} transform coefficients so exact integer inputs stay bit-exact in binary32.
filter and input write the 16 transformed matrices U and V into scratch; tile.mach multiplies them into M;
output transforms M back to the spatial output and adds any bias

Source: [`src/winograd.mach`](../../src/winograd.mach)

