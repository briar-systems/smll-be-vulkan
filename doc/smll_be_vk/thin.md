[smll_be_vk](README.md) / **thin**

# smll_be_vk.thin

convolutions with few filters for each source plane, one invocation for a map or four and a few places

nothing is staged, as few filters would share what is read. neighbouring invocations settle neighbouring places,
so together they read whole cache lines, and the places of one invocation are a turn apart

Source: [`src/thin.mach`](../../src/thin.mach)

