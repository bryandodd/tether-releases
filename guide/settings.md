# Settings

[← User guide](../USER-GUIDE.md) · [YubiKey codes](yubikey-codes.md) · [Time Lab](time-lab.md) ·
[Keep-Awake](keep-awake.md) · **Settings** · [Help](help.md)

Open Settings with the gear button at the bottom of the panel. Pick a tab on the left; **Close** closes the window. Changes take effect immediately: there's nothing to save.

**Tabs:** [General](#general) · [Yubikeys](#yubikeys) · [Categories](#categories) · [Images](#images) ·
[Display](#display) · [Time](#time) · [Keep-Awake](#keep-awake) · [Shortcuts](#shortcuts) · [Advanced](#advanced) ·
[About](#about)

## General

<img src="../images/settings-general.png" width="810" alt="Settings, General tab">

- **Launch at login:** start Tether when you log in. If macOS needs your approval, Tether shows a row with **Open
  Login Items** to take you there.
- **Show "Code copied" notification:** a system notification each time you copy a code. If notifications aren't
  allowed for Tether, a row shows the permission and how to allow it.
- **Close menu after copying a code:** the panel closes as soon as a code is copied.
- **Menu bar colors:** **Automatic** follows your menu bar's appearance; choose **Dark bar** or **Light bar** if
  Tether's item is hard to read on your wallpaper.
- **Confirm before quitting:** ask before Tether quits from its Quit buttons.
- **Always show Tether in the Dock:** keep the Dock icon even with no Tether window open.
- **Quit Tether…** quits the app.

## Yubikeys

<img src="../images/settings-yubikeys.png" width="810" alt="Settings, Yubikeys tab with Work Key (default) and Backup Key">

**Detected Keys** lists the keys plugged in now, with their serial number, OATH version, and password state.

- **Name a key:** click the pencil beside its name. The name is what the panel shows for the key.
- **Default:** click **Set as default** on a key. The default is used automatically whenever it's plugged in.
- **Password-protected keys** show buttons to **Lock now**, **Unlock**, **Remember PIN**, and **Forget PIN**
  (see [Password-protected YubiKeys](yubikey-codes.md#password-protected-yubikeys)).

**Other Keys** lists keys Tether has seen before that aren't plugged in. **Forget this key** removes that key's name,
default setting and saved account history from this Mac. Your favorites, categories, and account images are kept.

## Categories

<img src="../images/settings-categories.png" width="810" alt="Settings, Categories tab with Work and Personal">

- **Your Categories:** each row has the category's **name** (click the pencil to rename) and account count, an
  **icon**, its **sort** order, and **auto-collapse** (start collapsed each time the panel opens). The bin deletes a
  category (Tether asks first if it holds accounts); its accounts move to Other.
- **Drag** rows to reorder categories; the panel follows the same order.
- **New category name** + the **+** button adds one.
- **Auto-collapse Favorites when the menu opens** does the same for Favorites. Off, Favorites keeps its last open or
  closed state.

Assign accounts to categories from the panel: right-click an account → **Assign to Category**.

## Images

<img src="../images/settings-images.png" width="810" alt="Settings, Images tab listing accounts with their logos">

<details>
<summary>Show the full Images tab (it scrolls)</summary>

<img src="../images/settings-images-full.png" width="810" alt="Settings, Images tab, full length">

</details>

Every account on the key in use, with the image it shows. **Customize…** opens the choices for one account:

- **Choose a logo** from Tether's bundled logos.
- **Upload…** a PNG or JPEG of your own (resized to 35×35).
- **Initials** (one or two characters) and their **color**.

The label beside each account says where its image comes from (**Auto logo**, **Custom logo**, **Uploaded**, or
**Initials**). The undo arrow resets an account to its default image.

## Display

<img src="../images/settings-display.png" width="810" alt="Settings, Display tab">

- **Show TOTP account images:** logos and initials beside each account.
- **Show TOTP codes:** show the codes in the panel (the eye button in the panel does the same).
- **Sort Order** for **Favorites** and **Uncategorized** (the panel's Other section): Default, A–Z, Z–A, or Custom.
  Custom order is arranged in the panel with the lock button.

## Time

The clock, Quick Copy, and how Time Lab reads and writes times.

<img src="../images/settings-time.png" width="810" alt="Settings, Time tab">

<details>
<summary>Show the full Time tab (it scrolls)</summary>

<img src="../images/settings-time-full.png" width="810" alt="Settings, Time tab, full length">

</details>

- **Clock:** the suffix after the time (UTC, GMT, Z, UT, Zulu, your own short label, or none), **seconds** in the menu bar and in the panel,
  **12- or 24-hour**, the **date** beneath the clock and its format (or your own pattern), **different-day
  indicators**, and up to **three time zones** shown beneath the clock.
- **Quick Copy:** how many formats are pinned (up to 6), and **Manage presets…**, which opens Time Lab's Presets tab.
- **Parsing Defaults** (used by Parse & Convert): the zone assumed for input that has none, whether to **infer the
  epoch unit** of a bare number, the calendar for week numbers, the locale for month and day names, the date entry
  format, and what to do with a time that occurs twice or never on a daylight-saving night.
- **Calculate:** how the Calculate tab shows its numbers (for example a thousands separator).
- **Advanced:** defaults for new presets (fraction digits, case), ISO week rules, and whether copying adds a newline
  (off by default: in a terminal, a trailing newline runs the line).

## Keep-Awake

<img src="../images/settings-keep-awake.png" width="810" alt="Settings, Keep-Awake tab">

<details>
<summary>Show the full Keep-Awake tab (it scrolls)</summary>

<img src="../images/settings-keep-awake-full.png" width="810" alt="Settings, Keep-Awake tab, full length">

</details>

- **Presets:** the duration buttons on the Keep-Awake card. Switch each on or off (up to 7 can show; **Custom…** is
  always last), and **Add preset…** for your own (5 minutes to 7 days). The **Preview** shows the card as it will
  look.
- **Quick Start → Default duration:** what the Keep-Awake shortcut and right-clicking the menu-bar clock start.
- **Behavior:**
  - **Keep the display awake too.**
  - **Show session time in the menu bar**, as **Time remaining** or **End time**.
  - **Notify when a timed session ends.**
  - **Show end times in** **Local** or **UTC**, everywhere an end time appears.
  - **Stop on low battery** below a level you choose (on battery power), and **Notify when stopped by low battery.**
    Unavailable on a Mac without a battery.

This tab is locked while a Keep-Awake session is running; stop the session to change it.

## Shortcuts

<img src="../images/settings-shortcuts.png" width="810" alt="Settings, Shortcuts tab">

<details>
<summary>Show the full Shortcuts tab (it scrolls)</summary>

<img src="../images/settings-shortcuts-full.png" width="810" alt="Settings, Shortcuts tab, full length">

</details>

Global keyboard shortcuts that work from any app, without opening the panel:

- **Keep-Awake:** toggle Keep-Awake with your default duration.
- **Favorites:** copy a favorite's code. Mark accounts as favorites first (right-click an account in the panel).
- **Time Lab Presets:** copy one of your pinned Quick Copy formats.
- **Enable auto-paste** (for Favorites, and separately for Time Lab Presets): paste into the app you're using straight
  after copying. This needs macOS's **Accessibility** permission; a row shows whether it's allowed.

Click **Record Shortcut** and press the keys; the **ⓧ** clears it. Some shortcuts reserved by macOS (like ⌘Space or
⌘⇧3) can't be recorded, and a shortcut another app has claimed may not work; adding more modifier keys (⌘⌥⇧…) usually
avoids both.

## Advanced

<img src="../images/settings-advanced.png" width="810" alt="Settings, Advanced tab">

- **ykman:** which copy of Yubico's tool Tether runs, its version, and how it was found. **Choose Custom…** points
  Tether at a ykman somewhere else. With a custom path saved, switch between **Detected** and **Custom**, or **Clear**
  the custom path.
- **Logo Matching Rules:** the patterns (regular expressions) that match accounts to bundled logos by issuer or name.
  Edit a pattern, or reset one or all to their defaults. A choice made for one account in the Images tab always wins.
- **Account Maintenance:** settings Tether still holds for accounts it hasn't seen on any of your keys (favorites,
  categories, images, and custom order). Remove them one by one, or **Remove All…**. This only clears Tether's own
  settings; it never changes your YubiKeys.

## About

<img src="../images/settings-about.png" width="810" alt="Settings, About tab">

- **Version** and **Credits & Licenses**.
- The **privacy promise**, and which **ykman** Tether is using (with a shortcut to its settings).
- A couple of lifetime counters: how long Keep-Awake has kept your Mac up, and how many codes you've copied.
- **Diagnostics:** a report to include when you ask for help. See
  [Diagnostics and logs](help.md#diagnostics-and-logs).
- **Preferences:** **Export Preferences…** saves a copy of Tether's settings as a file (it includes key serial numbers,
  account names, and categories, and no secrets, codes, or passwords); **Show Settings File in Finder** shows where
  they're kept.

---

[← Keep-Awake](keep-awake.md) · Next: [Help →](help.md)
