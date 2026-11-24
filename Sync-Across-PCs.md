# Sync Across PCs

One operator, two machines — a shack PC and a laptop, say — and one log that
follows you from one to the other.

**Settings → Sync Across PCs.** Each OpsLog writes what it logs into a folder
your PCs already synchronise, and reads what the others wrote there. Contacts
travel; the databases themselves never leave their machine.

> Several *operators* sharing one logbook at the same time is a different
> problem with a different answer: a shared MySQL logbook, in
> [[Profiles and Databases]].

## Do it in this order

The order matters. Setting the sync up before the station is configured means
doing the whole configuration twice.

### 1. Configure one OpsLog completely

Pick the PC you use most and finish the job there: profile and callsign, radio
and CAT, antennas, keyer, cluster, online services, award lists, column layout,
macros. Log a few contacts and check that everything behaves.

Everything below copies that work to the second machine, so anything still
missing here is work you will do twice.

### 2. Copy the folder to the second PC

Copy the **whole OpsLog folder** — `OpsLog.exe` *and* the `data/` folder beside
it — to the second PC. A USB stick, a network share, anything.

That is all there is to an installation: paths are stored relative to the
folder, so the copy starts up on the other machine already configured, with the
same profile, the same radio settings and the same log.

Close OpsLog on the first PC before copying, so the databases are not copied
mid-write.

### 3. Give the second PC its own identity

**This is the step the copy makes necessary.** The settings database carries the
machine's identity, so the copy arrives wearing the first PC's name — and two
machines writing to the sync folder under one identity cannot tell their
contacts apart.

On the second PC: **Settings → Sync Across PCs → New identity for this PC**.
The *This PC* line changes, and from then on the two machines are distinct.

OpsLog notices the clash on its own and says so — *Another PC is writing with
this same identity — the settings database was copied. Give this PC a new one.*
If you see that line, this is the step you skipped.

### 4. Point both at the same folder

On each PC: tick **Keep my contacts in step across my PCs**, then **Choose…**
the folder. The same folder on both, one your PCs already synchronise —
Seafile, OneDrive, Dropbox, a NAS share.

**Synchronise now** forces a check; the panel shows the last check, what was
sent, what was received, and the other PCs that have written there.

## Never sync the OpsLog folder itself

> Put the **sync folder** inside OneDrive / Dropbox / Seafile.
> Never the **OpsLog folder**.

This is the one mistake that costs a logbook, and it looks like the clever
shortcut: if the whole OpsLog folder were synchronised, surely everything would
follow at once?

It does not, for two reasons:

- **The databases are open files.** OpsLog holds its SQLite files open and
  writes to them continuously, with a write-ahead log (`.db-wal`) and a shared
  index (`.db-shm`) beside each one. A sync client copies those three files
  whenever it feels like it, and a copy taken mid-write is not a database — it
  is three files that no longer agree with each other.
- **Two PCs would write the same file.** The sync client has no idea what a
  database transaction is. It sees two newer versions of the same file and
  resolves the conflict the way it resolves a conflict in a spreadsheet: one
  wins, or you get `logbook (conflicted copy).db`. Either way contacts are gone.

The sync folder has none of that: OpsLog writes small, complete, append-only
change files, one per machine, and never edits a file another PC owns. That is
exactly the kind of thing a sync client handles well.

So keep the OpsLog folder on a local disk — `C:\OpsLog`, or wherever — and let
only the sync folder live in the cloud.

## What travels and what does not

| | |
|---|---|
| **Contacts you log** | yes — that is what this is for |
| **The databases** | no, each PC keeps its own |
| **Settings, profiles, macros, layouts** | no — they arrived with the copy in step 2, and after that each PC is on its own |

Change a setting on one machine and it stays there. Where you want both to
change, change both — or redo step 2 when the drift gets tiresome, after
closing OpsLog on both sides.

## When something looks wrong

| What you see | What it means |
|---|---|
| *Another PC is writing with this same identity* | Step 3 was skipped on the copied machine. Give it a new identity. |
| *No other PC has written to this folder yet* | The other PC has not reached the folder: it is not enabled there, points at a different folder, or your sync client has not pushed it across. |
| Contacts waiting | The folder has changes this PC has not taken yet. **Synchronise now**, or wait for the next check. |

See also [[Settings and Data]] (where the data folder lives) and
[[Profiles and Databases]] (the shared MySQL logbook).
