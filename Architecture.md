# Architecture

NanoCore is a low-level emulator of the first-generation iPod nano. It runs Apple's own firmware: the menus, music player and Diagnostics are the real code, running on emulated hardware.

## Architecture Overview

```mermaid
flowchart LR
    ROM[Boot ROM / firmware] --> CORES
    subgraph CORES[Two ARM cores - Unicorn]
        CPU
        COP
    end
    CORES <--> MEM[Shared SDRAM, IRAM, flash]
    CORES <-->|memory-mapped registers| DEV[PP502x peripherals]
    DEV --> LCD[LCD]
    DEV <--> ATA[ATA storage: storage.img]
    DEV <--> WHEEL[Click wheel]
    DEV --> AUDIO[I2S + codec, piezo]
    LCD --> HOST[Your PC: pygame window and speakers]
    WHEEL <--> HOST
    AUDIO --> HOST
```

### Two cores, one memory
The nano's PortalPlayer chip has two ARM7TDMI cores, called the CPU and the COP (co-processor). NanoCore creates one Unicorn instance for each and maps the same host buffers into both, so a write by one core is seen by the other.

The cores don't run in parallel. They take turns, each running a slice of up to 20,000 instructions. A core that puts itself to sleep is skipped until it is woken.

### Time
Guest time is derived from the number of instructions run, at a modelled rate of 75 instructions per microsecond. During audio playback this rate is lowered, so your PC has less work to do per second of sound. If both cores are asleep, the clock jumps to the next interrupt.

This is not cycle-accurate.

### Booting
With `--boot rom` (the default), the CPU starts at address 0 and the boot ROM does the work. Flash sits at address 0 until the firmware reprograms the memory controller, then SDRAM replaces it. `--boot direct` skips the ROM (still needs polishing for direct boots).

### Peripherals
Reads and writes to hardware addresses are passed to Python device models. Registers that aren't modelled behave as plain storage.

### Interrupts
Between slices, NanoCore checks for pending IRQs and FIQs. To take one, it runs a few real ARM instructions from a small trampoline so the processor mode and banked registers switch correctly.

### Audio
1. The firmware decodes the song itself, using the emulated cores.
2. DMA moves the decoded samples to the I2S output.
3. The firmware sets volume and sample rate on the WM8975 codec over I2C.
4. NanoCore applies the volume and sends the samples to your speakers, a WAV file, or both.

The clicker's speaker sound is a separate piezo, emulated as a square wave.

### Display and input
The firmware draws to the emulated LCD, which is shown in a pygame window. Keyboard and mouse input become click wheel touches and button presses.

### USB sync
With `--usb`, NanoCore presents the disk to your computer as an iPod over USB/IP. The emulated iPod is paused while the computer has the disk, and reboots after you eject it.

## Core Modules

| File | What it does |
|---|---|
| `main.py` | Command line options, setup and the main loop |
| `import/machine.py` | The two cores, memory map, interrupts, scheduling and boot |
| `import/devices.py` | PP502x peripherals: timers, interrupts, DMA, core control |
| `import/ata.py` | Storage, backed by a disk image file |
| `import/disk.py` | Creates a new disk image |
| `import/lcd.py` | LCD controller |
| `import/wheel.py` | Click wheel and buttons |
| `import/i2c.py` | I2C bus |
| `import/codec.py` | WM8975 audio codec |
| `import/audio.py` | I2S audio output |
| `import/audio_out.py` | Sends audio to your PC or a WAV file, and paces playback |
| `import/fixes.py` | Firmware-specific workarounds |
| `import/ui.py` | The pygame iPod window |
| `import/tracer.py` | Optional hardware logging (`--trace`) |
| `import/hang.py` | Reports when the firmware seems stuck |
| `ipodsync/` | USB/IP sync, FAT32 access and `add_songs.py` |

## Known OSOS Stubs

These are places where NanoCore changes how Apple's OS behaves. They depend on addresses in one firmware version.

| Address | Where | What it does |
|---|---|---|
| `0x1714D4` | `main.py` | Handles the wait after an LCD DMA transfer |
| `0x19E184` | `import/fixes.py` | Corrects the song sample count, which otherwise runs about 10x fast |
| `0x4001D88C` | `import/fixes.py` | Ends a core's turn early while it waits for a lock |
| `0x18E60C` | `import/fixes.py` | Ends a core's turn early while it waits for work |

The last three check the instructions at the address first, and do nothing if they don't match.