**繁體中文** | [English](README.en.md)

# SQC485I v1 韌體燒錄與維修說明 / Firmware Flashing Guide

NAFCO RS485-to-LoRaWAN 轉換器（**SQC485I v1** 板）的官方韌體下載與自助燒錄說明。
裝置韌體損壞或需回復出廠韌體時，可依本文件自行重新燒錄。

> Official firmware download & self-repair guide for the NAFCO **SQC485I v1** RS485-to-LoRaWAN bridge.

- **韌體版本 / Firmware:** `v3.0.0`
- **主控晶片 / MCU:** ESP32-C3（外接 CH340 USB 轉序列）
- **下載 / Download:** 至 [**Releases**](../../releases) 下載 **`firmware-merged.bin`**（單一檔，最簡單）。

> ⚠️ 本韌體**僅適用 SQC485I v1 板**（RS485 走 GPIO19/18、外部晶振）。請**勿**燒到 v2 板，腳位不同會無法運作。

---

## 1. 準備工具

1. **USB 線**，接上 SQC485I v1 的 USB 埠（走板上 CH340）。
2. **esptool**：先裝 Python 3，再執行 `pip install esptool`。
3. 韌體檔 **`firmware-merged.bin`**。

## 2. 找出序列埠

| 系統 | 埠名稱範例 | 怎麼查 |
|------|-----------|--------|
| Windows | `COM5` | 裝置管理員 → 連接埠 (COM & LPT) |
| macOS | `/dev/cu.wchusbserial****` | 終端機 `ls /dev/cu.*` |
| Linux | `/dev/ttyUSB0` | 終端機 `ls /dev/ttyUSB*` |

## 3. 燒錄（一行指令）

在放有 `firmware-merged.bin` 的資料夾開終端機，把 `<PORT>` 換成上一步的埠：

```bash
esptool.py --chip esp32c3 --port <PORT> --baud 921600 write_flash 0x0 firmware-merged.bin
```

看到 `Hash of data verified.` 即燒錄完成。

## 4. ⚠️ 最重要：燒完請「拔掉 USB 再插回去」

**SQC485I v1 的 GPIO9 同時是 RS485 控制腳與開機模式腳。** 透過 USB 燒錄後，CH340 的自動下載電路會
**暫時卡住 GPIO9**，造成 RS485 讀不到資料（看起來像壞掉）。

👉 **燒錄完成後，請把 USB 整個拔掉、再重新插上**（完整斷電重開），裝置才會正常運作。這是 v1 的正常程序，不是故障。

## 5. ⚠️ 請勿執行 erase

- **正常維修「不要」加 `erase_flash` 或 `--erase`**。
- 裝置的 LoRaWAN 金鑰由晶片唯一序號自動推導，**重新燒錄不會改變金鑰**，無需重新註冊。erase 會清掉設定與計數器，可能導致伺服器暫時拒收上行。

## 6. 韌體完整性 / SHA-256

| 檔案 | SHA-256 |
|------|---------|
| `firmware-merged.bin` | `40359090760d909733d710b1b828761f43be59d938bd53ef10ae7269314bf2f2` |

驗證：`shasum -a 256 firmware-merged.bin`（macOS/Linux）或 `certutil -hashfile firmware-merged.bin SHA256`（Windows）。

## 7. 疑難排解

| 症狀 | 處理 |
|------|------|
| 找不到序列埠 / 連線失敗 | 換 USB 線、確認 CH340 驅動已裝；關閉佔用該埠的程式（序列監看視窗）。 |
| `Failed to connect` | 按住板上 **BOOT** 鍵不放、插 USB（或按 **RESET**），放開 BOOT，重跑指令。 |
| **燒完後 RS485 讀不到資料** | 多半是沒做第 4 步 → **拔插一次 USB**。 |

---

## 進階

若需個別燒錄分段檔，[`firmware/`](firmware/) 內另有 `bootloader.bin`(`0x0`)、`partitions.bin`(`0x8000`)、
`boot_app0.bin`(`0xe000`)、`firmware.bin`(`0x10000`)。一般客戶用上面的 `firmware-merged.bin` 即可。

## 支援

韌體與硬體問題請聯絡供應商。本頁僅提供出廠韌體下載與燒錄說明，不含原始碼。
