# 4.19 kernel for the Nubia Z17S (NX595J)

Source of the kernels shipped in our HyperOS 4 port for the NX595J.

**This is @Ropes' work.** It is based on their ELF-RC kernel, [android_kernel_sm8998_nubia_nx595j_4.19](https://github.com/ELF-RC/android_kernel_sm8998_nubia_nx595j_4.19), which is forked from [ederevx's msm8998 4.19 kernel](https://github.com/ederevx/android_kernel_qcom_msm8998-4-19). We add a few fixes on top. Please report problems with our builds to us, not to them.

## Branches and releases
| Branch | Kernel in the release zip | Release 12.18 |
|---|---|---|
| `nx595j` | `images/boot.img` | tag `v12.18` |
| `nx595j-ksu` | `extras/boot-kernelsu.img` | tag `v12.18-ksu` |
| `nx595j-dc` | `extras/boot-dcpower.img` (no battery fitted) | tag `v12.18-dc` |
| `nx595j-ksu-dc` | `extras/boot-dcpower-kernelsu.img` | tag `v12.18-ksu-dc` |
| `ropes-main` | Not shipped: @Ropes' version that ours starts from | |

See our changes with `git log ropes-main..nx595j`.

## What we changed
- Report kernel 5.10 to HyperOS's network loader, which refuses older versions
- Synaptics touch: double-tap to wake, touch reset after the panel powers on, edge mistouch zones, inverted sysfs checks
- Fix a CFI panic in `xt_HARDIDLETIMER`
- `-dc` branches: run from direct power with no battery
- `-ksu` branches: hooks for [xxKSU](https://github.com/Najip/xxKSU)

## Build
Clang r536225 from AOSP, plus GNU binutils for aarch64 and arm:

```
A="O=out ARCH=arm64 LLVM=1 LLVM_IAS=1 CC=clang CROSS_COMPILE=aarch64-linux-gnu- CROSS_COMPILE_ARM32=arm-linux-gnueabi- LOCALVERSION=-nx595j"
make $A vendor/nx595j_defconfig
make -j$(nproc) $A Image.gz-dtb
```

For the `-ksu` branches, first check out xxKSU commit `4e0e663a8e90b5cdae0f64887539827e4b1bdafa` into `KernelSU/`. Then, after the defconfig step:

```
scripts/config --file out/.config -e KSU -e KSU_TAMPER_SYSCALL_TABLE -e KSU_THRONE_TRACKER_ALWAYS_THREADED -e KSU_ENABLE_FULL_UID_CHECKS
A="$A KSU_EXPECTED_SIZE=0x363 KSU_EXPECTED_HASH=4359c171f32543394cbc23ef908c4bb94cad7c8087002ba164c8230948c21549"
make $A olddefconfig
make -j$(nproc) $A Image.gz-dtb
```

## License
GPL-2.0, like the Linux kernel. See `COPYING`.
