# Tether user guide

It started with a deprecation warning from Apple: ***"Support Ending for Intel-based Apps"***. It had been so long since I'd even thought about Rosetta, I hadn't checked the apps I use daily in ages. But now, three tools I used regularly were about to get nixed, with no word on whether native replacements were on the way - so I thought I'd give building them myself a try. That effort became **Tether**.

Tether lives in your Mac's menu bar and does three things:

- **YubiKey codes:** shows the one-time codes (TOTP) stored on your YubiKey and copies them with a click.
- **UTC Clock and Time Lab:** a clock with extra time zone awareness, quick-copy timestamps, and a window for time calculations and conversions.
- **Keep-Awake:** stops your Mac falling asleep for as long as you choose.

Tether runs entirely on your Mac, makes no network connections, and collects no data.

<img src="images/panel-overview.png" width="936" alt="Tether's panel: YubiKey accounts with their codes on the left; the UTC clock, Quick Copy, and Keep-Awake on the right">

*The panel opened from the menu bar. Every account, key, and serial number in this guide is made up.*

## Contents

This page covers getting started, the menu bar, and a tour of the panel. Each feature has its own page:

| Page | What's in it |
|---|---|
| [YubiKey codes](guide/yubikey-codes.md) | Copying codes, favorites and categories, account images, adding accounts, password-protected keys, more than one key, and shortcuts |
| [Time Lab](guide/time-lab.md) | The UTC clock, Quick Copy, and the Time Lab window: Calculate, Parse & Convert, and Presets |
| [Keep-Awake](guide/keep-awake.md) | Starting and stopping, custom durations, the quick toggle, the menu-bar readout, and low battery |
| [Settings](guide/settings.md) | Every Settings tab, one section each |
| [Help](guide/help.md) | Privacy and security, diagnostics and logs, troubleshooting, FAQ, and uninstalling |

---

## Getting started

1. **Install:** open the DMG, drag Tether to Applications, eject the DMG, and open Tether from Applications. macOS
   asks for confirmation the first time because Tether comes from outside the App Store; click **Open**.

   If you open Tether from somewhere else (your Downloads folder, for example), it offers to **Move to Applications
   Folder**. Tether works best from Applications: it can launch at login and stays where macOS expects it. Choose
   **Not Now** to keep it where it is, or tick **Don't ask again**.
2. **Find it:** Tether appears in the **menu bar** as a UTC clock. It has no Dock icon unless you turn one on (see
   [Dock icon](#dock-icon)). Click the clock to open Tether's panel.
3. **For YubiKey codes:** install Yubico's `ykman` tool. With [Homebrew](https://brew.sh): `brew install ykman`

   Tether finds ykman installed by Homebrew, MacPorts, or pipx automatically. If yours is elsewhere, choose the location
   in **Settings → Advanced → ykman**. Time Lab and Keep-Awake work without a YubiKey or ykman.

   Until ykman is found, the panel shows this banner in place of your accounts. **Copy install command** copies
   `brew install ykman`; **Refresh** looks again once it's installed.

   <img src="images/banner-ykman-not-found.png" width="576" alt="The ykman Not Found banner with Copy install command, ykman Settings, and Refresh">
4. **Plug in your YubiKey.** Its accounts appear in the panel. The first time Tether sees a key it asks you to name
   it; see [More than one YubiKey](guide/yubikey-codes.md#more-than-one-yubikey).
5. **Optional:** turn on **Launch at login** in **Settings → General** so Tether starts when you log in.

## The menu bar

Tether's menu-bar item shows, from left to right:

- **Keep-Awake dot:** blue when Keep-Awake is off, green when it's on. It turns **amber** if a quick start (the
  shortcut or a right-click) was refused, for example because the battery is below your low-battery level; hover over
  it for the reason. It goes back to blue at the next successful start or when you open the panel.
- **The time in UTC** (hours and minutes; seconds can be turned on in **Settings → Time**). The time flashes green for
  a moment when a new YubiKey is plugged in.
- **Keep-Awake session time** (optional), in green: the time left or the end time.
- **YubiKey status glyph**, only when something needs attention: **red** when ykman can't be found or a YubiKey is
  locked or unavailable; **amber** when a connected YubiKey hasn't been named yet, or several are connected and none is
  the default. Hover over it for details.

| | |
|---|---|
| <img src="images/menubar-off.png" width="340" alt="Menu bar item: blue dot and the time"> | Keep-Awake off, nothing needs attention |
| <img src="images/menubar-on-session.png" width="340" alt="Menu bar item: green dot, the time, and 1h 35m in green"> | Keep-Awake on, with the session time shown |
| <img src="images/menubar-refused.png" width="340" alt="Menu bar item: amber dot and the time"> | A quick start was refused |
| <img src="images/menubar-alert-amber.png" width="340" alt="Menu bar item: blue dot, the time, and an amber YubiKey glyph"> | A key needs a name, or a default |
| <img src="images/menubar-alert-red.png" width="340" alt="Menu bar item: blue dot, the time, and a red YubiKey glyph"> | ykman is missing, or a key is locked or unavailable |

**Click** the clock to open the panel. **Right-click** (or Control-click) it to turn Keep-Awake on or off with your
default duration, without opening the panel.

The colors follow your menu bar's appearance. If they're hard to read on your wallpaper, choose **Dark bar** or
**Light bar** under **Menu bar colors** in **Settings → General**.

## The panel

The panel has three areas.

**Left: your YubiKey accounts.** Favorites first, then your categories, then **Other** (accounts not in a category).
Click an account to copy its code. The buttons at the top add an account (**+**) and re-read the key (**↻**); a
**lock** appears there too when a list uses Custom order. See [YubiKey codes](guide/yubikey-codes.md).

**Right: time and Keep-Awake.** The UTC clock (with up to three extra time zones), **Quick Copy** timestamp formats,
**Open Time Lab**, and the **Keep-Awake** card. See [Time Lab](guide/time-lab.md) and [Keep-Awake](guide/keep-awake.md).

<img src="images/panel-right-column.png" width="360" alt="The right column: UTC clock with three time zones, Quick Copy, Open Time Lab, and the Keep-Awake card">

**Bottom: the status bar.**

<img src="images/panel-bottom-bar.png" width="936" alt="The bottom bar: Work Key on the left; Keep-Awake status, eye, gear, and power buttons on the right">

- **The YubiKey in use**, on the left. With more than one key plugged in, click it to switch.
- **Lock key** (a padlock), next to the key name, when the key has an OATH password and is unlocked; click it to
  lock the key again.
- **Keep-Awake status:** *Keep-Awake: Inactive*, or *Awake · 1h 34m* (the time left) while it's on.
- **Eye:** show or hide the codes in the account list. Hidden codes still copy when you click an account.
- **Gear:** open Settings.
- **Power:** quit Tether (**⌘Q** while the panel is open does the same).

### Quitting

Tether asks before it quits from its own Quit buttons: the panel's power button, ⌘Q in the panel, or **Quit Tether…**
at the bottom of **Settings → General**. Turn off **Confirm before quitting** in **Settings → General** to quit straight
away. Quitting from the Dock, the app menu, or by logging out never asks.

If a dialog is open in a Tether window (for example in Time Lab), close it first: macOS won't quit an app from the Dock
or at logout while one is showing. Tether's own Quit buttons close it for you.

A Keep-Awake session ends when Tether quits.

### Dock icon

Tether's icon appears in the Dock while Time Lab, Settings, or another Tether window is open, and leaves when the last
one closes. Turn on **Always show Tether in the Dock** in **Settings → General** to keep it there. With no Tether
window open, clicking the Dock icon opens Settings; with one open, it brings it forward. While the icon shows, Tether
also appears in ⌘-Tab, and the menu bar shows Tether's app menu while the panel is open.

---

© 2026 Bryan Dodd. All rights reserved. YubiKey is a trademark of Yubico AB.
