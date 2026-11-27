# Installation

> 🇫🇷 Cette page en français : **[Installation](Installation-fr)**

OpsLog runs on **Windows, Linux and macOS**, and is one self-contained
application on each: no installer to click through, no runtime to add, nothing
written outside its own folder. Pure Go with the system web view for the
interface.

Pick your platform below. The differences between the three, in one table, are
on **[[Platforms]]**.

## Windows

1. Grab the latest **`OpsLog.exe`** from the project's **Releases** page.
2. Put it in its own folder — it will create a `data/` folder next to itself.
3. Double-click to run.

WebView2 draws the interface and ships with Windows 10 and 11. On an older
machine, install Microsoft's free *WebView2 Evergreen Runtime*.

## Linux

Take the `.deb` on Debian or Ubuntu, the plain binary anywhere else:

```bash
sudo apt install ./opslog_<version>_amd64.deb      # /usr/bin/opslog + a menu entry

chmod +x OpsLog-linux-amd64 && ./OpsLog-linux-amd64   # or just run it
```

Then, once: put yourself in the **`dialout`** group so OpsLog can open the
radio's serial port (`sudo usermod -aG dialout $USER`, then log out and back
in). PulseAudio or PipeWire is what the voice keyer, the recorder and the CW
decoder use; `tqsl` from your package manager is what LoTW uploads use.

More detail: **[[Platforms]]**, and `BUILDING-LINUX.md` in the repository to
compile it yourself.

## macOS

Apple Silicon and Intel, from **0.51.3** — one universal application.

1. Download **`OpsLog-macos.zip`** and unzip it.
2. Drag **OpsLog.app** into `/Applications`.
3. **Right-click it and choose Open** — not a double-click.

The third step is Gatekeeper: the application is not signed by a registered
Apple developer, so a straight double-click only offers to put it in the bin.
Right-click → **Open** offers an Open button, once, and never asks again.

Say **yes** to the microphone dialog the first time anything records — on a Mac
an application that records without it is stopped dead. Serial ports are the
`/dev/cu.…` entries, never the `/dev/tty.…` twins.

More detail: **[[Platforms]]**, and `BUILDING-MACOS.md` in the repository.

## First launch

Whichever platform: you pick a **language** from the five flags on the first
screen — **English, French, German, Spanish or Dutch** — and OpsLog creates its
local database. You can change it at any time in **Settings → General →
Language**; it applies at once, no restart.

The *What's new* notes and this manual exist in English and French. **Help →
Manual (the wiki)** opens the French manual when the interface is French, the
English one otherwise.

> **Where is my data?** A `data/` folder holds everything — the SQLite config,
> the local logbook, QSL templates, recordings, backups and the diagnostic log.
> On Windows and Linux it sits **beside the program** (so the whole folder can
> be copied to another drive or PC); if that place is read-only, and always on
> macOS, it goes to the user library instead. The exact path is printed in the
> log at startup. See [[Settings and Data]] and [[Platforms]].

## Beta builds

OpsLog checks for updates on the ordinary release channel. A **beta** is
published as a pre-release and the updater ignores it, so you never see one by
accident.

To receive them, enter the **beta code** the author gave you in *Settings →
General*, just above the Main view settings. The field says **active** once it
recognises the code, and **unknown code** if it does not — a typo never passes
for "no betas available". From then on the updater offers a beta when there is
one, the notification carries a **BETA** badge, and so does the version in the
status bar: a bug report that does not say which build it came from is a bug
report about the wrong program.

A beta is numbered after the version it leads to, with a letter: **0.51.20b** is
the beta of 0.51.20. When 0.51.20 is published it is **newer** than the beta and
the updater offers it, so a tester never gets stranded on a pre-release.

Clearing the code puts you back on the ordinary channel at the next check. The
build you are running stays — the next stable release replaces it.

## Building from source (developers)

OpsLog is built with **Wails v2.11**.

```bash
wails dev               # hot-reload; Go methods also at http://localhost:34115
wails build             # production build → build/bin/
wails generate module   # after changing an exported App method
```

Prerequisites: Go, Node.js and the Wails CLI. The Windows build needs **no CGO
or C toolchain** and cross-builds from Linux. The **Linux and macOS** builds
link against the system web view, so each has to be compiled on its own
platform — `BUILDING-LINUX.md` and `BUILDING-MACOS.md` have the dependency lists.

## First-run checklist

- **Settings → General** — language, theme, and the Main-view panes.
- **Settings → Station** — your callsign, grid, name (used for lookups, awards,
  QSL cards, the map and the propagation charts).
- **Settings → CAT** — connect your radio ([[CAT Control]]).
- **Settings → Lookup** — QRZ.com / HamQTH credentials for callsign lookup.

Continue with **[[Getting Started]]**.
