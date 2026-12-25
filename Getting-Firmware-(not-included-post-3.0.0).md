# Extracting Firmware from an IPSW

Releases after v3.0.0 **don't include Apple's firmware**. You need to extract `osos.fw` and `rsrc.fw` yourself. NanoCore only supports **iPod software 1.3.1** (a fully updated 1st-generation nano).

## 1. Download the IPSW

Download the file for your model from Apple:

| Model | File | SHA1 |
|---|---|---|
| Original iPod nano | [iPod_14.1.3.1.ipsw](https://secure-appldnld.apple.com/iPod/SBML/osx/bundles/061-3190.20070315.p0oj7/iPod_14.1.3.1.ipsw) | `1d8dc71302b0d2bd19545fb5ff28542b72f4dd1b` |
| iPod nano Rev A | [iPod_17.1.3.1.ipsw](https://secure-appldnld.apple.com/iPod/SBML/osx/bundles/061-3191.20070315.BgV6t/iPod_17.1.3.1.ipsw) | `b91f3e9a757e05af905428a16cc90f3043d145a8` |

To check the download in Windows PowerShell:

```powershell
Get-FileHash .\iPod_14.1.3.1.ipsw -Algorithm SHA1
```

## 2. Unpack it

An IPSW is a ZIP archive. Rename `.ipsw` to `.zip`, then extract it.

## 3. Extract the firmware

Use [Universal iPod Firmware Decryptor](https://github.com/giek2000/UniversalIpodFirmwareDecryptor) (Windows 10/11).

Open the firmware in the tool and extract `osos` and `rsrc`. You don't need `aupd`. You shouldn't need to connect an iPod for this.

> **Note:** this is a third-party tool. Its README says Microsoft Defender may flag the released `.exe`, and that this hasn't been cleared by Microsoft. If you're unsure, review the source and build it yourself.

## 4. Copy the files into NanoCore

Name the files exactly like this:

```
NanoCore/
└── firmware/
    ├── osos.fw
    ├── rsrc.fw
    └── rom.bin
```

`rom.bin` is **not** in the IPSW. See [First Boot](First-Boot#getting-your-rom) to get it from your own iPod.

## 5. Run NanoCore

```bash
python main.py
```

The disk image is only built if `storage.img` doesn't exist. If you're changing firmware, back up your songs, then delete `storage.img` so it is rebuilt.