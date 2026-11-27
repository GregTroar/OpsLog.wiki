# Settings and Data

> 🇫🇷 Cette page en français : **[Réglages et données](Settings-and-Data-fr)**

## Where everything lives

A `data/` folder holds everything OpsLog writes:

- **Settings database** (SQLite): settings, profiles, rigs/antennas, cluster
  nodes, lookup cache, award lists, QSL templates. Always local.
- **Logbook** (`logbook.db`, SQLite): QSOs, when the profile logs locally.
- `data/qsl/templates/…` — QSL card templates and their photos.
- `data/qsl/outbox/…` — sent QSL card JPEGs.
- Recordings folder (configurable) — per-QSO WAV/MP3.
- Backups, diagnostic logs.

Paths are stored **relative to the folder**, so the whole OpsLog directory can
move to another drive or PC. Back up your setup by copying `data/`. See
[[Profiles and Databases]] for local-vs-MySQL logbooks.

### Where that folder is

| | |
|---|---|
| **Windows** | beside `OpsLog.exe`; if that folder is read-only, `%LOCALAPPDATA%\OpsLog` |
| **Linux** | beside the binary; if that folder is read-only (a `.deb` installs into `/usr/bin`), `~/.local/share/OpsLog/data` |
| **macOS** | always `~/Library/Application Support/OpsLog/data` |

Beside the program is the **portable** layout, and it is the one to prefer: the
folder travels with the logbook. It is skipped when the place cannot be written
to, and on macOS it is never used at all, because "beside the binary" there means
*inside the application bundle*, which a rebuild or a drag into Applications
would take away with it.

**The exact path is printed in the log at startup**, which is the answer to
"where is my data" on any machine. See [[Platforms]].

## Settings map

The Settings window has four groups in its left-hand tree. Each line below is
one section, in the order the tree shows them.

### Finding a setting: the search box

At the top of the tree, **Search settings…** narrows it as you type. It matches
a section's name **and what its panel says**, so you can type the word you are
looking for rather than guess where it lives: `baud` finds Rotators and CAT
Interface. The groups holding a hit open by themselves; clear the box to get the
whole tree back. *Nothing found* means no panel uses that word.

### User Configuration

| Section | What it configures |
|---------|------|
| **Station Information** | your station, operator and owner callsigns, name, grid, country, zones, address, and your own SOTA / POTA / IOTA / WWFF / SIG — stamped as MY_* on each QSO |
| **Profiles** | create, duplicate, delete and activate station profiles ([[Profiles and Databases]]) |
| **Operating Conditions** | your rigs and the antennas on each, per band — fills MY_RIG and MY_ANTENNA ([[Getting Started]]) |
| **Band Plan** | band edges and mode segments per IARU region, and whether the mode follows the frequency ([[CAT Control]]) |
| **Satellites** | your satellite antenna site, pass predictions, element updates and the rotator that tracks ([[Satellites]]) |
| **Confirmations** | the QSL / eQSL / LoTW status every new QSO starts with ([Default confirmation statuses](#default-confirmation-statuses)) |
| **Awards** | which awards you track, and the Russian districts (RDA) list ([[Awards]]) |
| **External Services** | QRZ.com, Club Log, HRDLog.net, eQSL, LoTW, Cloudlog/Wavelog, CRX Cloud, DXNode, HAMLOG.online, HamQTH, POTA and OpsLog On Air, each with its own upload timing ([[QSL Management]] · [[OpsLog On Air]]) |

### Software Configuration

| Section | What it configures |
|---------|------|
| **General** | language, date and frequency display, IARU region, theme, Main-view panes, Super Check Partial, digital-modes grouping, update check and beta code, password encryption, ClubLog exceptions and Most Wanted ([[Security]]) |
| **Appearance** | row colours by QSL status, alternate row colours, the entry strip at the bottom, band/mode matrix colours, LoTW users on the band map |
| **E-mail (SMTP)** | the mail server, and the messages for recordings and OpsLog QSL cards ([[QSL Management]]) |
| **Callsign Lookup** | QRZ.com / HamQTH as Primary and Failsafe, display options, the lookup cache |
| **Lists → Bands** | the bands the interface offers ([below](#bands-and-modes-your-lists-everywhere)) |
| **Lists → Modes & Default RST** | the modes offered, their default RST, and the RST lists ([below](#bands-and-modes-your-lists-everywhere)) |
| **DX Cluster** | telnet nodes (the first enabled one is the master), band-opening watch ([[DX Cluster and Spots]]) |
| **DXHunter** | what you hunt — new or unconfirmed, POTA, SOTA, counties, prefixes, states, zones, grids — plus Chase new, the PSK Reporter analysis, the watch list and auto-call ([[Digital Modes and GridTracker]]) |
| **Connections** | inbound and outbound UDP, and custom messages on band change, QSO, rotator or lookup ([[Connections]]) |
| **ADIF → ADIF Monitor** | ADIF files and drop folders watched for QSOs logged by other programs (fldigi, N1MM, VarAC), imported as they appear |
| **ADIF → ADIF POST** | web endpoints each logged QSO is posted to as ADIF |
| **Sync Across PCs** | the shared folder your PCs exchange contacts through ([[Sync Across PCs]]) |
| **Web Publishing** | your log as an HTML page or CSV, optionally uploaded ([below](#web-publishing)) |
| **Database** | the settings database and this profile's logbook (SQLite or MySQL), rename, relocate, compact, and the backup at shutdown ([[Profiles and Databases]]) |
| **Autostart** | programs launched with OpsLog, and optionally closed with it |

### Maintenance

| Section | What it configures |
|---------|------|
| **Databases** | the reference data on disk — cty.dat, Club Log exceptions, LoTW users, MASTER.SCP, US counties, Japanese licences, RDA — each with its date, an **Update** button and an **Auto** refresh; and [club membership](#club-membership) |
| **US Counties** | download the FCC ULS database, and fill county, state and grid on existing US QSOs ([[Awards]]) |
| **Japanese Licences** | download the Japanese licence register, and fill prefecture and JCC/JCG on existing Japanese QSOs |

### Hardware Configuration

| Section | What it configures |
|---------|------|
| **CAT Interface** | radio backend and connection, CAT sharing, the remote station link ([[CAT Control]] · [[Remote Station]]) |
| **Rotators** | one or several rotators: type, connection, range, dial ([[Maps and Antennas]]) |
| **CW Keyer** | keyer engine, ESM, macros, speed following ([[Audio and Keyers]]) |
| **microHAM** | keyer memories through the microHAM Router control port — Windows only |
| **Ultrabeam / Steppir** | motorised antenna control ([[Maps and Antennas]]) |
| **Antenna Switches** | Antenna Genius (4O3A) or qro.cz Easy Controller ([[Amplifiers and Switches]]) |
| **Antenna Tuners** | Tuner Genius XL ([[Amplifiers and Switches]]) |
| **Amplifiers** | one or several amplifiers — PowerGenius XL, SPE Expert, ACOM, Elecraft KPA, OM Power, RF2K-S ([[Amplifiers and Switches]]) |
| **Power Supplies** | a Modbus RTU bench supply on a serial port ([[Amplifiers and Switches]]) |
| **Wattmeters** | TelePost LP-100A or MetroPWR FX773 / FX775 ([[Amplifiers and Switches]]) |
| **FlexRadio** | per-band antennas and power, panadapter width per mode, spot colours — only shown when CAT is a Flex ([[FlexRadio]]) |
| **Relay Auto-Control** | Station Control relays switched by frequency, band, time or azimuth ([[Amplifiers and Switches]]) |
| **Audio Devices** | sound cards for the voice keyer, recorder, monitor and remote link, PTT, levels ([[Audio and Keyers]]) |
| **CW Decoder** | the receiver audio input and decoding mode ([[Audio and Keyers]]) |
| **Digital modes** | OpsLog's own FT8/FT4/FT2, WSPR, RTTY and PSK decoder and transmitter: audio in and out, PTT ([[Digital Modes in OpsLog]]) |

## Appearance & language

Fourteen themes — light ones (Warm, Cool, Sage, Nordic, Sahara), dark ones
(Dim slate, Warm, Graphite, Indigo, Ocean, Plum, DXHunter, DXHunter orange) and
High contrast — plus **Auto** (follows the OS), in **Settings → General →
Theme**; fresh installs start in Graphite dark.

The interface comes in **English, French, German, Spanish and Dutch**: five
flags at first launch, and the same five under **Settings → General →
Language**, which switches at once. A string not yet translated shows in
English. The *What's new* notes and this wiki are English and French only;
**Help → Manual (the wiki)** opens the French wiki in a French interface and the
English one otherwise.

**Ctrl + wheel**
zooms the whole UI (remembered; Ctrl+0 resets). The window title bar is drawn
by OpsLog — drag the top bar to move, double-click to maximise — and the window
reopens on the screen it was closed on.

## UDP integrations

- **Inbound**: WSJT-X / MSHV / JTDX QSO logging and status (unicast or
  multicast), and DXHunter remote-call packets (fills the callsign, tunes the
  rig when the packet carries `<FREQ>`/`<MODE>`).
- **Outbound**: the current frequency to **PstRotator**, radio info in **N1MM
  `RadioInfo`** format, or an **ADIF record on each logged QSO**.

## Other

- **Autostart** external programs (WSJT-X, JTAlert, rotator control…) at
  launch, skipping any already running.
- **Update check** at startup, when opening Help → About, and every 5 minutes.
  A "What's new" summary appears on the first launch after each update.
- **Help → Send log to F4BPO** (shown when SMTP is configured) e-mails the
  diagnostic logs straight to the developer.
- **Anonymous usage telemetry** — a once-a-day heartbeat (random install ID +
  version + OS; no callsign or QSO data). Opt out in Preferences.
- **LoTW user list** — downloads ARRL's public list of LoTW users and their
  last-upload date, which is what puts the colour-coded LoTW badge beside a
  callsign: green under a week, amber one to four weeks, red over thirty days.
- **Web publish** — writes your log as a file for a website, kept locally and
  optionally uploaded. See [Web publishing](#web-publishing) below.
- **Sync Across PCs** — point every OpsLog at the **same** folder, one your PCs
  already synchronise (Seafile, OneDrive, Dropbox, a NAS share). Each machine
  writes what it logs there and reads the others'. The databases themselves are
  never shared, so this is not a substitute for the MySQL logbook
  ([[Profiles and Databases]]). Setting it up, in order, and the one folder you
  must never synchronise: [[Sync Across PCs]].
- **QSL sent via** — older OpsLog versions, and many ADIF imports, stored the
  *sending method* (bureau, direct, electronic) in the field where the QSL
  **manager** belongs. OpsLog offers once to move those to the proper
  `QSL_SENT_VIA` field.

## Web publishing

**Settings → Web Publishing** turns your log into a file a website can show, and
tick **Publish the log to a file** to start it.

**The file**

- **Format** — an **HTML page** (one standalone file, nothing else to upload) or
  a **CSV**.
- **Output folder** and **File name** — where the local copy goes; the name
  defaults to `log.html` or `log.csv`.
- **Page title** — blank uses your callsign.
- **Last N QSOs** — how many of your most recent contacts go in (100 by
  default).
- **Refresh every** — in minutes; **0** means only when a QSO is logged.

**Columns** — **Choose columns…** opens a searchable list of every field a QSO
carries, plus **one column per award** — the built-in ones and those you made —
holding the reference that contact counts for. A new award is in the list the
moment it exists. Click a chosen column to remove it; the order shown is the
order in the file. Choose with care: the page is public, and the list includes
addresses and e-mail.

**Upload by FTP** — optional. **Protocol**: **FTP** (not encrypted), **FTPS**
(FTP over TLS) or **SFTP** (over SSH); then **Server / port**, **User**,
**Password**, **Remote folder** and **Remote file name**. With SFTP the
**server fingerprint** is recorded on first contact and checked every time
after; **Forget** clears it if the server's key really changed. **Test
connection** checks the settings without uploading anything.

**When it publishes** — when you log a QSO, OpsLog waits 15 seconds before
writing, so a run of contacts gives one upload rather than one per QSO; and on
the timer if you set one. **Publish now** does it at once, and **Last run**
shows when it last went out, or the error.

On the published HTML page, a click on a column header sorts the table, a
second reverses it and a third puts it back in the order it was published in.

## Club membership

Several clubs publish who belongs to them, and knowing it *before* calling is
the point: a SKCC number is what the other station is listening for, and a
10-10 number **is** the exchange. **Settings → Databases → Club membership.**

Tick the clubs you chase. Each one downloads on the spot, and from then on it
is refreshed with the other databases (same **Auto** box and interval). When
you type a callsign, every membership shows as a badge beside the country in
the **Stats (F1)** matrix, number included.

| List | What it carries |
|---|---|
| SKCC | the number with its class letter — 2C is Centurion, 3T Tribune, 9S Senator |
| FISTS | the number |
| NAQCC | the number and the operator's first name |
| 10-10 | the number |
| PODXS 070 | the number and the first name |
| HSC | **four clubs in one file** — HSC, VHSC, SHSC, EHSC — and a member's other and former callsigns, so a station using its second call is still recognised |

### Writing it into the log

ADIF has no "club" field. The pair that fits is **SIG** (special interest
group) and **SIG_INFO** (its detail), which is what the loggers that exchange
these numbers use — so pick **one** club in the *Write into SIG / SIG_INFO*
box and every QSO you log with a member of it is stamped `SIG=SKCC`,
`SIG_INFO=12345`. One, because there is one pair of fields: a station in four
clubs has to be filed under whichever you are chasing. Nothing is written when
you have filled either field yourself, and both have their own columns in the
QSO grid.

### Adding a club of your own

Any club that publishes a member file can be added without waiting for a new
version of OpsLog: **Your own lists → Add a list**.

- **Code** — what the badge says: `FOC`, `YLRL`, `CWOPS`…
- **Name** — for the settings page.
- **Address** — the file's URL. A Google Sheet works: use its
  `…/gviz/tq?tqx=out:csv&sheet=<name>` export address.
- **Separator**, **callsign column**, **number column** — open the file in a
  text editor, look at the first line, and count. Columns are numbered from 1;
  a 0 for the number means the club does not have numbers.
- **First line is a header** — tick it when the file starts with column names.

### What is kept on your disk

Only what the badge shows: callsign, club, number, first name. Some of these
rolls are the club's whole membership record — postal addresses, e-mail
addresses, real names — and a logging program has no business holding that, so
each file is reduced as it is downloaded and the original is not stored.

## Bands and modes: your lists, everywhere

Two list editors decide what the rest of the interface offers.

- **Bands** — pick the ones you actually use. The entry strip, the band-slot
  grid and the band-map switcher only show what is in the right-hand column, and
  the order there is the display order.
- **Modes** — the same, and anywhere the interface shows a mode picker it
  iterates that column. Selecting a mode in the entry form also fills **RST
  sent/received** from the defaults set here, unless you have already typed
  something.
- **RST lists** — the choices offered in the entry form's RST dropdowns, per
  mode family. One value per line (or space-separated); the first is the top of
  the list.

## Default confirmation statuses

The QSL / eQSL / LoTW / upload status every QSO starts with — for one typed in
by hand and for one auto-logged over UDP from WSJT-X, JTDX or MSHV alike. Leave a
field blank to keep that column empty on the QSO. See [[QSL Management]], which
explains why *sent = Yes* means a QSO is never uploaded.
