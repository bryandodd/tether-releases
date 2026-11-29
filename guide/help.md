# Help

[← User guide](../USER-GUIDE.md) · [YubiKey codes](yubikey-codes.md) · [Time Lab](time-lab.md) ·
[Keep-Awake](keep-awake.md) · [Settings](settings.md) · **Help**

**On this page:** [Privacy and security](#privacy-and-security) · [Diagnostics and logs](#diagnostics-and-logs) ·
[Troubleshooting](#troubleshooting) · [FAQ](#faq) · [Uninstalling](#uninstalling)

## Privacy and security

- **No network, no data collection.** Tether never connects to the internet and collects no information.
- **Your secrets stay on your YubiKey.** Tether asks ykman for the current codes; the secret keys that generate them
  never leave the YubiKey. Codes are held in memory only and never written to disk.
- **Signed and checked by Apple.** Tether is signed with the developer's Apple Developer ID and notarized: Apple
  scanned it for malicious software before it was released. It also runs with Apple's **Hardened Runtime**, which
  blocks common ways of tampering with a running app.

### Why Tether doesn't run in the App Sandbox

The **App Sandbox** is a macOS feature that keeps an app in a locked room: it can only reach the files and features
it has been given explicit permission for. Apps from the Mac App Store must use it.

Tether can't. To read your YubiKey it runs **your own installed copy of `ykman`**, a separate program that lives
outside Tether (for example in Homebrew's folder). A sandboxed app isn't allowed to start other programs like that,
and macOS has no permission that would allow it. So Tether is distributed outside the App Store, without the
sandbox.

What protects you instead:

- **Developer ID signing and notarization** prove the app comes from its developer, is unchanged, and passed Apple's
  malware scan.
- **Hardened Runtime** is on.
- **Minimal permissions:** Tether asks macOS only for what it needs, when it needs it. The only optional permissions
  are notifications and, for auto-paste, Accessibility.
- **No network access at all**, so nothing can leave your Mac through Tether.
- **ykman is Yubico's own tool;** Tether runs the copy you installed, at the location shown in **Settings → Advanced →
  ykman**.

## Diagnostics and logs

When something isn't working, **Settings → About → Diagnostics** has a report that helps track it down.

<img src="../images/settings-about.png" width="810" alt="Settings, About tab, with the Diagnostics box, Copy Diagnostics, and Open Logs Folder">

- **The report** lists Tether's version, your Mac model and macOS version, which ykman Tether runs, the keys connected
  (by their masked serial number and the name you gave them), your main settings, and recent events.
- **Copy Diagnostics** copies the whole report, ready to paste into an issue.
- **Open Logs Folder** shows Tether's log in Finder. Tether keeps a log of those events in `~/Library/Logs/Tether` for
  **7 days**, under the same privacy rules as the report.

**What's never included:** codes, secrets, passwords, full serial numbers (they show as `••60`, the last two digits),
or account names. Names you gave your keys are included.

## Troubleshooting

- **"ykman Not Found":** install ykman (`brew install ykman`), then click **Refresh** on the banner, or choose its
  location in **Settings → Advanced → ykman**.
- **No codes appear:**
  - Check the YubiKey is plugged in. Its accounts appear a moment later.
  - With several keys, check the right one is selected at the bottom left of the panel.
  - A **red YubiKey glyph** in the menu bar means ykman is missing or the key is locked or unavailable; hover over it.
    A locked key shows an **Unlock** prompt above the account list.
  - Click **↻** at the top of the account list to read the key again.
- **A code doesn't work on the website:** codes depend on your Mac's clock. Check **System Settings → General → Date
  & Time** has **Set time and date automatically** on. If the code is about to change (an orange or red ring), wait
  for the next one.
- **The menu-bar clock is hard to read:** choose **Dark bar** or **Light bar** under **Menu bar colors** in **Settings
  → General**.
- **Keep-Awake didn't start from the shortcut or right-click:** look at the menu-bar dot. If it's amber, hover over it
  for the reason (often a low battery).
- **My Mac went to sleep anyway:** Keep-Awake prevents *idle* sleep only. Closing the lid on battery, or choosing Sleep,
  still sleeps the Mac.
- **A keyboard shortcut does nothing:** another app may have claimed it, or macOS reserves it. Choose a combination
  with more modifier keys in **Settings → Shortcuts**.
- **Auto-paste doesn't paste:** allow Tether under **System Settings → Privacy & Security → Accessibility**.
  **Settings → Shortcuts** shows whether it's allowed.
- **Still stuck?** Copy the diagnostics report (see above) and [open an issue](https://github.com/bryandodd/tether-releases/issues).
  Issues are public: don't include codes, account names, or full serial numbers.

## FAQ

**Do I need a YubiKey to use Tether?**
No. The UTC clock, Time Lab, and Keep-Awake work without one, and without ykman.

**Which YubiKeys work?**
Any YubiKey with OATH (TOTP) support that `ykman` can read.

**Where are my accounts stored?**
On your YubiKey. Tether keeps only its own settings on your Mac (names for your keys, favorites, categories, images, and
so on), never secrets or codes.

**Where are Tether's settings?**
In your Mac's preferences, in the `dev.dodd.Tether` domain. **Settings → About → Show Settings File in Finder** shows
the file, and **Export Preferences…** saves a copy.

**Does Tether work offline?**
Always. It never uses the network.

**Can I use Tether on an Intel Mac?**
No. Tether needs an Apple Silicon (M-series) Mac running macOS 14 or later.

**Does Tether clear the clipboard after copying a code?**
No. Codes expire quickly (usually 30 seconds), but a clipboard-history app may keep a copy.

**What does the (+) next to a time zone mean?**
That zone's date is a day ahead of UTC (**(−)** means a day behind).

## Uninstalling

1. Turn off **Launch at login** in **Settings → General**.
2. Quit Tether.
3. Drag Tether from Applications to the Trash.

Optional: remove Tether's settings with `defaults delete dev.dodd.Tether` in Terminal, and its log by deleting the
`~/Library/Logs/Tether` folder. Passwords you asked ykman to remember belong to ykman; remove them with
`ykman oath access forget`.

---

[← Settings](settings.md) · [Back to the user guide](../USER-GUIDE.md)

© 2026 Bryan Dodd. All rights reserved. YubiKey is a trademark of Yubico AB.
