[smll_be_vk](README.md) / **bias**

# smll_be_vk.bias

the bias of a convolution, one term for each channel it writes, which joins a sum just before a kernel stores it

it lies where other kernels read scratch, because a device may allow a pipeline no more than four storage buffers. a
kernel that writes partial sums takes none, and what joins them adds the bias

Source: [`src/bias.mach`](../../src/bias.mach)

| Functions | |
| :--- | :--- |
| [`biased`](#biased) | |
| [`term`](#term) | term of a channel, counting over groups |

---

## Functions

### biased

```mach
#[relax("float-contract")]
pub fun biased() u1
```

### term

```mach
#[relax("float-contract")]
pub fun term(channel: u32) f32
```

term of a channel, counting over groups

