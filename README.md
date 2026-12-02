# Nikon D3300 — Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, 3-table XOR decryption, CRC-16 (`0x1021`) re-signing, and **Ghidra 12.2 C decompilation (18830 functions)** for the **Nikon D3300** (`D3300_0102.bin`) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

## Highlights

- **Support Status**: **CFW-FULL (100% Bit-for-Bit Roundtrip Verified)**
- **Firmware Tested**: `D3300_0102.bin` (23.50 MB)
- **SHA-256**: `0484d43a471c64c2adcb0016868fcd937183e4f0b61ec964f6f23a62ad50152a`
- **Modules**: `a860_010101.bin`, `b860_102.bin`
- **Ghidra 12.2 Decompilation**: **18830 functions** exported.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (2 `.c.gz` file(s)) |
| `README.md` | Firmware summary, module map, and quick usage |

---

## Quick Usage

```bash
node open-camera-firmware.mjs info D3300_0102.bin
node open-camera-firmware.mjs unpack D3300_0102.bin unpacked/
node open-camera-firmware.mjs repack unpacked/ D3300_0102_mod.bin --brand nikon
```
