# NanoCore CLI & Boot Flags Wiki

NanoCore is invoked via `python3 main.py [OPTIONS]` and supports configuring firmware paths, boot modes, hardware identity, audio, USB/IP syncing, display, and debugging.

---

## Positional Arguments

| Argument | Default | Description |
| :--- | :--- | :--- |
| `osos` | `firmware/osos.fw` | Optional path to the iPod nano 1G OSOS firmware image. |

---

## Boot, Firmware & Hardware

| Flag | Values / Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `--rom` | `PATH` | `firmware/rom.bin` | Path to the boot ROM / NOR flash binary. |
| `--rsrc` | `PATH` | `firmware/rsrc.fw` | Path to the resource firmware image, used when building `storage.img` if it does not exist yet. |
| `--disk` | `PATH` | `storage.img` | Path to the emulated disk image. Automatically created if missing (requires `--rsrc` and `--rom`). |
| `--boot` | `rom`, `direct` | `rom` | `rom`: run the boot ROM first.<br>`direct`: load OSOS straight into SDRAM. |
| `--chip` | `pp5020`, `pp5021`, `pp5022` | `pp5022` | SoC identity the guest reads (`pp5021` and `pp5022` both read as `PP5022C`). |
| `--load-addr` | `INT` (hex/dec) | `SDRAM_BASE` | Custom memory address used to load the OSOS image. |
| `--boot-keys` | `STRING` | `""` (none) | Buttons held while booting, separated by `+` (e.g., `select+play` for Disk mode, `select+prev` for Diagnostics). Automatically released after **3 s** of guest time. |
| `--reboot-hold` | `FLOAT` | `3.0` | Seconds to hold `Select + Menu` to trigger a force reboot. |
| `--reboot-delay` | `FLOAT` | `1.5` | Seconds the iPod stays "off" after a force reboot, giving you time to switch to `Select + Back`. |

> **Accepted `--boot-keys` names:** `select`, `menu`, `prev` / `back` / `left`, `next` / `right`, and `play` (case-insensitive).

---

## Display & Execution Control

| Flag | Values / Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `--headless` | Flag | Off | Run without opening a pygame GUI window. |
| `--scale` | `INT` | `2` | Window size multiplier applied to the native `176×132` LCD resolution. |
| `--max` | `INT` | `0` | Stop emulation after `N` instructions (`0` = run forever). |
| `--screenshot` | `PATH` | None | Save the final LCD framebuffer to the specified PNG file on exit. |

---

## Audio

| Flag | Values / Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `--audio` | `auto`, `off` | `auto` | Play the iPod's sound through host speakers. `auto` enables audio when a window and sound device are available. |
| `--audio-wav` | `FILE` | None | Write all audio played by the iPod to a WAV file (works in `--headless` mode as well). |
| `--volume` | `PERCENT` (`float`, `0–100`) | None (follow iPod) | Fixed headphone loudness from `0` to `100` (e.g., `56.5`). Rejects values outside `0–100`, `NaN`, and `inf`. When omitted, NanoCore follows the iPod's own volume (which is quiet). |

---

## USB / iTunes Sync (USB/IP)

| Flag | Values / Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `--usb` | Flag | Off | "Plug in" a pretend USB cable: exports the iPod over USB/IP so iTunes can sync it. |
| `--usb-port` | `INT` | `3240` | TCP port used for USB/IP. |
| `--usb-seed` | `STRING` | `nanocore` | Seed used to generate the fake serial number / FireWire GUID. Keep this stable so the host recognizes the same iPod. |
| `--usb-verbose` | Flag | Off | Log every USB control request and SCSI command sent by the host (useful for diagnosing where iTunes stops). |

*Note: If the boot ROM enters Disk mode without `--usb` set, NanoCore automatically brings the USB/IP interface up on demand.*

---

## Debugging, Logging & Tracing

| Flag | Values / Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `--logs` | `PATH` | `logs` | Directory where tracer files are written. |
| `--no-trace` | Flag | On | Disable the tracer entirely. |
| `--trace-all` | Flag | Off | Trace all arguments (cpu, mmio, etc) |
| `--trace-cpu` | Flag | Off | Also record kernel basic blocks (significantly slower). |
| `--verbose` | Flag | Off | Print ATA drive commands to stdout as they happen. |
| `--debug` | Flag | Off | Enable debug mode: shows wheel hit-zone overlay and live state panel, and prints/traces wheel and button events to `logs/wheel.log`. |
| `--no-hang-report` | Flag | Off | Suppress hang reports when the guest gets stuck in a polling loop. |

> **Tip:** Press `F12` while the GUI window is focused to dump the current trace immediately (when tracing is enabled).

---

## Common Examples

* **Boot directly into Disk Mode with USB/IP enabled:**
  ```bash
  python3 main.py --boot-keys select+play --usb
  ```
* **Boot into Diagnostics Mode:**
  ```bash
  python3 main.py --boot-keys select+prev
  ```
* **Run headless, capture audio to WAV, and save a screenshot after 5M instructions:**
  ```bash
  python3 main.py --headless --max 5000000 --audio-wav out.wav --screenshot lcd.png
  ```
* **Override quiet default volume and enable debug overlay:**
  ```bash
  python3 main.py --volume 56.5 --debug --scale 3
  ```