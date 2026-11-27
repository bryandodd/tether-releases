# Tether

YubiKey codes, time tools, and Keep-Awake in your menu bar.

This repository hosts signed, notarized builds of Tether for macOS. The source code is not published here.

## Download

Get the latest `Tether-<version>.dmg` and its `.sha256` file from [Releases](https://github.com/bryandodd/tether-releases/releases).

## Requirements

- macOS 14 or later, Apple Silicon (M-series) Mac
- A YubiKey with OATH (TOTP) accounts, for the codes feature
- Yubico's `ykman` command-line tool, for the codes feature: `brew install ykman` (Homebrew from https://brew.sh)

Time tools and Keep-Awake do not require a YubiKey.

## Install

1. Open the DMG and drag **Tether** to **Applications**.
2. Eject the DMG, then open Tether from Applications.
3. macOS asks once whether to open an app downloaded from the Internet. Choose **Open**.

Tether appears in the menu bar (it has no Dock icon). The DMG's README.txt has full details.

## Verify your download (optional)

In Terminal, in the folder holding both files:

    shasum -a 256 -c Tether-<version>.dmg.sha256

It should print `Tether-<version>.dmg: OK`.

## Privacy

Tether makes no network requests and collects no data. Everything stays on your Mac.

## Support

Found a problem or have a question? [Open an issue](https://github.com/bryandodd/tether-releases/issues).
Please don't include codes, account names or YubiKey serial numbers. Issues are public.

---

© 2026 Bryan Dodd. All rights reserved. YubiKey is a trademark of Yubico AB.
