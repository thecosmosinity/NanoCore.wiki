# USB Syncing

NanoCore can pretend to be a 1st-generation iPod nano plugged in over USB, so iTunes can sync music to the emulated disk. It does this with **USB/IP**, which carries USB over a network connection.

> **Experimental.** Back up `storage.img` before syncing.

## How it works

1. NanoCore starts a USB/IP server on port `3240`.
2. A USB/IP client attaches to it, and your computer sees an iPod.
3. The emulated iPod pauses and shows **Do not disconnect**.
4. You sync, then eject. The iPod reboots and reads the new library.

## Sync on the same Windows PC

You need iTunes and [usbip-win2](https://github.com/vadimgrn/usbip-win2). Read its README first: it recommends creating a restore point, because the driver can cause crashes.

Start NanoCore:

```bash
python main.py --usb
```

Then, in an **administrator** terminal:

```bash
usbip list -r 127.0.0.1
usbip attach -r 127.0.0.1 -b 1-1
```

Open iTunes, sync your music, then **eject** the iPod.

## Sync from a VM or another machine

By default, only your own computer can connect. To allow others:

```bash
python main.py --usb --usb-host 0.0.0.0
```

> **Warning:** there is no password. Only do this on a network you trust, and allow port `3240` through your firewall only when needed.

On the computer running iTunes, replace `<ip>` with the address of the computer running NanoCore.

**Windows** (administrator terminal):

```bash
usbip list -r <ip>
usbip attach -r <ip> -b 1-1
```

**Linux:**

```bash
sudo modprobe vhci-hcd
usbip list -r <ip>
sudo usbip attach -r <ip> -b 1-1
```

**macOS** has no USB/IP client. Run iTunes in a Windows VM and attach from inside it.

## Disk mode

You can also start straight into Disk mode:

```bash
python main.py --boot-keys select+play
```

Attach as above. In Disk mode the iPod doesn't reboot after you eject. Hold **Select + Menu** to reset it.

## Supported formats

| Format | Plays in NanoCore |
|---|---|
| MP3 | Yes |
| WAV | Yes |
| AAC (`.m4a`) | May be silent |

For AAC songs, select them in iTunes, choose **File → Convert → Create MP3 Version**, and sync the MP3 copies.

## Adding songs without iTunes

Quit NanoCore, then run:

```bash
python ipodsync/add_songs.py song.mp3 another.mp3
```

This needs [ffmpeg](https://ffmpeg.org). It won't overwrite a library made by iTunes unless you pass `--replace`, which discards that library.

## Troubleshooting

- **`usbip list` shows nothing:** check that NanoCore is still running with `--usb`, and that the address is right.
- **Can't connect from a VM or another machine:** add `--usb-host 0.0.0.0` and check your firewall.
- **iTunes doesn't accept the iPod:** run `python main.py --usb --usb-verbose` and include the output in a GitHub issue. It may contain device identifiers, so check it before posting.
- **iTunes treats it as a new iPod each time:** keep the same `--usb-seed`.
- **USB Syncing** is **NOT STABLE!**, some features may NOT WORK reliably and/or at all!