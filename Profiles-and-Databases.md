# Profiles and Databases

> 🇫🇷 Cette page en français : **[Profils et bases de données](Profiles-and-Databases-fr)**

## Profiles

Every setting in OpsLog is **per-profile**: station identity, CAT, lookup, QSL
defaults, awards display, antennas, and which logbook to use. Create one profile
per callsign / station / event.

The **pill in the top bar is the station switcher** — click it and pick a
profile. It shows the active profile's **name**, not its callsign: every profile
of one operator has the same callsign, so the name is the only thing that tells
"Main" from "Remote". The callsign and the locator are in the tooltip. Managing profiles is at the bottom of that list (and in Settings).

## Two separate databases

Since 0.21.0 the settings and the QSOs live in **separate files**:

| Store | What | Where |
|-------|------|-------|
| **Settings database** (`settings.db`, or `opslog.db` on older installs) | settings, profiles, rigs/antennas, cluster nodes, lookup cache, award lists, QSL templates | always the **local SQLite** file under `data/` |
| **Logbook** (`logbook.db`) | your QSOs | where the active profile points — a local SQLite file **or** shared MySQL |

Keeping the settings local means the UI is instant even when the logbook is a
far-away MySQL server. Settings → Database shows the two as separate sections,
with an *Open folder* shortcut; a logbook file can be **renamed or relocated**
(its QSOs move with it), and the status bar names the **logbook** file — that
is the one to back up.

A profile can point at its **own logbook file** — ideal for a visiting
operator, whose contacts stay out of your log without touching your settings.

**Portable**: paths inside the OpsLog folder are stored relative to it, so
moving the whole folder to another drive or PC loses nothing.

## Shared MySQL logbook (multi-operator)

Point a profile's logbook at a **MySQL** database so several operators run **one
log** — e.g. a multi-op special-event call. Configure the host / database /
credentials in the profile's database settings.

- The database and tables are converted to **utf8mb4** on connect, so Cyrillic
  or Polish characters from a QRZ lookup store correctly even when the hosting
  panel created the database as latin1.
- Switching to a profile whose MySQL is unreachable shows a clear warning
  instead of silently staying on the previous logbook.

### When the shared database goes away

A remote MySQL can disappear mid-session — the NAS reboots, the line drops, the
host throttles. **No QSO is lost, and nothing has to be retyped.**

A contact that cannot reach the database is written to a local emergency file
instead, and the entry strip says so: *database unreachable — QSO saved
locally*. A small box shows how many are waiting, with **Retry now** if you do
not want to wait. It covers a QSO typed by hand and one arriving over UDP from
WSJT-X, JTDX or MSHV alike.

When the database answers again, the waiting contacts are **replayed
automatically**, and the replay is safe to run twice: a QSO already in the
logbook is not duplicated. The box empties and says how many were added.

This is a safety net for an outage, not a synchronisation layer: two stations
logging offline into the same shared database each keep their own queue, and
both arrive when it comes back.

This is also what powers [[Multi-Operator Live Status]].

## When the database cannot be reached

On a shared MySQL the network is on the critical path of every write: lose it
and you cannot log at all. There is a net under that, and it is deliberately
a small one.

A contact whose write fails **because the database is unreachable** is parked
in a local ADIF outbox, `opslog-pending.adi`, in your data folder. Logging
carries on as normal — the entry clears, the contact is saved, and the banner
says how many are waiting. Every fifteen seconds OpsLog tries the database
again; when it answers, the outbox is replayed into the logbook and the file is
**archived with a timestamp** rather than deleted, so there is always something
to go back to.

The replay is **idempotent**: each parked contact carries a queue id, so a
replay interrupted halfway and run again does not log anything twice.

**It only ever pushes your own contacts.** No mirror, no pull, no merge — that
is what keeps it small enough to trust. While you are parked you do not see
the other operators' contacts, and *worked before* does not know about your own
pending ones; they are listed separately instead.

A write that fails for any OTHER reason — a duplicate, a bad field — is reported
as the error it is. The net is for the network, and pretending a rejected
contact was saved would be worse than losing it.

> This is a MySQL matter. A local SQLite logbook cannot go offline, so none of
> it applies.
## Backups

Optional **database + ADIF backup at shutdown** (Settings → Backup). Regardless,
copying the `data/` folder backs up your settings and local logbook. See
[[Settings and Data]].

By default each exit **overwrites the day's** backup file. **Keep all** instead
writes a separate `opslog-YYYY-MM-DD-HHMMSS.db` every time, so several exits in
one day are several files. Rotation still keeps only the newest N — raise that
number if you want more history.

## What follows the active profile

Every setting is per profile, station hardware included. Switching profile
reconnects the **CAT link**, the **amplifiers**, the **motorized antenna**, the
**Antenna Genius** and the **tuner** using the new profile's settings — so an
operator with, say, an SPE on COM9 for HF and another on COM10 for 6 m gets the
right one by switching profile, with no visit to Settings.

The Winkeyer is deliberately left alone: you connect it explicitly.
