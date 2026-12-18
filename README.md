# DF Payload Dumper

Extract partitions from an Android OTA `payload.bin` (full OTA) on Windows — one `.img` file per partition, with automatic SHA-256 verification.

By **DroidForge Indonesia**.

## Features

- Open `payload.bin` directly, or an OTA `.zip` that contains `payload.bin`
- Full partition list with sizes; key partitions (boot, init_boot, vbmeta, vendor_boot, dtbo) pre-selected
- Extract selected partitions or all of them
- **Parallel extraction** — several partitions at once for speed, largest first
- Automatic SHA-256 verification of every extracted image against the payload manifest
- Extraction timer in the log, success popup with one-click open of the output folder
- Built-in step-by-step guide (📖 Read Guide button)
- **Automatic update check** from GitHub on start, plus a Check Update button
- English / Indonesian interface, including the log
- Installer edition installs straight to Local Disk C (`C:\DFPayloadDumper`) with Desktop and Start Menu shortcuts

## Download

Get the latest installer from the [Releases](https://github.com/droidforgeindo/DFPayloadDumper/releases/latest) page: `DFPayloadDumper-Setup-v1.11.exe`

Requirements: Windows 10/11, 64-bit. No Python needed.

## How to use

1. Pick the `payload.bin` file or the OTA zip.
2. Pick the output folder (make sure there is enough free space — output can be many GB).
3. Click **Load Partition List**.
4. Tick the partitions you need, or use Select All / Only boot/init_boot/vbmeta/etc.
5. Click **Extract Selected** or **Extract All** and wait for the SUCCESS popup.

## Notes

- Only **full OTA** packages are supported. Incremental payloads are rejected with a clear message, because they need the source partition from the device.
- An OTA zip must contain `payload.bin` inside it.
- Results are named `<partition>.img`, for example `boot.img` and `init_boot.img`.
