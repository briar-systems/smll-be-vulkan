[smll_be_vk](README.md) / **thin**

# smll_be_vk.thin

convolutions with few filters for each source plane, one invocation for a map or four and a few places

nothing is staged, as few filters would share what is read; when by_tap is set, channels of a tap are summed first

Source: [`src/thin.mach`](../../src/thin.mach)

