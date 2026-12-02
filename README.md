<div align="center">

<img src="assets/banner.svg" alt="Orange Pi Zero 4 — Ubuntu 26.04 Desktop (GPU + NPU)" width="100%">

# Orange Pi Zero 4 — Ubuntu 26.04 Desktop

**A ready-to-flash, fully hardware-accelerated image for the Orange Pi Zero 4 (Allwinner A733).**
Desktop GPU acceleration (PowerVR), the NPU, hardware video decode, native Bluetooth and the full XFCE desktop — all working out of the box.

![Ubuntu](https://img.shields.io/badge/Ubuntu-26.04%20resolute-E95420?logo=ubuntu&logoColor=white)
![Kernel](https://img.shields.io/badge/kernel-6.6.98--sun60iw2-informational)
![Arch](https://img.shields.io/badge/arch-arm64-lightgrey)
![GPU](https://img.shields.io/badge/GPU-PowerVR%20accelerated-success)
![NPU](https://img.shields.io/badge/NPU-working-success)
![Bluetooth](https://img.shields.io/badge/Bluetooth-working-success)
![GitHub release](https://img.shields.io/github/v/release/arioncaio/orangepi-zero-4-desktop-resolute?display_name=tag)
![Downloads](https://img.shields.io/github/downloads/arioncaio/orangepi-zero-4-desktop-resolute/total)

</div>

---

## Why this image exists

The Orange Pi Zero 4 (Allwinner **A733**, `sun60iw2`) is a capable little board — but, as of this release, there is **no official image that is 100% functional**. The stock builds ship a working kernel, yet they **silently skip the GPU and NPU user-space**, so the desktop falls back to **software rendering (llvmpipe)**, the 3 TOPS NPU sits idle, and on-board Bluetooth is left disabled. On top of that, a few rough edges (crash-report nag on boot, panel defaults) make the out-of-the-box experience less than great.

This image was **built from source and tuned specifically to get the most out of this board.** The kernel, the proprietary PowerVR GPU stack, the VeriSilicon NPU runtime, hardware video decode, native Bluetooth and the desktop were all wired together and **verified on real hardware** — so you can just **flash it and go**.

> Built on top of [`orangepi-build`](https://github.com/orangepi-xunlong/orangepi-build), with a custom kernel (6.6.98 + UHID) and a carefully patched user-space.

---

## What works

| Feature | Status | Notes |
|---|:--:|---|
| **GPU hardware acceleration** | ✅ | PowerVR **B-Series BXM-4-64** — desktop compositing via glamor + OpenGL **ES 3.2** and **Vulkan 1.3** |
| **NPU** | ✅ | VeriSilicon / **VIPLite** runtime — bundled **YOLOv5** demo (~22 FPS on-device) in `/opt/yolov5` |
| **Hardware video decode** | ✅ | Allwinner VPU via GStreamer (`gstreamer1.0-omx-allwinner`) |
| **XFCE desktop** | ✅ | Full desktop, correct icons/themes, **bottom panel** + live **GPU usage** indicator |
| **Display** | ✅ | mini HDMI 2.0 + USB-C DisplayPort, up to 2560×1440 |
| **Bluetooth (native)** | ✅ | AIC8800D80 **BR/EDR + BLE** — `hci0` comes up on boot |
| **BLE HID** | ✅ | Kernel ships **UHID**, so Bluetooth-LE mice/keyboards pair and work |
| **Wi‑Fi** | ✅ | AIC8800D80 (Wi‑Fi 6) |
| **Ethernet** | ✅ | Gigabit |

---

## Hardware

| | |
|---|---|
| **Board** | Orange Pi Zero 4 (~50 × 55 mm) |
| **SoC** | Allwinner **A733** — 2× Cortex-A76 + 6× Cortex-A55 @ up to 2.0 GHz (aarch64) |
| **GPU** | Imagination **PowerVR B-Series BXM-4-64 MC1** |
| **NPU** | VeriSilicon, **3 TOPS** (INT8 / FP16) |
| **RAM** | LPDDR5 (4 / 6 / 12 / 16 GB variants) |
| **Video** | mini HDMI 2.0 (4Kp60) · USB-C DisplayPort Alt-Mode |
| **Networking** | Gigabit Ethernet · Wi‑Fi 6 · Bluetooth 5.4 (AIC8800D80) |
| **Expansion** | PCIe 3.0 / USB 3.1 via FPC · 2× MIPI CSI · 13- & 26-pin headers |
| **Power** | USB-C 5V/3A |

> This image is validated on real hardware; RAM/storage variants differ but share the same A733 platform.

---

## Download & flash

1. Grab the latest `*.img.xz` from the [**Releases**](../../releases) page (and the matching `.sha` to verify).
2. Write it to a microSD card (8 GB or larger). The `.xz` is flashed **directly** — no need to extract:
   - **[balenaEtcher](https://etcher.balena.io/)** — select the `.img.xz`, pick the card, **Flash**.
   - **[Raspberry Pi Imager](https://www.raspberrypi.com/software/)** — *Use custom* → select the `.img.xz`.
   - **Command line (Linux):**
     ```bash
     # replace /dev/sdX with your card — double-check, this is destructive!
     xzcat orangepi-zero4-ubuntu-resolute-desktop-gpu-npu.img.xz | sudo dd of=/dev/sdX bs=4M status=progress conv=fsync
     ```
3. (Optional) verify the download:
   ```bash
   sha256sum -c orangepi-zero4-ubuntu-resolute-desktop-gpu-npu.img.xz.sha
   ```
4. Insert the card, connect HDMI + power, and boot.

---

## First boot

- Default login: **`orangepi`** / **`orangepi`** (you'll be asked to set a new password on first login).
- Fresh **SSH host keys** and a unique **machine-id** are generated per device on first boot.
- The desktop comes up GPU-accelerated automatically.

### Check the GPU is really on the hardware
```bash
gpu-usage                          # live GPU utilization % + clock (also in the panel)
glxinfo -B | grep -i renderer      # should say "PowerVR", not "llvmpipe"  (mesa-utils)
vulkaninfo --summary | grep deviceName
```

### Try the NPU
```bash
cd /opt/yolov5
./yolov5 model/yolov5.nb input_data/dog.jpg           # object detection
./yolov5_bench model/yolov5.nb input_data/dog.jpg 100 # ~22 FPS on-device
```

### Bluetooth
```bash
bluetoothctl                       # hci0 is up at boot; `scan on` then pair
```

---

## What was done to make it "just work"

- **GPU:** installed the Imagination **PowerVR BXM** user-space (DDK) + firmware and the glamor/modesetting X modules that the stock build leaves out, so the desktop and GLES/Vulkan apps run on the real GPU instead of llvmpipe.
- **NPU:** installed the **VIPLite** runtime (`libVIPhal`, `libNBGlinker`) and bundled a ready-to-run YOLOv5 demo.
- **Bluetooth:** brought up the on-chip AIC8800D80 BT reliably (the vendor attach method hard-hangs this kernel — see [below](#bluetooth-under-the-hood)).
- **Video:** Allwinner hardware decode (VPU) via GStreamer.
- **Desktop polish:** bottom panel with a live GPU indicator, proper SVG icon loaders, and the Ubuntu crash-report (apport) nag disabled.
- **Distribution hygiene:** SSH host keys and machine-id reset so every flashed card is unique.

### Bluetooth, under the hood

The vendor's `hciattach_opi ... aic` attach method **hard-hangs** this kernel, so the image instead attaches the HCI UART with the classic bluez method — `hciattach -s 1500000 /dev/ttyS1 any 1500000 flow nosleep` (hardware flow control + sleep off) — via the `aic-bluetooth.service` unit, with the combo Wi‑Fi+BT firmware loaded. A USB BT dongle (e.g. RTL8761BU) also works as a fallback.

---

## Credits & disclaimer

Built with [`orangepi-build`](https://github.com/orangepi-xunlong/orangepi-build). GPU / NPU user-space and firmware are Imagination / Allwinner / VeriSilicon proprietary blobs, redistributed as shipped in the vendor packages.

This is a **community image, provided as-is, with no warranty**. It is **not affiliated with, nor endorsed by, Orange Pi / Shenzhen Xunlong or Allwinner**. "Orange Pi" and related names are trademarks of their respective owners. Flash at your own risk.

---

<div align="center">
Made for the Orange Pi community 🍊 — if it helped you, drop a ⭐
</div>
