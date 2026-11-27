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
| **Settings database** (`settings.db`, or `opslog.db` on older installs) | settings, profiles, rigs/antennas, cluster nodes, lookup cache, award lists, QSL templates | always a **local SQLite** file — under `data/`, unless you chose another place in Settings → Database |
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

## A second profile with its own logbook

The usual case is one station and a second identity beside it: your home
callsign and the same callsign **/P**, a holiday QTH, a club call you borrow
for an event. You want its QSOs kept apart from your main log.

It is two steps, and the second one is the one people miss.

**1 — Create the profile.** Click the station pill in the top bar, then
*Manage profiles…* (the same panel is in Settings → Profiles).

- **New** gives you an empty profile: every field to fill in.
- **Duplicate** copies the selected profile with all its fields, and asks for a
  name. For a portable version of your own station this is the one you want —
  same rig, same antennas, same lookup account, so only the name, the locator
  and perhaps the power change.

Give it a name you will recognise in the switcher: the pill shows the **name**,
not the callsign, precisely because both profiles usually carry the same call.

**2 — Give it its own logbook.** This does not happen by itself. A profile
created at step 1 uses **the same logbook as before**, which is why a brand-new
profile shows exactly the same QSOs as your main one.

With the new profile **active**, go to Settings → Database, and in the
**Logbook** section (the lower one) choose *Choose a dedicated file…*. Name the
file — `portable.db`, `F4NJP-P.db`, whatever you will recognise — and that is
it: from then on this profile logs into that file alone, and switching back to
your main profile brings your main log back. *Use the default logbook* undoes
it at any time.

Two profiles can also **share** one logbook on purpose: leave the new one on
the default. A contest profile with different exchange settings but the same
log is a perfectly good reason to.

> ### Not the settings database
>
> The **Settings database** section, above the logbook, is a different thing:
> it holds your settings and the list of profiles, and *not one QSO*.
>
> *New database…* there creates an **empty** one — no profiles, no settings,
> nothing. It is not how you separate two logs, and after the restart it looks
> exactly like having lost everything.
>
> Nothing is actually deleted: your old file is still on disk, and **Reset to
> default** puts you back on it. To separate QSOs, stay in the **Logbook**
> section below.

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

### Chat between operators

On a shared MySQL logbook a **chat** button (a speech bubble) appears in the top
bar, with a count of unread messages. It opens a **Chat** panel where every
operator on the same log can write to the others, and an **Online** list of who
has OpsLog open on it. The database itself carries the messages — each OpsLog
checks it for new ones every few seconds — so there is no extra server to set
up. An operator silent for two minutes drops off the online list.

Chat only exists on a MySQL logbook: on a local SQLite log there is nobody else
to talk to, and the button does not show.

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

### A settings database on a drive that is not ready

If you put the **settings database** on a synced folder, a network share or a
USB disk, that drive may not be there yet in the first seconds after Windows
starts — and OpsLog launched at logon can get there first. OpsLog now **waits up
to 20 seconds** for the file to appear. If it still cannot be reached, OpsLog
runs **this one session** on its default database and says so on screen; it
**never forgets** where your database is, so nothing is lost and the next launch
tries your file again. Restart OpsLog once the drive is available.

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
