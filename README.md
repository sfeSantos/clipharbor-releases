# clipHarbor — user guide

Windows only remembers the last thing you copied. clipHarbor remembers the last
few hundred, lets you search them, and pastes any one of them back into the
application you were just using. It also keeps **snippets** — the texts you
reach for again and again — under names you choose.

Everything stays on your machine. No account, no server, no synchronisation.

**Windows 11 x64.** This repository holds the published binaries and this guide;
the source code does not live here.

**[→ Download the latest version](../../releases/latest)** ·
[What changed in each release](../../releases)

---

## Contents

- [Free and Pro](#free-and-pro)
- [Installing](#installing)
- [Your first five minutes](#your-first-five-minutes)
- [The history](#the-history)
- [Snippets](#snippets)
- [The tray icon](#the-tray-icon)
- [Which windows close on their own](#which-windows-close-on-their-own)
- [Settings](#settings)
- [Where your data lives](#where-your-data-lives)
- [Privacy](#privacy)
- [If something goes wrong](#if-something-goes-wrong)
- [Updating and uninstalling](#updating-and-uninstalling)

---

## Free and Pro

**The free tier is a complete clipboard manager, not a trial.** It does not
expire, it does not nag, and it does not stop working. What it is, is small: it
remembers your last five entries. That is enough to copy two things before
pasting them, which is the thing Windows itself cannot do.

Pro raises the ceiling and adds the features built on top of a long history —
snippets, the day-by-day menu, rebindable shortcuts.

| | Free | Pro |
|---|---|---|
| History entries kept | 5 | Unlimited — 500 by default, adjustable from 10 to 100,000 |
| Formats captured | Text and links | Text, links, HTML, RTF, images, file lists |
| Pinned entries | 3 | Unlimited |
| Search, paste, paste as plain text, copy without pasting | Yes | Yes |
| How much history the window reaches | The current day | Pinned, today, yesterday and every older day, as a menu |
| Snippets | No | Unlimited, with nested folders |
| Global hotkeys | The fixed defaults | Rebindable |
| `Alt`+`1`…`9` to paste from anywhere, no window | No | Yes |
| Delete entries after N days | No | Yes |
| Interface language | English | Any of eight, or follow Windows |
| Custom colour palette | No | Yes |
| Tray, light and dark themes, pause capture, ignore list, clear on exit, start with Windows | Yes | Yes |

### Buying and activating

**Licences are not on sale yet.** When they are, clipHarbor will be sold as a
**perpetual licence**: one payment, no expiry, verified without a network call.

Activation is offline. You paste the licence token into the field in the
Settings window and confirm — nothing is sent anywhere.

### Two promises, if you do buy

- **A published feature never moves to a higher paid level afterwards.** What
  your licence covers on the day you buy it, it covers forever.
- **A licence's level is never lowered.**

And if a licence goes missing, is corrupted or cannot be read, clipHarbor
**degrades to free rather than locking you out**. Nothing is deleted. Snippets
you already have stay readable and pasteable; you simply cannot edit them or
add new ones until a licence is present again.

---

## Installing

There is no installer. clipHarbor is a single executable.

1. Download the `.zip` from the [latest release](../../releases/latest).
2. Extract it anywhere — `C:\Programs\clipHarbor`, for example.
3. Run `clipharbor.exe`.

Nothing else is needed: no Visual C++ Redistributable, no runtime, no
dependency. On first launch clipHarbor creates its data folder, registers the
global hotkeys and puts an icon in the tray.

Extract it somewhere it can stay. Because there is no installer, the folder you
choose *is* the installed location — if you run it from your Downloads folder
and later empty that folder, you have uninstalled it by accident.

### The Windows warning

The executable is **not digitally signed**. The first time you open it, Windows
shows "Windows protected your PC" and reports the publisher as unknown.

Click **More info** → **Run anyway**.

### Checking your download

Because there is no signature yet, every release ships a `.sha256` file next to
the `.zip`. To confirm that what you downloaded is exactly what was published:

```powershell
Get-FileHash .\clipharbor-*-windows-x64.zip -Algorithm SHA256
```

Compare the result with the contents of the `.sha256` file. If the two differ,
do not run it.

---

## Your first five minutes

1. **Run `clipharbor.exe`.** An icon appears in the tray. There is no main
   window — clipHarbor stays out of the way until you ask for it.
2. **Copy two or three things**, from anywhere: a browser, a document, a
   terminal.
3. **Press `Ctrl`+`Shift`+`V`.** The history opens with the search box already
   focused.
4. **Press `↓` to pick an entry and `Enter` to paste it.** The window closes,
   focus returns to the application you came from, and the entry is pasted
   there.
5. **Set up the ignore list** before you use clipHarbor in earnest — see
   [Keeping things out of the history](#keeping-things-out-of-the-history). It
   is the setting that stops a password manager's copies from ever being
   recorded, and it is worth two minutes now rather than a cleanup later.

That is the whole loop. Everything below is detail.

---

## The history

### Opening it

| Action | Shortcut |
|---|---|
| Open the history | `Ctrl`+`Shift`+`V` |
| Open the snippets | `Ctrl`+`Shift`+`B` |

Both are also in the tray menu, and with Pro both can be rebound in the
settings.

### Finding an entry

The search box has focus the moment the window opens, so **just start typing**
to filter. Search looks at the text of an entry and at where it came from.

With Pro, the left-hand column is a menu of groups:

- **Pinned** — entries you marked to keep.
- **Today**, **Yesterday** — their own groups.
- **Older** — not one bucket but a list of days, each of which folds open and
  closed on its own. A history spanning months is one menu entry until you ask
  for it.

Pick a group and its entries fill the pane on the right. `Alt`+`←` and
`Alt`+`→` move between groups without leaving the keyboard.

On the free tier there is no menu: the window shows the current day as a plain
list, which is what five entries amount to.

Long groups load a screenful at a time and fetch the next page as you scroll, so
a history of hundreds still opens instantly.

### Pasting

| Action | Key |
|---|---|
| Move through the entries | `↑` / `↓` |
| Move between groups | `Alt`+`←` / `Alt`+`→` |
| Paste with all its formats | `Enter` |
| Paste as plain text | `Shift`+`Enter` |
| Copy to the clipboard without pasting | `Ctrl`+`Enter` |
| Pin or unpin | `Ctrl`+`P` |
| Save as a snippet | `Ctrl`+`S` |
| Delete the entry | `Delete` |
| Open the snippets | `Ctrl`+`B` |
| Close | `Esc` |

Pasting closes the window, restores focus to the application that was active
before it opened, and pastes there.

**Paste as plain text** (`Shift`+`Enter`) is the one to remember: it strips the
font, colour and links a web page brings with it, without a round trip through a
text editor.

If you turn **Auto paste** off in the settings, none of the paste actions press
`Ctrl`+`V` for you — the entry is placed on the clipboard and you paste it
yourself.

### Pinning, and removing things

**Pinning** (`Ctrl`+`P`) moves an entry into the Pinned group and keeps it there
when the history is cleared. Free keeps three pins, Pro as many as you like.

Each entry also carries two buttons where the pointer is: **+** saves it as a
snippet, **×** deletes it. Hover either and a label says which is which.

To empty the history entirely, use **Clear history** in the tray menu. Pinned
entries survive it unless you turn that off in the settings.

### Pasting without opening the window

With Pro you can turn on **`Alt`+`1`…`9` quick paste**, which pastes straight
into whatever application has focus — no window, no search.

They are **off until you turn them on**, because nine global shortcuts are a lot
to claim from the rest of the desktop; browsers use the same chords for tab
switching. If another application already owns some of the nine, clipHarbor
takes the rest and tells you which ones it could not have.

**The numbers move as you copy.** They are positions in a stack rather than
labels attached to entries: every new copy goes in at the top and pushes
everything already there down one place.

| After copying | `Alt`+`1` | `Alt`+`2` | `Alt`+`3` | `Alt`+`4` |
|---|---|---|---|---|
| A | A | | | |
| B | B | A | | |
| C | C | B | A | |
| D | D | C | B | A |

Nothing moves A itself — it falls back because newer entries arrive in front of
it. So a number is not a way to name an entry; it is how many copies ago you
copied that one. `Alt`+`3` means "three copies back", and if you copy anything
between deciding to press it and pressing it, the third entry is a different
one.

Pasting does not disturb the order. An entry pasted with `Alt`+`3` is still at
`Alt`+`3` afterwards, so copying a handful of things and then pasting them back
in sequence works as you would expect. Copying does disturb it — including
copying something that is already in the history, which returns to the top
rather than staying where it was.

Pinning does not affect the numbers either. They count by recency alone, so a
pinned entry does not move to `Alt`+`1`.

---

## Snippets

### What a snippet is, and why it is not the history

The history is whatever you happened to copy. A **snippet** is something you
decided to keep, because you need it again and again: your address, an e-mail
signature, a bank account number, the support reply you send every week, a
command you can never remember.

The difference matters because **the history forgets**. It holds a limited
number of entries — 500 by default — and quietly drops the oldest as you keep
copying, and **Clear history** empties it. Snippets survive both: they stay
until you delete them yourself, and each one has a name — so you find it by what
it is, rather than by recognising a line of text you copied last Tuesday.

Snippets are a Pro feature.

### Making one

- **From something you already copied** — in the history, click the **+** on the
  entry, or select it and press `Ctrl`+`S`.
- **From scratch** — open the snippets window and press `Ctrl`+`N`.

### Using them

Press `Ctrl`+`Shift`+`B` at any time, type to search by name or content, and
press `Enter` to paste. Folders — which can nest — keep them sorted once you
have more than a handful: one for work replies, one for addresses, and so on.

| Action | Key |
|---|---|
| New snippet | `Ctrl`+`N` |
| Save the one being edited | `Ctrl`+`S` |
| Paste the selected snippet | `Enter` |
| Copy without pasting | `Ctrl`+`Enter` |
| Move through the list | `↑` / `↓` |
| Move between folders | `Alt`+`←` / `Alt`+`→` |
| Reorder the selected snippet | `Alt`+`↑` / `Alt`+`↓` |
| Delete (press twice to confirm) | `Delete` |
| Close the window | `Esc` |

---

## The tray icon

**Clicking the icon opens the history** — the same as `Ctrl`+`Shift`+`V`.
Right-click it for the menu: open history, open snippets (Pro), pause or resume
capture, clear the history, settings, about, and exit.

**Pause capture** is the quick way to keep something sensitive out of the
history without changing any setting. Nothing copied while it is paused is
recorded. Remember to switch it back on.

---

## Which windows close on their own

**Only the history.** It is meant to be opened, used and gone in two seconds, so
it closes as soon as it stops being the active window.

Settings, Snippets and About stay put until you close them. Clicking away from
one of them — including onto the history, to copy a value across — leaves it
where it is, and asking for it again from the tray brings it back to the front
with whatever you had typed still in place.

How you close each one differs: the history and Snippets take `Esc`, while
Settings and About want their Cancel, Close or X button.

---

## Settings

Open them from the tray icon.

| Setting | Default | Notes |
|---|---|---|
| History hotkey | `Ctrl`+`Shift`+`V` | Pro only |
| Snippets hotkey | `Ctrl`+`Shift`+`B` | Pro only; must differ from the history hotkey |
| Maximum items | 500 | 10–100,000; free is capped at 5 regardless |
| Maximum item size | 10 MB | 1 KB–100 MB; images are additionally capped at 5 MB |
| Delete items after N days | Off | 1–3,650 days; Pro only |
| Start with Windows | Off | Nothing is added to startup unless you ask |
| Auto paste | On | Off means "copy to the clipboard, don't paste" |
| `Alt`+`1`…`9` quick paste | Off | Claims nine global shortcuts; Pro only |
| Keep pinned entries when clearing | On | |
| Clear history on exit | Off | |
| Pause capture | Off | Also togglable from the tray |
| Ignored applications | Empty | One executable name per line, e.g. `KeePassXC.exe` |
| Theme | Follow Windows | Light, dark, follow Windows, or custom; custom is Pro only |
| Custom palette | Empty | Four colours; Pro only |
| Language | English | Any of the eight shipped languages, or follow Windows; Pro only |

Paid settings are not merely greyed out. They are reset to their free values
before anything is written to disk, so hand-editing the settings file cannot
unlock a feature.

### Keeping things out of the history

Three separate tools, for three different situations:

- **Ignored applications** — a permanent rule. Anything copied from an
  executable on this list is never recorded at all. Put your password manager
  here (`KeePassXC.exe`, `1Password.exe`, and so on), one name per line. This is
  the one to set up first.
- **Pause capture** — a temporary switch, from the tray, for the next few
  minutes.
- **Clear history on exit** — empties everything each time clipHarbor closes.

clipHarbor also honours the standard Windows markers that applications use to
say "do not record this", so some password managers and browser password fields
are excluded whether or not you list them.

### The custom palette

Choosing **Custom** as the theme turns on four colour fields: a surface, a text
colour, an accent and a danger colour, each written as `#rrggbb`. Everything
else — cards, hover states, borders, and the quieter levels of text below the
title — is worked out from those four. That is what keeps a hand-picked palette
coherent, instead of asking you to fill in thirty-three slots and hope they
agree.

Two things are decided for you, deliberately:

- **Text stays readable.** The quieter levels are faded toward the surface only
  as far as they can go while staying legible against it, so timestamps can
  never be dimmed into decoration. A pair of colours that is unreadable to begin
  with is refused when you save, and flagged while you type.
- **Warning, notice and success keep their own colours**, because they only work
  by holding their hue against a near-neutral interface.

The window recolours as you type, and the other windows follow when you save.
**Restore Névoa** puts the shipped palette back exactly.

---

## Where your data lives

Everything sits in one folder: `%LOCALAPPDATA%\clipHarbor`.

- the history database;
- large items written alongside it;
- `settings.json`;
- `license.txt`, once a licence has been activated.

Clipboard contents are protected with **DPAPI**, which ties them to your Windows
user account — another account on the same machine cannot read them.

## Privacy

No clipboard content leaves the computer. There is no account, no server, no
synchronisation, no analytics and no automatic crash upload. Licence
verification is offline as well.

---

## If something goes wrong

**The hotkey does nothing.** Another application already owns that chord. With
Pro you can rebind the history and snippets hotkeys in the settings; the
`Alt`+`1`…`9` shortcuts report which of the nine they could not take.

**"Windows protected your PC".** Expected — the executable is not signed. **More
info** → **Run anyway**, and see [Checking your download](#checking-your-download).

**Nothing is being recorded.** Check whether capture is paused (the tray menu
says so), and whether the application you are copying from is on the ignored
list.

**Something was pasted with its formatting.** Use `Shift`+`Enter` instead of
`Enter` to paste as plain text.

**Everything is in English but Windows is not.** The interface language follows
Windows only with a Pro licence; the free tier is English.

**Running `clipharbor.exe` again does not start a second copy.** By design —
clipHarbor is a single instance, and launching it a second time just opens the
history of the one already running.

---

## Updating and uninstalling

**To update:** quit clipHarbor from the tray, download the new `.zip`, and
replace `clipharbor.exe` with the new one. Your history and settings live
elsewhere and are untouched.

**To uninstall:** there is no entry in "Add or remove programs", because there
is no installer.

1. If you enabled **Start with Windows**, turn that setting off first.
2. Quit clipHarbor from the tray.
3. Delete the folder you extracted it into.
4. To remove the history and settings as well, delete `%LOCALAPPDATA%\clipHarbor`.
