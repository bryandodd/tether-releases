# Tether

YubiKey codes, time tools, and Keep-Awake in your menu bar.

<img src="images/panel-overview.png" width="936" alt="Tether's panel: YubiKey accounts with their codes on the left; the UTC clock, Quick Copy, and Keep-Awake on the right">

- **YubiKey codes:** the one-time codes (TOTP) stored on your YubiKey, copied with a click, with favorites,
  categories, service logos, and keyboard shortcuts.
- **UTC clock and Time Lab:** a menu-bar UTC clock with extra time zones, one-click timestamp formats, and a window for
  date calculations and timestamp conversions.
- **Keep-Awake:** stop your Mac sleeping on its own for as long as you choose, from the panel, a right-click, or a
  shortcut.

This repository hosts signed, notarized builds of Tether for macOS. The source code is not published here.

**New to Tether? Read the [user guide](USER-GUIDE.md).**

## Download

Get the latest `Tether-<version>.dmg` and its `.sha256` file from [Releases](https://github.com/bryandodd/tether-releases/releases).

## Requirements

- macOS 14 or later, Apple Silicon (M-series) Mac
- A YubiKey with OATH (TOTP) accounts, for the codes feature
- Yubico's `ykman` command-line tool, for the codes feature: `brew install ykman` (Homebrew from https://brew.sh)

Time tools and Keep-Awake work without a YubiKey.

## Install

1. Open the DMG and drag **Tether** to **Applications**.
2. Eject the DMG, then open Tether from Applications.
3. macOS asks once whether to open an app downloaded from the Internet. Choose **Open**.

Tether appears in the menu bar as a UTC clock. It shows a Dock icon only while one of its windows (Settings or Time
Lab) is open, unless you turn on **Always show Tether in the Dock** in Settings > General. The DMG's README.txt has
full details, and the [user guide](USER-GUIDE.md#getting-started) walks through first use.

## Verify your download (optional)

In Terminal, in the folder holding both files:

    shasum -a 256 -c Tether-<version>.dmg.sha256

It should print `Tether-<version>.dmg: OK`.

## Privacy

Tether makes no network requests and collects no data. Everything stays on your Mac, and your YubiKey's secrets never
leave the key. See [Privacy and security](guide/help.md#privacy-and-security).

## Support

Found a problem or have a question? See [Troubleshooting](guide/help.md#troubleshooting), or
[open an issue](https://github.com/bryandodd/tether-releases/issues). **Settings → About → Copy Diagnostics** copies a
report that helps; it contains no codes, secrets, full serial numbers, or account names.
Please don't include codes, account names, or YubiKey serial numbers. Issues are public.

---

© 2026 Bryan Dodd. All rights reserved. YubiKey is a trademark of Yubico AB.
