# Settings reference — Data, sync and maintenance

> 🇫🇷 Cette page en français : **[Référence des réglages — Données, synchro et maintenance](Settings-Reference-Data-fr)**

The settings that move contacts in and out of OpsLog, keep them safe, and keep
the reference data current. Sections follow the sidebar order: **ADIF**
(ADIF Monitor, ADIF POST), **Sync Across PCs**, **Web Publishing**,
**Database**, **Autostart**, **Keyboard shortcuts**, then the **Maintenance**
group (Databases, US Counties, Japanese Licences).

Back to the [Settings reference](Settings-Reference).

---

## ADIF → ADIF Monitor

Imports contacts made in another program — fldigi, N1MM, VarAC — as if they had
been logged in OpsLog: same enrichment, same duplicate check, same uploads.
More in [Import and Export ADIF](Import-and-Export-ADIF#adif-monitor).

**Enable ADIF monitor** — master switch for everything on this page. Leave it
off if every contact is logged in OpsLog itself. Off by default.

**Add ADIF file…** — picks a log file another program keeps appending to. Each
new contact written to it is imported within moments. A newly added file starts
from its **current end**: what is already in it is *not* imported (do a normal
ADIF import for the history).

**File checkbox** (beside each watched file) — pauses watching that one file
without forgetting it, e.g. while the other program is not in use.

**Stop watching this file** (bin icon) — removes the file from the list.

**Drop folders → Add folder…** — a folder in which **every** ADIF file dropped
is imported whole, then moved away. Use it for programs that write a new file
each time (one file per contact or per session) rather than appending to one.

**Folder checkbox** — pauses that drop folder.

**Archive → Change** — where imported files are moved. By default an
`imported` sub-folder inside the drop folder; choose another if you want the
archive elsewhere.

**Send to external services (not LoTW)** — per drop folder. When ticked, the
contacts imported from it are uploaded to your external services (QRZ, Club Log
and the others you enabled) like any logged QSO. Leave it off for a folder you
use to bring in old logs or contacts already uploaded by the other program.
LoTW is never sent from here. Off by default.

## ADIF → ADIF POST

Sends each logged QSO to a web address of your own — a club page, an award
server, your website — the way Log4OM's ADIF POST does, so instructions written
for Log4OM carry over. More in [Import and Export ADIF](Import-and-Export-ADIF#adif-post).

**Add** — creates a new connection; each one has its own button along the top.
You can have several, all receiving every QSO.

**Connection name** — your label for it, shown on the button.

**Enabled** — whether this connection is used. Untick to pause one without
losing its settings.

**Target URL** — the address of the receiving page, as given by whoever runs
the server.

**Method** — **POST** (the usual one) or **GET**. Use what the server's
instructions say.

**Parameters** (**Key** / **Value**, **Parameter** to add one, **Remove** to
drop one) — the fields sent with each QSO. `<ADIF>` in a value is replaced by
the contact as an ADIF record; other values are sent as typed (a password, a
callsign, a station key…). A new connection starts with `adif = <ADIF>`.

**Expected answer if OK** — the text the server replies when it accepted the
contact (`OK` by default). If the reply does not contain it, the send counts as
refused and a notice appears. Empty: any successful reply is accepted.

**Test with the last QSO** — sends your most recent contact now and shows the
server's answer. Use it after any change.

**Delete** — removes the selected connection.

## Sync Across PCs

One operator, several PCs, one log, through a folder your PCs already
synchronise (Seafile, OneDrive, Dropbox, a NAS share). Each PC writes what it
logs there and reads what the others wrote. Follow the set-up order in
[Sync Across PCs](Sync-Across-PCs) — especially the identity step after copying
OpsLog to a second machine. For several operators logging at the same time, use
a shared MySQL logbook instead.

**Keep my contacts in step across my PCs** — turns the sync on. If OpsLog
cannot write in the chosen folder, the box goes back off with an error rather
than silently losing contacts. Off by default.

**This PC** — a friendly name for this machine (`shack`, `portable`…), used to
tell the PCs apart in the folder.

**Folder → Choose…** — the shared folder. It must be the **same** folder on
every PC. Never point it at the OpsLog data folder itself.

**State** (read-only) — this PC's identity, the **Last check**, how many changes
were **Sent** and **Received**, and the other PCs that have written to the
folder, with *new contacts waiting* when one has changes not yet taken.

**Synchronise now** — checks the folder at once instead of waiting for the next
automatic check. Only available when sync is on.

**New identity for this PC** — gives this machine a fresh identity. Needed when
OpsLog was copied from another PC (the copy carries the first PC's identity) —
OpsLog shows a warning when it detects two PCs writing under one identity. Do
not use it otherwise.

## Web Publishing

Writes your log as a file a website can show — a standalone HTML page or a CSV —
and can upload it. More in [Settings and Data](Settings-and-Data#web-publishing).

**Publish the log to a file** — master switch; the rest of the page appears
when it is ticked. Off by default.

### The file

**Format** — **HTML page** (one self-contained file with a sortable table,
nothing else to upload) or **CSV** (for a site that builds its own table).

**Output folder** / **Browse…** — where the local copy is written.

**File name** — the local file's name; empty gives `log.html` or `log.csv`.

**Page title** — the heading of the HTML page; blank uses your callsign.

**Last N QSOs** — how many of your most recent contacts are published (100 by
default).

**Refresh every** — minutes between automatic rewrites. **0** (default) means
only when a QSO is logged — enough for most stations. A timer is useful when
contacts arrive by other routes (imports, sync).

### Columns

**Choose columns…** — a searchable list of every QSO field, plus one column per
award holding the reference each contact counts for. Tick to add; the chosen
columns appear above the list in the order they will be published, and a click
on one removes it. The page is public: think twice about names, addresses and
e-mail.

### Upload

**Upload by FTP** — sends the file to your web server after each publish.
Leave it off if the output folder is already served or synchronised to the web.

**Protocol** — **FTP (not encrypted)**, **FTPS (FTP over TLS)** or **SFTP (over
SSH)**. Prefer FTPS or SFTP when your host offers them: plain FTP sends the
password in clear. Changing protocol updates the port if it was still the
default (21, or 22 for SFTP).

**Server / port** — your host's server name and port.

**User** / **Password** — the account on the server.

**Remote folder** — the folder on the server (e.g. `/www/log`).

**Remote file name** — the name on the server; empty uses the local file name.

**Server fingerprint** / **Forget** (SFTP only) — the server's key, recorded on
the first connection and checked every time after; an upload stops if it
changes. Click **Forget** only when you know the server was rebuilt.

**Publish now** — writes (and uploads) at once; the result or error appears
below, along with the last run.

**Test connection** — checks the upload settings without publishing.

## Database

Where your settings and your QSOs live. The background is in
[Profiles and Databases](Profiles-and-Databases).

**Hide the logbook address in the status bar** — the status bar then shows only
*MySQL* or *SQLite* instead of the server address or file path. Tick it before
screen sharing, streaming or recording video. Off by default.

### Settings database (settings + profiles)

Your settings and profiles — **not** your QSOs. The current file is shown, with
*(default)* or *(custom location)*. Changes to which file is used take effect
after a restart; OpsLog offers a **Restart OpsLog** button when needed.

**New database…** — starts a new, empty settings database at a place you choose.
Rarely needed: you start again from no settings.

**Open existing…** — uses another settings database file, e.g. one restored from
a backup or kept on another drive.

**Save a copy & switch…** — copies the current settings database to a new place
and uses the copy from then on. The usual way to move your settings to another
drive.

**Rename…** — renames the current settings database, keeping all your settings;
the old file is removed at the next launch.

**Compact** — gives back disk space left unused inside the file after large
deletions. Harmless; useful once in a while.

**Open folder** — opens the folder holding the file.

**Reset to default** (only with a custom location) — returns to the default
settings database location.

### Logbook

**Logbook** — **SQLite — local file** or **MySQL — shared server
(multi-operator)**, for the active profile. Switching applies at once. Below it,
OpsLog states the active backend, or warns when MySQL is selected but could not
be reached at start-up (it then runs on the local file).

With **SQLite**:

**New database…** — gives this profile its own logbook file. A new name creates
an empty logbook; useful for a visiting operator or a /P identity kept apart.

**Open existing…** — points this profile at an existing logbook file, with its
QSOs.

**Rename / relocate…** — renames or moves this profile's logbook file, carrying
its QSOs across.

**Compact** — reclaims unused space in the logbook file.

**Use the default logbook** (only with a dedicated file) — returns this profile
to the default logbook file.

With **MySQL** (see [Shared MySQL logbook](Profiles-and-Databases#shared-mysql-logbook-multi-operator)):

**Host** / **Port** (3306 by default) / **Database** / **User** / **Password** —
the connection to the shared server.

**Test & create database** — checks the connection and creates the database
and tables if they do not exist yet. Run it first.

**Connect & use** — saves the connection and switches this profile's logbook to
it. QSOs already in your local file are not copied across.

**Compact** — optimises the table on the server. It locks the table while it
is rebuilt, so the other operators wait: do it when nobody is on the air.

**Live on air (QRZ.com) → Save status.php…** — saves the small web page that
shows who is on the air, for your web server, with the host, database and user
already filled in (never the password — add it yourself). See
[Multi-Operator Live Status](Multi-Operator-Live-Status).

### Database Backup

All off by default. See also [Backups](Profiles-and-Databases#backups).

**Automatic backup when closing OpsLog (max once per day)** — on exit, saves a
copy of your logbook (an ADIF export when the logbook is on MySQL) and a
snapshot of your settings. Strongly recommended for a local logbook.

**Backup folder** / **Browse…** — where backups go. Empty uses the default
folder shown underneath. A folder on another disk or a synchronised folder
protects against a dead drive.

**Second folder (another drive)** — optional. Every backup is also written
there, with the same rotation, so the log survives the loss of one drive. If
that folder cannot be written (drive unplugged), the backup reports the error.

**Rotation (copies to keep)** — how many backups are kept before the oldest is
deleted (5 by default).

**ZIP backup (smaller file)** — compresses each backup. Worth it for a large
log.

**Back up on every exit (not just once a day)** — backs up at each close rather
than at the first close of the day. Useful if you close OpsLog several times a
day and want each session covered.

**Keep every backup (timestamped files)** — shown with the previous option. Each
exit writes its own dated file instead of overwriting the day's. Rotation still
applies, so raise it if you want a longer history.

**Back up now** — runs a backup immediately with the values on screen, and shows
where it was written. **Last run** shows when the last backup happened.

## Autostart

Launches other programs when OpsLog starts — WSJT-X, JTAlert, a rotator
program… Saved **per profile**, so each station profile can start its own set.

**Add program…** — picks the program to launch; its name is filled in from the
file.

**Launch at startup** (checkbox on each line) — untick to keep the program in
the list without starting it automatically.

**Name** — your label for it.

**Launch** — starts it now, to test. A program already running is not started
a second time.

**Remove** (bin icon) — removes it from the list.

**Program** / **Browse** — the program file; **Browse** picks another one.

**Arguments** — optional command-line arguments passed to the program (a
configuration name, for example). Leave empty if unsure.

**Close it when OpsLog closes** — closes the program when you quit OpsLog, but
only if OpsLog started it: a copy you opened yourself is left alone.

**Close them before OpsLog shuts down** — closes the programs marked above
*first*, before OpsLog drops the radio link. Tick it when those programs reach
the rig through OpsLog (WSJT-X on the shared CAT): otherwise they may pop up an
error box as the link disappears. Adds a short wait to each exit. Off by default.

## Keyboard shortcuts

The keys you can rebind. They work anywhere in OpsLog and belong to this
installation rather than to a profile.

| Group | Shortcut | Default |
|---|---|---|
| Radio | Next spot above the dial | Ctrl+↑ |
| Radio | Next spot below the dial | Ctrl+↓ |
| CW keyer | Keyer speed +2 WPM | Page Up |
| CW keyer | Keyer speed −2 WPM | Page Down |
| CW keyer | Between callsign and CW text | Alt+K |
| Rotator | Turn the antenna (short path) | Ctrl+F10 |
| Rotator | Turn the antenna (long path) | Alt+F10 |
| Entry and log | Wipe the entry | Alt+W |
| Entry and log | Import an ADIF file | Ctrl+O |
| Paper QSL (selected QSOs) | QSL sent = R (requested) | not set |
| Paper QSL (selected QSOs) | QSL sent = Y | not set |
| Paper QSL (selected QSOs) | QSL received = Y | not set |

**Key button** — click it, then press the new key or combination (Esc cancels).
A warning appears if the key is already used by another shortcut, or if it is
an F key — with the CW or voice keyer on, F keys send macros.

**Remove** (×) — leaves the shortcut without a key.

**Back to the default** (↺) — restores that shortcut's default key.

**All back to the defaults** — restores every shortcut.

The paper QSL shortcuts act on the QSOs selected in the list — handy for
marking a stack of cards in one go.

**Fixed keys** (listed for reference, not changeable): F1–F12 (keyer macros or
detail tabs), Ctrl+F1–F5 (detail tabs while a keyer is on), Esc (stop sending,
clear the entry), Ctrl+0 / Ctrl++ / Ctrl+− (zoom), Enter / Delete in the QSO
list, and the PTT key, set in Settings → Radio (CAT).

## Maintenance → Databases

The reference data OpsLog keeps on disk, one line each, with what it holds and
when it was last refreshed. More in [Settings and Data](Settings-and-Data#maintenance).

Every line has the same controls:

- **Update** — downloads the latest version now.
- **Auto** + **days** — refreshes it on its own once it is older than the
  number of days shown. On by default: every 7 days, every 30 days for the US
  counties and Japanese licences (large downloads that change slowly). Untick
  only if you want to control downloads yourself (metered connection, offline
  station).

| Line | What it is for |
|---|---|
| **Country file (cty.dat)** | callsign → DXCC entity, zones, continent. Keep it current: new prefixes and DXpeditions appear in it. |
| **Club Log country exceptions** | dated corrections for DXpeditions and odd callsigns, so a contact is credited to the right entity. |
| **LoTW users** | the list of stations using LoTW and when they last uploaded — the LoTW badge beside a callsign. |
| **Super Check Partial (MASTER.SCP)** | the known-active callsigns behind the partial-call and N+1 suggestions ([Logging Basics](Logging-Basics#super-check-partial--n1)). |
| **US counties (FCC ULS)** | same as the US Counties page below. |
| **Japanese licences (JA)** | same as the Japanese Licences page below. |
| **Russian districts (RDA)** | built in, nothing to download. |

### Club membership

**Club checkbox** (SKCC, FISTS, NAQCC, 10-10, PODXS 070, HSC…) — ticking a club
downloads its member list; from then on every callsign you type is looked up and
a member shows a badge with their number. Tick only the clubs you chase. Each
ticked club gets its own **Update** and **Auto** controls. Details in
[Club membership](Settings-and-Data#club-membership).

**Write into SIG / SIG_INFO** — one club whose membership is written into each
QSO with a member (e.g. `SIG=SKCC`, `SIG_INFO=12345`). Only one, because a QSO
has one pair of these fields; *nothing* (the default) writes nothing. Fields you
filled yourself are never overwritten.

### Your own lists

**Add a list** — adds any club that publishes a member file. For each list:

- **Code** — what the badge shows (`FOC`, `CWOPS`…).
- **Club name** — for this page.
- **Address** — the URL of the member file.
- **separator** — `,` `;` `|` tab or space, as used in the file.
- **callsign col.** / **number col.** — which columns hold the callsign and the
  member number, counted from 1; number 0 if the club has no numbers.
- **first line is a header** — tick when the file starts with column names.
- **Bin icon** — removes the list.

### Award reference lists

One line per award whose reference list has an online source (others are
shipped or edited by hand), with the same **Update** and **Auto** controls.
Keep them current so new parks, summits or islands are recognised. See
[Awards](Awards).

## Maintenance → US Counties

Resolves a US callsign to its county and grid square offline, from the FCC
licence database (for USA-CA and other county awards). See [Awards](Awards).

**Download** / **Update** — fetches the FCC database (about 150 MB, stored
locally), with a progress bar. Needed once before anything else on this page
works; worth it only if you chase US counties or want county and grid filled
for US contacts. A warning asks you to download it again if your copy predates
a correction (Connecticut counties).

**Fill missing counties** — goes through your existing US QSOs and fills county,
state and grid where they are empty. Only blanks are filled; nothing you entered
is changed. Run it after the first download or after importing an old log.

## Maintenance → Japanese Licences

Resolves a Japanese callsign to its prefecture and JCC/JCG number offline, from
the Japanese licence register.

**Download** / **Update** — fetches the licence register, with a progress bar.
Worth it if you chase JCC/JCG or work many JA stations.

**Fill Japanese QSOs** — fills prefecture and JCC/JCG on existing Japanese QSOs
that lack them. Only blank fields are filled. Available once the register is
downloaded.
