# YubiKey codes

[← User guide](../USER-GUIDE.md) · **YubiKey codes** · [Time Lab](time-lab.md) · [Keep-Awake](keep-awake.md) ·
[Settings](settings.md) · [Help](help.md)

Plug in your YubiKey and its accounts appear under **TOTP Accounts** on the left of the panel. Tether asks Yubico's
`ykman` tool for the current codes; the secrets that generate them never leave the key.

<img src="../images/panel-accounts.png" width="576" alt="The account list: Favorites, Work, Personal, and Other sections, each account with its logo, code, and countdown ring">

## Copying a code

**Click an account.** Tether copies its current code to the clipboard, and the row flashes to confirm.

- **The ring** beside each code counts down the seconds until the code changes (the number inside). Its color moves
  from violet through blue and green to orange and red as the code nears its end. Codes refresh on their own; most
  services use 30-second codes, and Tether follows each account's own period.
- **Hide codes on screen** with the eye button in the bottom bar (or **Settings → Display → Show TOTP codes**).
  Hidden codes still copy when you click an account. Handy when sharing your screen.

  <img src="../images/panel-codes-hidden.png" width="576" alt="Accounts with their codes hidden">
- **After copying**, Tether can close the panel and show a "Code copied" notification; both are in
  **Settings → General**.
- **Copy without opening the panel:** give a favorite its own keyboard shortcut in **Settings → Shortcuts**. Turn on
  **Enable auto-paste** there and Tether pastes the code into the app you're using straight after copying (this needs
  macOS's Accessibility permission; Settings shows whether it's allowed).

## Favorites, categories, and order

Right-click (or Control-click) an account:

- **Add to Favorites** / **Remove from Favorites.** Favorites sit at the top, up to 10.
- **Assign to Category** → a category, or **None**. The account moves there, and its new spot glows briefly.

Accounts in no category are listed under **Other**. Create, rename, give an icon to, reorder, and delete categories in
[Settings → Categories](settings.md#categories). Click a section's header to collapse or expand it; Tether remembers
which sections you left open.

**Sorting:** each section can be sorted **Default**, **A–Z**, **Z–A**, or **Custom**. Set
Favorites and Other in **Settings → Display**, and each category in **Settings → Categories**.

**Custom order:** with a section set to Custom, a **lock** appears at the top of the account list. Click it to unlock,
drag accounts into the order you want, then click the lock again to save (closing the panel saves too).

## Account images

Tether shows a service's logo when it recognizes the account (GitHub, Google, AWS, and many more), and colored initials
when it doesn't. In [Settings → Images](settings.md#images) you can pick a different logo, upload your own picture, or
set the initials and their color for any account. [Settings → Advanced → Logo Matching Rules](settings.md#advanced)
controls how logos are matched automatically.

Turn images off altogether with **Show TOTP account images** in **Settings → Display**.

## Adding an account

You can add an account to your YubiKey without leaving Tether. Click **+** at the top of the account list.

<img src="../images/add-account.png" width="540" alt="The Add an account window: Saving to Work Key, Issuer, Account Name, Secret, Advanced">

1. **Saving to** shows which key the account goes on, and how many free slots it has. With more than one key
   connected, click it to choose another.
2. **Issuer** is the service (for example *GitHub*); **Account Name** is usually your email or username.
3. **Secret** is the setup key from the service's two-factor page, usually under "Can't scan the QR code?" or "Enter
   this key manually". Spaces and dashes are ignored. **Paste** fills it from the clipboard. If the service gives you
   an `otpauth://` link, paste that instead: it fills every field at once.
4. **Advanced** (digits, period, and algorithm) shows the usual 6 digits · 30 s · SHA-1. Only change these if the
   service tells you to.
5. Click **Save to Key** (or press Return). Keep the key plugged in until it finishes.

When it's saved, the account is in your list straight away. Choose **Add Another** or **Done**.

- **Password-protected key:** Tether asks for the key's password before saving. Tick **Remember on this Mac** to
  have ykman remember it.
- **Same name already on the key:** Tether offers **Replace…**. Replacing erases the old secret for good, and codes
  from it stop working everywhere. Change the name to keep both.
- **Key full:** if all its account slots are in use, Tether says so and keeps what you typed, so you can choose
  another key.

The account is stored **on the YubiKey**, not in Tether, so it works anywhere you use that key.

## Password-protected YubiKeys

A YubiKey's OATH accounts can be protected by a password, set with Yubico's tools. **Tether calls it a PIN in some
places** (the Unlock prompt and Settings → Yubikeys) and a password in others (Add Account). It's the same thing: the
OATH password you set, which can be any characters, not just digits.

When the key in use is locked, Tether shows an Unlock prompt above the account list:

<img src="../images/unlock-prompt.png" width="576" alt="The Unlock Work Key prompt with a PIN field and Remember PIN on this computer">

- Leave **Remember PIN on this computer** unticked, and Tether holds the password in memory only until you lock the
  key, unplug it, or quit Tether.
- Tick it, and ykman remembers the password in its own storage, so you won't be asked again on this Mac.

Lock the key again any time with the padlock in the bottom bar. [Settings → Yubikeys](settings.md#yubikeys) also lets
you lock a key, remember or forget its password, and unlock it.

## More than one YubiKey

The first time Tether sees a key, it shows a banner asking you to configure it. Click it to open
[Settings → Yubikeys](settings.md#yubikeys), where you name the key and can make it the **default**.

<img src="../images/banner-name-your-key.png" width="576" alt="Banner: New Yubikey detected, click to configure">

The default key is used automatically whenever it's plugged in. With several keys plugged in and no default, Tether asks
you to choose:

<img src="../images/banner-choose-key.png" width="576" alt="Banner: Multiple Yubikeys detected, click to choose which key to use">

You can also switch keys from the bottom-left of the panel. With two or more keys connected, the key name becomes a
selector:

<img src="../images/panel-bottom-bar-two-keys.png" width="936" alt="The bottom bar with a key selector showing Work Key">

Favorites, categories, and images belong to accounts, not keys, so an account set up on two keys looks the same on both.

## When accounts go missing

If an account Tether has seen on a key is no longer there (deleted with another tool, or the key was reset), Tether
shows a dismissible warning above the list. It never deletes your favorites, categories, or images for that account on
its own. To clean those up, use [Settings → Advanced → Account Maintenance](settings.md#advanced).

---

[← User guide](../USER-GUIDE.md) · Next: [Time Lab →](time-lab.md)
