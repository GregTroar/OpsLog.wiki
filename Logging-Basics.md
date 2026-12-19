# Logging Basics

> 🇫🇷 Cette page en français : **[Bases du log](Logging-Basics-fr)**

## The entry strip

The entry strip logs a QSO from any `<input>` inside it — press **Enter** to
save. Fields: callsign, RST tx/rx, name, QTH, grid, band, mode, TX/RX frequency
(split), start/end time, comment and note.

- **Callsign** drives everything: the **flag**, offline DXCC resolution (country,
  CQ/ITU zones, continent) from `cty.dat` including `/MM` `/AM` `/B` and call-area
  handling (`/8`, `/W6`), plus **ClubLog** DXpedition date overrides.
- **Callsign lookup** (QRZ.com / HamQTH) fills name / QTH / grid and shows the
  photo and a QRZ.com tab. Configure it in Settings → Lookup. Portable calls
  (`/M`, `/P`) are looked up on the home call too.
- **No lookup account?** The name / QTH / locator are recovered from the **last
  time you worked the station**, and for US calls the offline **FCC (ULS)**
  database fills state, county and a 6-character grid as you type. A real
  QRZ/HamQTH hit still wins.
- For **Japanese** calls, the offline **licence register** fills the prefecture
  and the JCC/JCG number when those fields are blank, for the date of the
  contact. Download it in **Settings → Maintenance → Japanese licences
  (JCC / JCG)**; **Fill Japanese QSOs** there completes the contacts already in
  the log. A **ULS** or **JA REG** badge says a licence register knows the call.
- A green **NEW** badge appears on the County field (Info / F2) when the US
  county has never been worked.
- **ESC** clears the callsign (and stops CW).
- The small **padlock** beside **Comment** and **Note** keeps that field from one
  QSO to the next instead of clearing it — a comment that says SSTV, a note that
  says "solar power", true for the whole session. Only the lock is remembered
  across launches, never the text.
- A button in the top bar (**Hide the QSO entry and widgets**) puts the whole
  entry row away to give the log the room; the same button brings it back.
- **F1–F5** select the five tabs of the details panel — Stats, Info, Awards,
  Me, Extended — as the tab labels show. **While the CW keyer or the voice
  keyer is running**, F1–F12 send your macros instead, and the tabs move to
  **Ctrl+F1 … Ctrl+F5**. The labels keep reading F1–F5 either way, so the
  panel does not change size when you switch a keyer on.
- The frequency readout is **scroll-tunable**: roll the wheel over the
  hundreds / tens / units-of-kHz digit and the rig follows.

### Callbook lookup options

Settings → Lookup takes a **Primary** provider and an optional **Failsafe**,
consulted only when the Primary finds nothing or errors. *Test* checks the
credentials without saving them.

- Set **both to none** during a contest to skip the network entirely.
- **Successful lookups are cached** locally, so the same callsign is not fetched
  twice; the TTL is how long before a fresh query. With the cache off, every
  callsign is fetched each time it is typed — slower, and it counts against a
  QRZ.com daily quota.
- **Nickname** logs the name the operator goes by on the air rather than their
  registered first and last name, falling back to the full name when none is
  published. QRZ.com only: HamQTH already does this.
- **Show the photo** beside the worked-before matrix may noticeably slow lookups
  on a busy contest day.

## The band/mode matrix (Stats, F1)

Type a callsign and the Stats tab answers one question: **what do I still need
from this station and from its entity?**

The header is two lines. The first carries the badges — the entity, its
[ClubLog Most Wanted](DX-Cluster-and-Spots) rank, DX MARATHON, NEW BAND / NEW
MODE / NEW SLOT — and the second the counts: *so many QSOs with this entity, so
many with this call*. They are two lines because the badges come and go and the
counts must not be pushed off the row by them.

The grid below is your bands across and three mode rows down: **PH** (phone),
**CW**, **DIG** (digital). Click a cell to list the contacts behind it.

### What a colour means

Hover any cell and it says so in words. The key:

| Cell | Meaning |
|------|---------|
| **Green, bright** | this **callsign** is confirmed on this band and mode |
| **Green, soft** | this **callsign** is worked here, not confirmed |
| **Blue/violet, bright** | the **entity** is confirmed here, by another station |
| **Blue/violet, soft** | the **entity** is worked here, not confirmed |
| **Empty** | nothing worked on this band and mode |
| **Ringed** | the band and mode the entry strip is on right now |

Two small marks sit on top of a cell: a **dot** means this callsign was worked
here, and the **L** means the confirmation is on LoTW.

"Confirmed" means whichever sources you ticked in **Settings → DX Cluster →
confirmation sources** — an operator who does not count eQSL says so there, and
the matrix follows.

The colours themselves are yours: **Settings → Appearance**.

### When one prefix is two entities

The matrix answers for the entity of the call **in the entry strip right now**,
and a few prefixes are not always the same entity. 3Y0 is **Antarctica** — except
for the weeks of a Bouvet DXpedition, which the
[ClubLog exceptions](Settings-and-Data#clublog-exceptions) place on **Bouvet**
by date. So typing 3Y0 into the entry shows Antarctica, which is right for the
prefix and not what you wanted to check.

To look at the entity a CONTACT was filed under, start from the contact:

1. Clear the entry strip.
2. Go to **Recent QSOs** and search the callsign (`3Y0K`).
3. Click one of its contacts.

The matrix then answers for that QSO — Bouvet — because it is reading the entity
stored on the row rather than resolving the prefix again. The same route works
for any call whose entity was corrected by hand: the log remembers what you
decided, and clicking the contact is how you ask the log rather than the
prefix table.
### DX MARATHON

With the [DX Marathon](Awards#the-cq-dx-marathon) switch on (Settings →
Awards), the entity half of this panel answers over the **current year**
instead of over the whole log. An entity in your log since 2019 and not worked
since then shows as a **new one**, because that is what it is for an award that
starts again every 1 January — and the MARATHON badge says why the verdict
changed.

The per-callsign figure is left alone: *I have worked this station before* is
true whatever you are chasing, and it is what you want to know before calling a
dupe.

## Super Check Partial / N+1

Enable in Settings → General (downloads the community MASTER.SCP list). As you
type a call, a docked two-column widget shows known calls that **contain** what
you typed (Partial) and calls **one character away** (N+1) — click one to fix a
busted call.

## Editing a QSO

Double-click any row in **Recent QSOs** (or Worked-before) to open the full
editor — every ADIF field across tabs: QSO info, contacted station's details,
award refs, QSL info, contest, sat/prop, my station, and a generic **extra
fields** editor for any ADIF field not promoted to a column.

### Invalid QSO

On the editor's **QSL Info** tab, **Invalid QSO — counts for nothing** keeps the
contact in the log but takes it out of every award, the band/mode matrix and
worked-before (it writes ADIF `QSO_COMPLETE = N`). The contact stays listed,
struck through, in Recent QSOs and worked-before — that row is where the box is
unticked again. Only this box strikes a contact out: a QSL status of *Ignore or
invalid* (the `I` Log4OM writes for a service it does not use) does not.

## Bulk operations

Select rows in Recent QSOs (a **Select all** button takes every displayed row),
right-click:

- **Fix country & zones** from `cty.dat`, or **update from the callsign
  databases** (QRZ / ClubLog), with a progress bar.
- **Bulk edit field** — set one field across many QSOs: QSL/confirmation
  statuses *and dates*, my station, contest, propagation, contacted-station
  refs, comment, **gridsquare**, even the **frequency** (band recomputed,
  out-of-band values refused).
- **Send to** a QSL service, **export** selected / filtered to ADIF or Cabrillo,
  **delete** (optionally withdrawing the QSO from QRZ.com and Club Log —
  Settings → External services, off by default).

## Find duplicates

**Tools → Find duplicates** groups QSOs by same **call + band + mode** (optionally
same day or same minute) and lets you pick which to delete.

The **Confirmed** column shows a received QSL, LoTW or eQSL. The copy kept in
each group is the confirmed one, otherwise the oldest. With **Protect confirmed
QSOs** (on by default) a confirmed copy is locked and never deleted.

## Notes

- **Worked-before matrix** shows prior contacts with the entity per band/mode
  slot as you type.
- Award references are detected **live** as you enter a call — including from
  the QTH, name, comment or grid you typed (see [[Awards]]).
- The pill in the top bar is the **station switcher**: click it to change
  profile. It is labelled with the active profile's **name**, because every
  profile of one operator carries the same callsign; the callsign and the
  locator are in its tooltip.
- The **8 m** band (40 MHz) is known to OpsLog and is in the band plan.

## Manual entry — logging from paper

**Manual entry** holds the frequency, the band, the mode and both times, so you
can type a contact off a sheet of paper while the radio stays where it is. Switch
it off and everything follows the rig again.

## The Programs menu

The **Programs** menu lists the programs set up in **Settings → Autostart** for
the active profile: click one to start it (▶) or stop it (■) by hand. **Start
all** and **Stop all** act on the whole list, **Configure…** opens the settings.

## The widget strip, in your own order

The row of widgets beside the entry form — rotor, keyers, antenna switch,
amplifier, watch list and the rest — is reorderable: drag to rearrange it.

A widget you have switched **off keeps its place** and comes back where you left
it. The widgets travel as **one group**, so QSO entry and the F1-F5 panel go
before or after them rather than in among them.

## Lazy log — a paper log typed as lines

**Tools — Lazy log.** For a contest sheet, a friend’s report, an activation
written on a pad: what does not change between contacts is set **once** and
carried, and each line after that is a callsign and what was different about
it.

```
d 20200110
stationcall F4BPO
tx 20m USB
h 1933
+2 auto
G4POP
IW3HLI #JN65ER <559
```

Seven lines, two contacts, nothing typed twice. The syntax is Log4OM’s Lazy Log,
command for command, and the whole list is on the right of the window — click a
command to put its example in the box.

The left column is what the next line will inherit, and every box in it can be
**corrected by hand**: a command is a fast way to fill them, not the only way.
A line that was not understood is said under the box in red rather than
swallowed.

Nothing reaches the logbook until **Enter** has queued the contacts and the
save button sends them. Then each one goes through the ordinary logging path:
the entity, the distance, the county, the ClubLog exception, the award
references and the uploads all happen exactly as for a contact logged live.

| Key | |
|---|---|
| Enter | queue the line |
| Ctrl+S | log the queue |
| Ctrl+R | start the session over |
## The notice bar

The band between the entry form and the tabs is where the station reports what
it has just done: a **spot of your own callsign** (with the frequency the
skimmer heard you on, and the comment), an **ADIF file picked up** by the
monitor, an upload accepted, a failure.

The bar is in two halves: on the **left**, what the station has done — a file
written, an upload taken, something that failed; on the **right**, what the air
has said — a spot of your callsign, an entity confirmed. One of each can be
in front at a time, so an ADIF export does not wait behind three skimmer
spots.

Each shows for **five seconds** and then goes by itself; the next one on that
side replaces it. Nothing has to be closed by hand. The counter on the right
opens the **last hundred** of the session, with the whole text of each — which
is where a long failure from TQSL or Club Log is actually read.

What a contact was **worth** is said the moment it is logged — new DXCC,
new band, new mode, new slot — judged from the log a heartbeat before the
contact went into it, so the notice and the band map cannot disagree. The
day's count is marked at **10, 25, 50, 100** and on up.
It can be put away: the chevron at the right of the bar closes it, the
megaphone in the widget row brings it back. The choice travels with the
`data/` folder like the other panel switches.
Before 0.51.15 these were one line in the status bar, three seconds each: two
arriving together meant one was never seen, and there was no way to ask what it
said.
A **new DXCC confirmed** lights the bar up in gold and glows for a minute:
*New DXCC confirmed: VP6WR — Pitcairn I.* It is noticed by comparing the
entities credited before and after every confirmation import — a LoTW or QRZ
download, a Club Log or HAMLOG.online file — so it names the entity whatever
brought the credit in. Confirmed means what the DXCC tally means by it: LoTW
or a card.
## When the shared logbook stops answering

On a MySQL logbook, a contact logged while the database is unreachable is
**saved to a local file** instead, and nothing is lost: it joins the logbook
automatically as soon as the database answers again, whether it came from the
entry form or over UDP.

One thing to know while that is happening: **worked-before does not include
those QSOs**. They are not in the logbook yet, so a station you have just worked
can still show as new.

See also: [[Recent QSOs and Filters]] · [[Import and Export ADIF]]
