# Time Lab

[← User guide](../USER-GUIDE.md) · [YubiKey codes](yubikey-codes.md) · **Time Lab** · [Keep-Awake](keep-awake.md) ·
[Settings](settings.md) · [Help](help.md)

Tether's time tools live in two places: the **right column of the panel** (the UTC clock and Quick Copy), and the
**Time Lab window** for calculations, conversions, and your library of timestamp formats. Everything uses your Mac's
system clock and works offline.

## In the panel

<img src="../images/panel-right-column.png" width="360" alt="The UTC clock with New York, London, and Tokyo beneath it, Quick Copy, and Open Time Lab">

- **UTC clock,** with the date beneath it and up to three extra time zones underneath. A zone whose calendar date
  differs from UTC is marked **(+)** or **(−)**: in the picture it's already tomorrow in Tokyo. Choose the zones, the
  date format, seconds, and 12/24-hour in [Settings → Time](settings.md#time).
- **Quick Copy:** click a format to copy the current time in it. Up to six formats can be pinned here; choose which in
  Time Lab's **Presets** tab. **More…** opens the Presets tab.
- **Open Time Lab:** click to open the window; the arrow beside it opens a specific tab.

## The Time Lab window

Three tabs: **Calculate**, **Parse & Convert**, and **Presets**. The window remembers its size and position.

### Calculate

Add or subtract a duration from a date and time, or find the **difference** between two.

<img src="../images/time-lab-calculate.png" width="1240" alt="Calculate tab finding the difference between 29 Nov 2026 09:00 and 15 Mar 2027 17:30 in New York: 106 days 7 h 30 min elapsed, crossing the DST change on 14 Mar">

1. **Calculate in** is the time zone the calendar math happens in (your Mac's zone to start with).
2. **(A) From** starts as *now*. Type or paste any date and time Tether can read; **use now** puts the current time
   back.
3. Choose **Add / Subtract** (then a number and a unit) or **Difference** (then a second date in **(B) To**).
4. The results show:
   - **Elapsed:** the exact time between the two, in seconds, milliseconds, h:m:s, and days.
   - **Calendar:** the difference as people count it, in years, months, days, hours, and minutes.
   - **Boundaries crossed:** how many calendar days, ISO weeks, months, and years lie between them.

   When the two differ, Tether says why: in the example, the daylight-saving change on 14 March makes the calendar
   difference an hour longer than the elapsed time.

**Format** chooses how an Add / Subtract result is written, and **Convert ↗** sends it to the Parse & Convert tab.
**start over** clears everything.

The **Boundaries** column on the right shows the start (or end) of the minute, hour, day, ISO week, month, quarter, and
year around A or B, ready to copy.

### Parse & Convert

Paste a timestamp in almost any format, see exactly how Tether read it, and convert it to another format or zone.

<img src="../images/time-lab-parse-convert.png" width="1240" alt="Parse & Convert reading 1795081445 as Unix seconds and converting it to RFC 3339">

1. **Input:** paste or type a timestamp. **Input type** is detected automatically (here, an epoch number in seconds);
   override it, the zone for input without one, or the epoch unit, if Tether guesses wrong. The line beneath
   explains how the input was read.
2. **Output:** choose **Preserve instant** (the same moment, shown in another zone) or **Reinterpret wall time** (the
   same clock time, in another zone), the **target zone**, and a **format** (any of your presets). Click **Copy**.
3. **Parsed value** and **Components** on the right break the moment down: year, ISO week, day of year, weekday,
   offset, epoch values, and more. Click any value to copy it.

How Tether reads ambiguous input (a bare number, a time with no zone, or a time that falls in a daylight-saving change)
is set in [Settings → Time → Parsing Defaults](settings.md#time).

### Presets

Your library of timestamp formats: the built-ins, grouped by use, plus any you create.

<img src="../images/time-lab-presets.png" width="1240" alt="Presets tab: four formats pinned to Quick Copy at the top, the preset library below grouped into Internet / API, Numeric, and Logs / Database">

- **Pinned to Quick Copy** (at the top): the formats on the panel's Quick Copy card, up to six. Drag the handles to
  reorder; click a pin in the library to pin or unpin a format.
- **The library** shows each format with a live sample. Click the copy icon to copy a sample, or click a row to see it
  in the **Preset inspector** on the right.
- **Search** filters the library. The **as of** pill shows the moment the samples were taken; click it to refresh.
- **New** creates your own format from a pattern (for example `yyyy.MM.dd HH:mm`), with its own short name, zone, and
  options.
- The **⋮** menu: **Import configuration…** and **Export configuration…** (to move your presets to another Mac or back
  them up), **Reset Quick-Copy List**, and **Reset ALL…**.

Give any pinned format a global keyboard shortcut in [Settings → Shortcuts](settings.md#shortcuts).

---

[← YubiKey codes](yubikey-codes.md) · Next: [Keep-Awake →](keep-awake.md)
