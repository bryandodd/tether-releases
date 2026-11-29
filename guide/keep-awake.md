# Keep-Awake

[← User guide](../USER-GUIDE.md) · [YubiKey codes](yubikey-codes.md) · [Time Lab](time-lab.md) · **Keep-Awake** ·
[Settings](settings.md) · [Help](help.md)

Keep-Awake stops your Mac **going to sleep on its own** while you're not using it, for example during a long
download, a build, or a presentation.

## Starting and stopping

The **Keep-Awake** card is at the bottom of the panel's right column.

| Off | On |
|---|---|
| <img src="../images/keep-awake-card-off.png" width="360" alt="The Keep-Awake card, Off, with the duration buttons"> | <img src="../images/keep-awake-card-on.png" width="360" alt="The Keep-Awake card, on: 1:34:59 left, ends at 6:20 PM, with a Stop button"> |

- **Start:** click a duration: **30m**, **1h**, **2h**, **4h**, **8h**, or **∞** (no time limit). You can change which
  buttons appear, and add your own, in [Settings → Keep-Awake](settings.md#keep-awake).
- **While it's on:** the card shows the time left and when it ends, the menu-bar dot turns green, and the bottom bar
  shows the time left:

  <img src="../images/panel-bottom-bar-keep-awake-on.png" width="936" alt="The bottom bar showing Awake · 1h 34m">
- **Restart:** click another duration to restart the timer from now.
- **Stop:** the **Stop** button, which appears only while Keep-Awake is on.

When a timed session runs out, Keep-Awake simply turns off. Tether can post a notification when that happens.

### Custom durations

**Custom…** opens a small panel for anything the buttons don't cover:

<img src="../images/keep-awake-custom.png" width="360" alt="The Custom panel: For a duration, 1:30, the +15m and +1h buttons, ends at 6:15 PM, and the Cancel and Start buttons">

- **For a duration:** type hours and minutes, or use **+15m** and **+1h**. The end time shows below as you type.
- **Until a time:** choose the time to stop.
- Click **Start** (or press Return). Custom sessions can run up to 7 days.

## The quick toggle

Turn Keep-Awake on or off without opening the panel:

- **Right-click** (or Control-click) the menu-bar clock, or
- press the **Keep-Awake shortcut**, set in [Settings → Shortcuts](settings.md#shortcuts).

Both start your **default duration** (1 hour unless you change it in **Settings → Keep-Awake → Default duration**),
or stop a running session.

If macOS refuses to start a session, or your battery is below your low-battery level, the menu-bar dot turns
**amber**. Hover over it to see why.

## In the menu bar

The dot left of the clock is **blue** when Keep-Awake is off and **green** when it's on. Turn on **Show session time in
the menu bar** in **Settings → Keep-Awake** to add the time remaining (or the end time) after it, in green:

<img src="../images/menubar-on-session.png" width="340" alt="Menu bar item: green dot, the time and 1h 35m in green">

## Display, notifications, and battery

In [Settings → Keep-Awake](settings.md#keep-awake) you can:

- **Keep the display awake too,** so the screen doesn't dim or turn off.
- Get a **notification when a timed session ends.**
- Show end times in **Local** time or **UTC**.
- **Stop on low battery:** end Keep-Awake when the battery falls below a level you choose (on battery power only),
  with an optional notification. On a Mac without a battery, this setting is unavailable.

Settings → Keep-Awake is locked while a session is running; stop it to make changes.

## What Keep-Awake doesn't do

**Keep-Awake prevents idle sleep only.** Closing the lid on battery, or choosing **Sleep** from the Apple menu, still
sleeps your Mac. A session also ends automatically if Tether quits.

---

[← Time Lab](time-lab.md) · Next: [Settings →](settings.md)
