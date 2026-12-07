# Installing and Updating

The latest release is **flpw-002** (December 7, 2026), on the [releases page](https://github.com/calvingunther66/flipware/releases/latest). Each release from flpw-002 on has these files:

| File | What it's for |
| --- | --- |
| `flipper-z-f7-update-flpw-002.tgz` | The update package: the web installer and qFlipper use this |
| `flipper-z-f7-update-flpw-002.zip` | The same package, for installing from the SD card |
| `flipper-z-f7-full-flpw-002.dfu` | Recovery only, when the Flipper doesn't boot |
| `flipper-z-f7-sdk-flpw-002.zip` | Building apps against this release |
| `SHA256SUMS` | Checking that a download is intact |

The first release, flpw-001 (tag `v1.0.0`), has only the update `.tgz`, the `.zip` and the SDK.

## Before you start

- Back up anything on the SD card you care about. Updating keeps the SD card's contents and Flipware's updater keeps system settings, but a backup costs nothing.
- Optional: check the download. Put `SHA256SUMS` next to the files and run `sha256sum --check --ignore-missing SHA256SUMS` (on a Mac: `shasum -a 256 -c SHA256SUMS --ignore-missing`). The web installer does this for you.
- Use a full **update package**, not a firmware-only flash, whenever you can. Several Flipware features ship parts on the SD card (see below), and an update package replaces them all at once.

## Option 1: the web installer (coming soon)

> **Not live yet.** The web installer is in [pull request #175](https://github.com/calvingunther66/flipware/pull/175). It goes live at https://flipware-fw.dev/update/ once that is merged and the website is deployed. Until then, use qFlipper or the SD card.

1. On a computer, open https://flipware-fw.dev/update/ in Chrome, Edge or another Chromium browser. It needs Web Serial, which Safari and phone browsers don't have.
2. Pick a release, or a `.tgz` on your computer.
3. Unlock the Flipper if it has a PIN, close qFlipper and any other tab using it, plug it in and press **Connect**.
4. Press **Install**. The page downloads the release, checks it against `SHA256SUMS`, copies it to `SD/update`, checks every file on the Flipper, then restarts the Flipper into its updater.
5. Leave the Flipper plugged in until it's back on its desktop.

If anything fails before the restart, nothing has been flashed and the Flipper keeps running what it had.

## Option 2: qFlipper (`.tgz`)

1. Build or download the update package `.tgz`.
2. Open [qFlipper](https://flipperzero.one/update) and connect the Flipper.
3. Click **Install from file**, pick the `.tgz` and wait for the update to finish.

## Option 3: from the SD card (`.zip` or the package folder)

1. Extract the package so you have a folder with an `update.fuf` inside.
2. Copy that folder to `SD/update` on the Flipper.
3. On the Flipper, press **Down** to open the file browser, open that folder and run **Update**.

## Option 4: straight from a build

With the Flipper connected over USB and qFlipper closed:

```bash
./fbt flash_usb_full
```

This builds the full update package and installs it, SD card resources included.

## Parts that live on the SD card

A firmware-only flash (`./fbt flash_usb`) updates the firmware but leaves the old files on the SD card. These features need their SD card parts to match:

- **NFC:** `apps/NFC/nfc.fap` and `apps_assets/nfc/plugins/*.fal` must come from the same build. Old plugins refuse to load and the app shows "Plugin Not Loaded".
- **Host sign-in:** the `crypto` and `input` CLI plugins in `/ext/apps_data/cli/plugins/` carry part of its protection. See [[Host Sign-In]].
- **Sub-GHz:** the Sub-GHz app is external, on the SD card, as in Momentum.
- **iButton and RFID Write Targets** pages are `.fal` plugins.

If something misbehaves after a firmware-only flash, install the full update package.

## Coming from another firmware

Flipware keeps Momentum's app API, so apps built for Momentum work. Apps built only for the official firmware or another fork may need rebuilding against Flipware.

## If it goes wrong

- **The installer or qFlipper stops before the Flipper restarts:** nothing was flashed. Check the SD card has room, try another cable, and run it again.
- **The Flipper doesn't boot:** put it in DFU mode as Flipper Devices' recovery guide describes and flash the release's `.dfu` with qFlipper, then run a normal update. The `.dfu` is on releases from flpw-002 on.
- Anything else: [open an issue](https://github.com/calvingunther66/flipware/issues/new/choose).

More detail, including moving over from Momentum or the official firmware: [Install.md](https://github.com/calvingunther66/flipware/blob/dev/documentation/Install.md).

## Version names

Release tags use the `flpw-` prefix. Untagged builds report `flpw-dev`.
