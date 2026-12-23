<div align="center">

# FloppyKernel — Exynos 1280 (`s5e8825`)
### SukiSU-Nova • SuSFS • Seccomp Filter Enabled

**`Linux 5.10`** • **`Root: SukiSU-Nova + SuSFS`** • **`Seccomp: Filter (Active)`** • **[`License: GPLv2`](COPYING)**

A custom build of **[FloppyKernel (`s5e8825`)](https://github.com/FlopKernel-Series/flop_s5e8825_kernel)** for Samsung Exynos 1280 devices, integrated with **SukiSU-Nova**, **SuSFS** inline hooks, and **Seccomp Filter (`SECCOMP_MODE_FILTER`)** kept active for the root manager.

</div>

---

## Supported Devices (`s5e8825`)
* **Samsung Galaxy A53 5G** (`a53x`)
* **Samsung Galaxy A33 5G** (`a33x`)
* **Samsung Galaxy A25 5G** (`a25x`)
* **Samsung Galaxy M33 5G** (`m33x`)
* **Samsung Galaxy M34 5G** (`m34x`)
* **Samsung Galaxy F34 5G** (`f34x`)

---

## Features
* **Upstream FloppyKernel Base:** Performance, battery, and scheduler optimizations from **[FlopKernel-Series](https://github.com/FlopKernel-Series/flop_s5e8825_kernel)**.
* **SukiSU-Nova Root:** Kernel-level root solution with KPM (KernelPatch Module) support.
* **SuSFS (`v2.4.0` Inline Hook):** Advanced root & mount hiding directly in the kernel.
* **Seccomp Filter Active (`SECCOMP_MODE_FILTER`):** Preserves standard Android seccomp-bpf sandboxing on the SukiSU-Nova manager instead of stripping it.

---

## What Is Modified in This Fork
1. **Integrated SukiSU-Nova (`drivers/sukisu`):** Replaced previous SU backend with SukiSU-Nova + SuSFS support.
2. **Kept Seccomp Filter Enabled (`drivers/sukisu/kernel/hook/lsm_hook.c`):** Commented out manager-level `disable_seccomp()` calls in `handle_zygote_setresuid`, `handle_zygote_next_setresuid`, and `ksu_task_fix_setuid` so SukiSU-Nova runs in **`Filter`** mode (`Seccomp: 2`).

---

## How to Build
1. **Clone this repository:**
   ```bash
   git clone -b floppy-new https://github.com/FarahJafrinFJ/flop_s5e8825_kernel.git
   cd flop_s5e8825_kernel
   ```
2. **Run the build script** (with your Clang / Android toolchain configured):
   ```bash
   ./kernel_build/build.sh
   ```

---

## Flashing Instructions
1. Back up your current `boot` (and `dtbo` / `vendor_boot` if applicable) partition in Custom Recovery (TWRP / OrangeFox).
2. Flash the compiled **AnyKernel3 `.zip`** via Custom Recovery or **Horizon Kernel Flasher**.
3. Reboot and install the **SukiSU-Nova Manager** APK.

> **Disclaimer:** Flashing a custom kernel requires an unlocked bootloader (which trips Knox permanently on Samsung devices). You are responsible for any changes made to your device.

---

## Credits & Licensing
* **[Flopster101](https://github.com/Flopster101) & [FlopKernel-Series](https://github.com/FlopKernel-Series)** — Base Exynos 1280 FloppyKernel source & build system.
* **SukiSU-Ultra / SukiSU-Nova** — KernelSU fork & manager.
* **simonpunk** — SuSFS kernel root-hiding framework.

This project is licensed under the **GNU General Public License v2.0 (GPLv2)** — see [`COPYING`](COPYING) for details.
