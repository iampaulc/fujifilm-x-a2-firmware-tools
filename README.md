# Fujifilm X-A2 — Full Firmware Reverse Engineering & Decompilation

Reverse engineering, unpacking, and **Ghidra 12.2 C decompilation (2 functions)** for the **Fujifilm X-A2** (Unknown, Type 4) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

> **No proprietary firmware binaries are hosted in this repository.** Bring your own official `.DAT` update file.

## Highlights

- **Support Status**: **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)**
- **Firmware Tested**: `FWUP0006.DAT` (v1.48, 38.41 MB)
- **SHA-256**: `1fcde48563d31bf387f65e326592ecff0eb3eebf14f6ba5a8b4145b9cfc722bf`
- **Ghidra 12.2 Decompilation**: **2 functions** exported across 2 executable code stream(s).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (2 compressed `.c.gz` stream(s)) |
| `README.md` | Firmware summary, stream map, and quick usage |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x16025c.bin` | `0x16025c` | 32-bit | `0x61c400` | `0x671280` | 1 | `decompiled/stream_00_0x16025c.c.gz` |
| `stream_01_0x2a025c.bin` | `0x2a025c` | 32-bit | `0xbc94e0` | `0xd70ef0` | 1 | `decompiled/stream_01_0x2a025c.c.gz` |
---

## Quick Usage

```bash
node open-camera-firmware.mjs info FWUP0006.DAT
node open-camera-firmware.mjs unpack FWUP0006.DAT unpacked/
```
