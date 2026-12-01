# fujifilm-x-a2-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm X-A2** (`FWUP0006.DAT`, v1.48).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **X-A2** |
| **Processor** | Unknown |
| **Firmware File** | `FWUP0006.DAT` (v1.48, 38.41 MB) |
| **Container Type** | Type 4 |
| **Support Status** | **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)** |
| **SHA-256** | `1fcde48563d31bf387f65e326592ecff0eb3eebf14f6ba5a8b4145b9cfc722bf` |
| **Decompiled Functions** | **2** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x16025c.bin` | `0x16025c` | 32-bit | `0x61c400` | `0x671280` | 1 | `decompiled/stream_00_0x16025c.c.gz` |
| `stream_01_0x2a025c.bin` | `0x2a025c` | 32-bit | `0xbc94e0` | `0xd70ef0` | 1 | `decompiled/stream_01_0x2a025c.c.gz` |

## Usage

Inspect or unpack your own official `FWUP0006.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info FWUP0006.DAT
node open-camera-firmware.mjs unpack FWUP0006.DAT unpacked/
```
