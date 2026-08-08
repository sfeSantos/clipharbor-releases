# clipHarbor

A clipboard manager for **Windows 11 x64**. It keeps a searchable history of
everything you copy, pastes any earlier entry back into the application you were
just using, and stores reusable snippets — all on your machine, with no account,
no backend and no synchronisation.

This repository holds **the published binaries only**. The source code does not
live here.

**[→ Download the latest version](../../releases/latest)**

---

## Installing

There is no installer. clipHarbor is a single executable.

1. Download the `.zip` from the [latest release](../../releases/latest).
2. Extract it anywhere — `C:\Programs\clipHarbor`, for example.
3. Run `clipharbor.exe`.

No Visual C++ Redistributable and no other dependency is needed: the executable
is self-contained.

On first launch clipHarbor creates its data directory, registers the global
hotkeys and adds a tray icon.

### The Windows warning

The executable is **not digitally signed**. The first time you open it, Windows
shows "Windows protected your PC" and reports the publisher as unknown.

To run it: click **More info** → **Run anyway**.

### Verifying your download

Because there is no signature yet, every release ships a `.sha256` file. To confirm
the file you downloaded is exactly what was published:

```powershell
Get-FileHash .\clipharbor-*-windows-x64.zip -Algorithm SHA256
```

Compare the result with the contents of the `.sha256` file. If they differ, do
not run it.

---

## Using it

### Opening

| Action | Shortcut |
|---|---|
| Open the history | `Ctrl`+`Shift`+`V` |
| Open the snippets | `Ctrl`+`Shift`+`B` |

Both are also in the tray menu. With a Pro licence, both can be rebound.

### In the history

The search box has focus as soon as the window opens — just start typing to
filter.

| Action | Key |
|---|---|
| Move through the results | `↑` / `↓` |
| Paste the entry with all its formats | `Enter` |
| Copy without pasting | `Ctrl`+`Enter` |
| Paste as plain text | `Shift`+`Enter` |
| Pin / unpin | `Ctrl`+`P` |
| Save as a snippet | `Ctrl`+`S` |
| Delete the entry | `Delete` |
| Paste one of the first nine entries (Pro) | `Alt`+`1` … `Alt`+`9` |
| Open the snippets | `Ctrl`+`B` |
| Close | `Esc` |

Pasting closes the window, restores focus to the application that was active
before it opened, and pastes there. If you turn **Auto paste** off in the
settings, the entry is only placed on the clipboard and you paste it yourself.

### In the snippets

| Action | Key |
|---|---|
| New snippet | `Ctrl`+`N` |
| Save the snippet being edited | `Ctrl`+`S` |
| Paste the selected snippet | `Enter` |
| Copy without pasting | `Ctrl`+`Enter` |
| Move through the list | `↑` / `↓` |
| Move between folders | `Alt`+`←` / `Alt`+`→` |
| Reorder the snippet | `Alt`+`↑` / `Alt`+`↓` |
| Delete (press twice to confirm) | `Delete` |
| Close | `Esc` |

### From the tray

Open history, open snippets, pause or resume capture, clear the history,
settings, about and exit.

**Pausing capture** is the quick way to keep something sensitive out of the
history without changing any setting.

---

## Settings

| Setting | Default | Notes |
|---|---|---|
| History hotkey | `Ctrl`+`Shift`+`V` | Pro only |
| Snippets hotkey | `Ctrl`+`Shift`+`B` | Pro only; must differ from the history hotkey |
| Maximum items | 500 | 10–100,000; the free tier is capped at 5 |
| Maximum item size | 10 MB | 1 KB–100 MB; images are additionally capped at 5 MB |
| Delete items after N days | Off | 1–3,650 days; Pro only |
| Start with Windows | Off | |
| Auto paste | On | Off means "copy to clipboard, don't paste" |
| Keep pinned entries when clearing | On | |
| Clear history on exit | Off | |
| Pause capture | Off | Also togglable from the tray |
| Ignored applications | Empty | One executable name per line, e.g. `KeePassXC.exe` |
| Theme | Follow the system | Light / dark / system |
| Language | English | Any of the eight shipped languages, or follow the system; Pro only |

The **ignore list** is what keeps anything copied from a password manager out of
the history. It is worth setting up before you start using clipHarbor in
earnest.

---

## Free vs Pro

clipHarbor is sold as a **perpetual licence**: one payment, no expiry, verified
offline. The free tier is a complete clipboard history, not a countdown — it
keeps working forever.

| | Free | Pro |
|---|---|---|
| History entries kept | 5 | Unlimited (500 by default, configurable 10–100,000) |
| Formats captured | Text and links | Text, links, HTML, RTF, images, file lists |
| Pinned entries | 3 | Unlimited |
| Search, paste, plain-text paste, copy-only | Yes | Yes |
| Snippets | No | Unlimited, with nested folders |
| Global hotkeys | Fixed defaults | Rebindable |
| `Alt`+`1`–`9` to paste one of the first nine entries | No | Yes |
| Age-based retention | No | Yes |
| Interface language | English | Selectable, or follow the system |
| Tray, themes, pause capture, ignore list, clear on exit, start with Windows | Yes | Yes |

To activate, paste the licence token into the field in the Settings window and
confirm. No network call is made.

Two rules protect anyone who has already paid: a published feature never moves
to a higher paid level afterwards, and a licence's level is never lowered. A
missing, corrupt or unreadable licence degrades to free rather than locking you
out, and downgrading never deletes data — existing snippets stay readable and
pasteable, they just cannot be edited or added to until a licence is present.

---

## Where your data lives

Everything sits under `%LOCALAPPDATA%\clipHarbor`:

- the SQLite history database;
- large payloads written as blobs;
- `settings.json`;
- `license.txt`, when a licence has been activated.

Clipboard payloads are protected with **DPAPI**, which ties them to your Windows
user account — another account on the same machine cannot read them.

## Privacy

No clipboard content leaves the computer. There is no account, no remote
backend, no synchronisation, no analytics and no automatic crash upload. Licence
verification is offline too.

## Uninstalling

There is no entry in "Add or remove programs", because there is no installer.

1. If you enabled **Start with Windows**, turn that setting off before removing
   the executable.
2. Quit clipHarbor from the tray.
3. Delete the folder where you extracted `clipharbor.exe`.
4. To remove the history and settings as well, delete `%LOCALAPPDATA%\clipHarbor`.
