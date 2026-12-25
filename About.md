**NanoCore** is a Python-based iPod nano 1G emulator powered by Unicorn Engine (dual ARM7TDMI-class cores: CPU + COP) and Pygame.

## Highlights
- **Dual-core ARM emulation** (`machine.py`): Shared SDRAM (32 MB, mirrored), IRAM, and NOR flash buffers across CPU and COP cores, with MMIO dispatch, IRQ/FIQ trampoline switching, and memory remap handling.
- **Boot ROM & Direct Boot support**: Run the original boot ROM (`--boot rom`, default) or load OSOS straight into SDRAM (`--boot direct`).
- **SoC Identity Selection**: Emulate `pp5020`, `pp5021`, or `pp5022` chip IDs (`--chip`, defaults to `pp5022`).
- **Interactive UI & Click Wheel** (`ui.py`, `wheel.py`, `lcd.py`): Scaled 176×132 LCD window (`--scale`), keyboard/mouse click-wheel input, and live force-reboot support (hold **Select + Menu**).
- **Disk & ATA Emulation** (`disk.py`, `ata.py`): Automatic `storage.img` creation from firmware images when missing.
- **Built-in Diagnostics & Tracing** (`tracer.py`):
  - `--debug` mode with wheel hit-zone overlay, live state panel, and wheel/button event logging (`logs/wheel.log`).
  - `F12` hotkey to dump live traces to `logs/`.
  - Headless execution (`--headless`), instruction limits (`--max`), and PNG screenshot export (`--screenshot`).

## Breaking / Cleanup Notes
- Firmware files (rom.bin`) is **not** bundled and must be placed in `firmware/` before running. (osos.fw and rsrc.fw are provided)
- Run with `--no-trace` for maximum emulation speed.

## Requirements
- Python 3.x (tested on CPython 3.14)
- `unicorn`
- `pygame` or `pygame-ce` (not required for `--headless` mode)

## Quick Start
```bash
python3 main.py --help
python3 main.py --no-trace