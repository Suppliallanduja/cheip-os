# Mediacom SmartPad iYO 10 (1DY) — mainline bring-up

Experimental bring-up files for the Mediacom SmartPad iYO 10 (`1DY`,
Allwinner A133, 2 GB RAM, 16 GB eMMC, AXP803). This is **not** a Cheip OS
port yet: display, touch, Wi-Fi and GPU have no mainline driver.

| File | What it is |
|---|---|
| `dts/sun50i-a133-mediacom-1dy.dts` | Device tree for the 1DY: UART0, AXP803, microSD, eMMC, USB OTG, pinctrl supplies |
| `initramfs/init` | Tiny busybox init: shell on UART0 (`ttyS0`) and on a USB CDC-ACM serial gadget (`ttyGS0`) |

The workflow `.github/workflows/mediacom-1dy.yml` builds mainline Linux
(pinned commit `01501348095533e86c662735e2b45e32950f77a6`), compiles the DTB
and produces `boot.img` + `vendor_boot.img` in the run's artifacts.

## Image layout (taken from the stock Android 11 firmware)

- `boot.img`: Android boot image header **v3**, page size 4096:
  uncompressed arm64 `Image` + gzipped busybox initramfs.
- `vendor_boot.img`: Android vendor_boot header **v3**, page size 2048:
  load addresses from stock (`kernel 0x40080000`, `ramdisk 0x43100000`,
  `dtb 0x43000000`, `tags 0x40000100`), the 1DY DTB and the same initramfs
  as vendor ramdisk (so it works whichever ramdisk the stock bootloader
  passes to the kernel).

## What should work in the first build

- UART0 console on PB9/PB10 (115200 8N1) — needs opening the tablet or a
  test pad.
- USB serial gadget on the OTG port — with the USB cable, a `/dev/ttyACM*`
  on Linux (COM port on Windows) should give a shell.
- microSD (`mmc0`) and eMMC (`mmc2`) detection in `dmesg`.
- PMIC AXP803 regulators and battery.

## What does not work yet

- Display (DSI panel, backlight), touch GSLX680, Wi-Fi/BT Unisoc Marlin,
  PowerVR GE8300 GPU, sensors, audio, camera.
- Wi-Fi SDIO (`mmc1`) is left disabled.

## Testing (only with the user's explicit OK)

No command that writes the tablet should be run without asking first.
Keep the stock firmware (`MEDIACOM-1DY-V8.zip`) as the restore path.
Do not flash `bootloader`, `vbmeta` or other boot-chain partitions.
