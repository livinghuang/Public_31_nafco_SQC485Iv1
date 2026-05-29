[繁體中文](README.md) | **English**

# SQC485I v1 Firmware Flashing & Repair Guide

Official firmware download and self-flashing guide for the NAFCO **SQC485I v1** RS485-to-LoRaWAN
bridge. If a unit's firmware is corrupted or you need to restore factory firmware, re-flash it
yourself with this guide.

- **Firmware:** `v3.0.0`
- **MCU:** ESP32-C3 (external CH340 USB-to-serial)
- **Download:** Get **`firmware-merged.bin`** (single file, simplest) from [**Releases**](../../releases).

> ⚠️ This firmware is for the **SQC485I v1 board only** (RS485 on GPIO19/18, external crystal).
> Do **not** flash it onto a v2 board — the pins differ and it will not work.

---

## 1. What you need

1. A **USB cable** to the SQC485I v1 USB port (via the on-board CH340).
2. **esptool**: install Python 3, then `pip install esptool`.
3. The firmware file **`firmware-merged.bin`**.

## 2. Find the serial port

| OS | Example | How |
|------|-----------|--------|
| Windows | `COM5` | Device Manager → Ports (COM & LPT) |
| macOS | `/dev/cu.wchusbserial****` | `ls /dev/cu.*` |
| Linux | `/dev/ttyUSB0` | `ls /dev/ttyUSB*` |

## 3. Flash (one command)

```bash
esptool.py --chip esp32c3 --port <PORT> --baud 921600 write_flash 0x0 firmware-merged.bin
```

`Hash of data verified.` means flashing is done.

## 4. ⚠️ Most important: unplug & replug USB after flashing

On the SQC485I v1, **GPIO9 is both the RS485 control line and a boot-mode strap pin.** After a USB
flash, the CH340 auto-download circuit **temporarily holds GPIO9**, so RS485 reads nothing (looks
broken).

👉 **After flashing, unplug the USB completely and plug it back in** (full power-cycle). This is the
normal v1 procedure, not a fault.

## 5. ⚠️ Do NOT erase

- For normal repair, do **not** add `erase_flash` / `--erase`.
- LoRaWAN keys are derived from the chip's unique ID, so re-flashing keeps the same keys — no
  re-registration. Erasing clears settings/counters and the server may temporarily reject uplinks.

## 6. Firmware integrity (SHA-256)

| File | SHA-256 |
|------|---------|
| `firmware-merged.bin` | `40359090760d909733d710b1b828761f43be59d938bd53ef10ae7269314bf2f2` |

Verify: `shasum -a 256 firmware-merged.bin` (macOS/Linux) or
`certutil -hashfile firmware-merged.bin SHA256` (Windows).

## 7. Troubleshooting

| Symptom | Fix |
|------|------|
| Port not found / connect fails | Try another cable; install the CH340 driver; close anything holding the port (serial monitor). |
| `Failed to connect` | Hold **BOOT**, plug in USB (or press **RESET**), release BOOT, re-run. |
| **No RS485 data after flashing** | Usually step 4 was skipped → **unplug/replug the USB once.** |

---

## Advanced

To flash the individual segments instead, [`firmware/`](firmware/) also has `bootloader.bin` (`0x0`),
`partitions.bin` (`0x8000`), `boot_app0.bin` (`0xe000`), `firmware.bin` (`0x10000`). Most customers
should just use `firmware-merged.bin`.

## Support

For firmware/hardware questions, contact your supplier. This page provides factory firmware download
and flashing instructions only; it does not include source code.
