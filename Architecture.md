# Architecture Overview

Because `import` is a Python keyword, `main.py` inserts `import/` onto `sys.path` at startup so internal modules can be imported directly.

## Core Modules
- **`machine.py`**: Manages two Unicorn ARM cores (`CPU` and `COP`) running `UC_CPU_ARM_TI925T` (ARMv4T). Both cores share host `ctypes` buffers for:
  - **SDRAM**: 32 MB at `0x10000000` (mirrored every 32 MB up to `0x20000000`)
  - **IRAM**: `0x40000000` (128 KB mapped)
  - **Flash**: `0x20000000` (and `0x0` when `--boot rom` is active, until remapped)
- **`devices.py`**: Memory-mapped I/O (`MMIO`) handler, interrupt lines (IRQ/FIQ), timers, and sleep/wake state.
- **`ata.py` & `disk.py`**: Virtual disk image generation and ATA register/command emulation.
- **`lcd.py`, `wheel.py`, `ui.py`**: 176×132 framebuffer rendering, click-wheel input state, and Pygame UI loop.
- **`i2c.py`**: I2C bus emulation.
- **`tracer.py`**: Event logging for MMIO, IRQ, flash, ATA, LCD, I2C, and optional CPU basic blocks.

## Known OSOS Stubs
- `LCD_WAIT_CALL` (`0x1714D4`): Skips the LCD DMA-complete kernel event wait because DMA transfers complete instantly in the emulator.