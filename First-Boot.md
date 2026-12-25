you need to supply all files (osos.fw, rsrc.fw) post release v3.0.0! see [Getting your ROM](https://github.com/thecosmosinity/NanoCore/wiki/First-Boot#getting-your-rom) for ROM and [Getting your Firmware](https://github.com/thecosmosinity/NanoCore/wiki/Getting-Firmware-(not-included-post-3.0.0))

# Run 'pip install pygame unicorn' before starting!

## Getting your rom

Install Rockbox on your iPod nano 1st generation.
On the iPod, navigate to:
System → Debug (Keep Out!) → Dump ROM contents
Connect the iPod to your computer and copy internal_rom_000000-0FFFFF.bin.
Rename it to rom.bin and place it inside the firmware/ folder:


## Run NanoCore
On first launch, NanoCore automatically builds storage.img from your firmware files and boots the iPod.

Standard launch
python3 main.py

Recommended for best speed (disables tracing overhead)
python3 main.py --no-trace

Debug overlay + live wheel/button logging
python3 main.py --debug

## Controls

- Click Wheel / Buttons: Use your mouse or keyboard in the Pygame window.
- Force Reboot: Hold Select + Menu for 3 seconds. (Hold M + Enter)
- Dump Trace: Press F12 (when running without --no-trace).
- You can right click to hold buttons!
- iPod Diagnostics: Hold Previous + Select (left arrow + enter key) to go into iPod Diagnostics
- Tip: Run python3 main.py --help to see all options (--headless, --boot direct, --scale, --screenshot, and more).
