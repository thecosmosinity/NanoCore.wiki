# Known Flaws

NanoCore is a work in progress. These are the problems and limits we know about.

## Performance
- **Audio can buffer or stutter.** The emulator is only slightly faster than real time at best, and slower on some PCs.
- **Playback is delayed.** Audio is buffered, so pause, skip and headphone clicks can lag.
- **Tracing is very slow.** Leave `--trace` off unless you're debugging.

Tips: plug your PC in, avoid battery-saver mode, and use `--audio-wav out.wav` if you want a recording without gaps.

## Audio
- **AAC (`.m4a`) songs may be silent.** In testing, an AAC file showed Now Playing but stayed at 0:00. MP3 and WAV played.
- **Default volume is quiet.** Use `--volume`, for example `--volume 56.5`. This overrides the iPod's own volume level.
- **Speaker click pitch is approximate.**
- **DRM Files (bought via iTunes, synced to a cloned iPod disk)** are **MOSTLY** silent. Causes are unknown.

## Accuracy
- **Not cycle-accurate.** The two cores take turns instead of running at the same time.
- **Some hardware is only partly modelled.** Unmodelled registers just store what is written to them.
- **Firmware-specific workarounds.** Some fixes only work with the firmware version they were made for. See [Known OSOS Stubs](Architecture#known-osos-stubs).
- **Song time overcount.** The firmware counts samples about 10x too fast in NanoCore. It is patched, but the root cause is unknown.

## Sync and storage
- **The iPod pauses during USB sync.** It reboots after you eject it.
- **`add_songs.py` won't edit an iTunes library.** `--replace` discards the existing library, so back up your disk first.
- **`add_songs.py` needs a FAT32 disk.** Mac-formatted iPod disks aren't supported.

## Diagnostics
See [iPod Diagnostics](iPod-Diagnostics#known-blockers-to-track).

## Reporting a bug
Open an issue with your operating system, the command you ran, the steps to reproduce it, and a screenshot. A log from `--trace` helps. Don't attach firmware files or your disk image.