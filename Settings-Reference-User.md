# Settings reference — User

> 🇫🇷 Cette page en français : **[Référence des réglages — Utilisateur](Settings-Reference-User-fr)**

The first group of the Settings sidebar: who you are, what you operate with, and
where your contacts go once logged. Back to the [Settings reference](Settings-Reference).

Almost everything here belongs to the **active profile**. A blue note at the top
of several panels ("Saved for profile …") reminds you which one you are editing;
switch profile to edit another identity. See [Profiles and Databases](Profiles-and-Databases).

---

## Station information

Your own station, stamped on every QSO you log (the ADIF `MY_*` fields). The panel
always edits the **active** profile. A value is only written into a QSO when that
QSO does not already carry one, so an imported contact keeps its own data.

**Station callsign** — The callsign you transmit (ADIF `STATION_CALLSIGN`). This
is the one that matters for uploads, LoTW and awards. Always fill it in.

**Operator callsign** — Who is at the microphone or key (ADIF `OPERATOR`). Fill it
when you operate under someone else's call (club station, special event); leave
it equal to the station callsign at home.

**Owner callsign** — The legal owner of the station (ADIF `STATION_OWNER`). Only
differs at a club station or a remote set-up; leave blank when it is the same as
the station callsign.

**My name** — Your first name. It is stamped on each QSO and used as the
signature on QSL cards. Optional.

The fields below are **auto-filled from the callsign** and stay editable — correct
them when the automatic guess is wrong for you (a portable call, a callsign
shared by two entities, a zone split by a border).

**My grid** — Your Maidenhead locator. Used for distance and bearing to the other
station, the maps, satellite pass predictions, and stamped on each QSO. Give at
least six characters (e.g. `JN18BU`) for a useful map.

**My country** — The DXCC entity name of your station. Normally filled for you.

**DXCC #** — The numeric DXCC code of your entity. Leave the automatic value
unless it is wrong.

**CQ zone** / **ITU zone** — Your zones. Check them if your country spans several
zones: a wrong zone is a classic reason for TQSL to refuse a whole batch (see
[QSL Management](QSL-Management)).

**Latitude** / **Longitude** — Your exact position in decimal degrees. Leave them
empty and they are worked out from your grid (or from the entity if there is no
grid); fill them only if you want a more precise position than the locator.

**State / pref** — Your state, province or prefecture (US state, Canadian
province, Japanese prefecture…). Needed for US/Canadian/Japanese awards and
asked for by TQSL in those countries; leave empty elsewhere.

**County** — Your county (US counties, or the equivalent in your country). Leave
empty if it does not apply.

**Street address**, **Postal code**, **City** — Your postal address, stamped on
each QSO. Optional; fill them if you want your address carried in the log and
in ADIF exports.

**SOTA ref** — The summit you are activating (e.g. `F/AB-001`). Fill it only for
the duration of an activation, then clear it — otherwise every later QSO claims
the summit.

**POTA ref** — The park you are activating (e.g. `FF-1234`). Same rule as SOTA:
set it for the activation, clear it after. A separate profile per activation
avoids forgetting.

**IOTA (my island)** — The IOTA reference of the island you operate from
(e.g. `EU-005`). Leave empty on the mainland.

**WWFF (mine)** — The WWFF area you activate (e.g. `FFF-0123`). Like SOTA and POTA,
only during an activation.

**SIG** / **SIG info** — A special-interest programme and your reference in it
(e.g. SIG `WWFF`, info `FFF-0123`), for programmes that have no dedicated field.
Leave empty if you do not take part in one.

---

## Profiles

A profile is a complete operating identity: callsign, station details, hardware,
uploads and logbook. Create one per callsign, location or event. Full
explanation in [Profiles and Databases](Profiles-and-Databases).

**Configuration ID** — The profile you are looking at. Choosing one here does
**not** activate it; it only selects it for the buttons below. The active one is
marked "(active)".

**Description** — The profile's name, shown in the station switcher of the top
bar. Rename it here; the change is saved when you leave the field. Give each
profile a name that tells them apart ("Home", "Remote", "Contest") — they often
share the same callsign.

**New** — Creates an empty profile. Use it for a genuinely different station;
everything has to be configured from scratch.

**Duplicate** — Copies the selected profile with all its settings. The quickest
way to build a portable or contest profile from your home one, then change only
what differs.

**Set active** — Makes the selected profile the active one. New QSOs use its
station details, and the radio, amplifier, antenna and tuner links reconnect with
its settings.

**Delete** — Deletes the selected profile and all its settings (asks first). The
last profile cannot be deleted.

---

## Operating conditions

Your rigs and the antennas on each one, per band. The default antenna of a band
fills **MY_RIG**, **MY_ANTENNA** and the transmit power on each QSO logged on that
band, including imported contacts that lack them. Leave this empty and nothing is
stamped (unless the connected radio names itself). See also
[Getting Started](Getting-Started).

**Add rig** — Creates a new rig (station) entry. Add one per transceiver or
transceiver + amplifier combination you log with.

**Rig name** (pencil to edit) — The name written as MY_RIG on each QSO, e.g.
"IC-7610" or "K3 + KPA500".

**Power (W)** — The transmit power stamped on QSOs logged with this rig. Leave
empty if you prefer to type the power yourself or if it varies.

**Antenna** (button on a rig) — Adds an antenna to that rig.

**Antenna name** (pencil to edit) — The name written as MY_ANTENNA, e.g. "Hexbeam"
or "80 m dipole".

**Band ticks** — Tick the bands each antenna covers. Only the bands from your
band list are offered.

**Set / Default** (star) — Makes this antenna the default for that band. There is
one default per band across all rigs of the profile: setting it here unsets it
elsewhere. The default decides which rig, antenna and power fill the QSO.

**Delete** (bin) — Removes a rig with all its antennas, or a single antenna (asks
first).

---

## Band plan

The table that decides which mode a frequency belongs to: the shading on the band
maps, the mode shown for a cluster spot, and the mode the radio is switched to
when you click one. The table edited is the one of your **IARU region**, which is
chosen in Settings → General. Full explanation in [CAT Control](CAT-Control).

**The mode follows the frequency — OpsLog and the radio** — With it on, tuning
into a segment switches the mode in OpsLog **and on the radio**. **Off by
default.** Turn it on if you like the dial to choose CW/SSB/digital for you; keep
it off during a contest, where stations spread well outside their segments. A
mode you pick by hand always wins.

**Except on:** — Appears when the switch above is on. Click bands to exclude them
from mode following, e.g. a band where you work mostly outside the usual
segments.

**Band buttons** — Choose the band to edit.

**my bands / all bands** — By default only the bands from your band list are
shown; this toggles the rest in. The plan itself always covers every band, since
spots come from bands you do not have.

**Band edges** — The lower and upper edge of the band, in kHz. Adjust them to
your licence.

**Mode** — The mode of a segment. Offers the standard plan modes plus every mode
from your own mode list. "— none —" leaves that stretch without a mode.

**From (kHz)** — Where the segment starts. A segment runs until the next one
starts, so changing a "from" moves exactly one boundary. Rows re-sort when you
leave the field.

**To (kHz)** — Read-only except on the last row, where it is the top of the band
(the same figure as the right-hand "Band edges" box).

**↑ / ↓** — Swap this segment's mode with the one above or below, leaving the
boundaries in place. Use it to fix two modes listed the wrong way round.

**×** — Removes the segment.

**Add a segment** — Adds a row half-way up the last segment, ready to be moved
by typing its start frequency.

**Save** — Saves the plan. Nothing changes elsewhere until you save; "not saved
yet" shows pending edits.

**Reset region N** — Puts this region back to the plan OpsLog ships. The other
two regions are untouched. Use it if your edits went wrong.

---

## Satellites

Where your satellite antenna is, the satellites you care about, and the rotator
that follows a pass. Full explanation in [Satellites](Satellites).

### Orbital elements

**Fetch now** — Downloads fresh orbital elements (Celestrak's amateur list). The
line beside it says how many satellites are known and how old the elements are.
They are kept on disk, so the tab works without internet.

**Fetch fresh elements at startup when they are more than three days old** —
Keeps the elements current without thinking about it. Leave on unless the PC is
offline or you prefer to update by hand.

**Paste elements…** / **Add these** — Adds elements for a satellite no feed carries
yet (a new launch). They are stored separately and survive every refresh.

### Satellites to follow

**Available / Followed** — Click a satellite to move it between the two columns.
Followed satellites are the ones shown in the Satellites tab and the pass list.
Follow none and every satellite with both elements and a frequency plan is shown.

**Add all** / **Clear** — Follow everything, or nothing.

**Search…** — Filters the "Available" column by name.

**Only those with a frequency plan** — Hides satellites OpsLog has no frequencies
for. On by default; untick it to see every satellite with elements.

### Site and predictions

**Altitude (m)** — The antenna's height above sea level. It shifts the horizon
and so the start and end of a low pass. Default 0.

**Lowest pass (°)** — Hides passes whose highest point stays below this
elevation. Default 10°; lower it if your horizon is clear.

**Predict ahead (hours)** — How far ahead passes are listed. Default 24.

**The satellite antenna is at another site…** — A locator for a satellite
station that is somewhere other than your logged grid. Leave empty to predict
from your Station information locator.

### Azimuth / elevation rotator

**Point a rotator at the satellite while tracking** — Turns automatic pointing on.
The options below appear only when it is ticked.

**Rotator** — Which of your rotators follows the satellite (refresh with ↻).
Rotators are configured in Settings → Rotator; this only picks one, usually not
your HF rotator. See [Maps and Antennas](Maps-and-Antennas).

**Follow the azimuth only** — For a plain azimuth rotator with no elevation
motor: bearing only. Works well for low passes; high passes are lost. With it on,
any rotator can be chosen.

**Start above (°)** — The mast stays still until the satellite climbs above this
elevation. Default 0.

**Move by (°)** — The smallest change worth sending. Keep it inside your
beamwidth, or the rotator runs constantly. Default 5°.

**Aim ahead (s)** — Points where the satellite will be in that many seconds —
roughly the time your rotator takes to get there. Default 0.

**Turn to the next pass before it starts** — Within half an hour of a rise, the
mast is put on the bearing the satellite will rise on, so the first minutes are
not spent slewing. On by default.

**Park at north, elevation zero, when tracking stops** — Parks the antenna after
tracking. Off by default; turn on if you want a known rest position.

**Test the rotator** — Saves the settings and asks the controller for its
position, to prove the link works before a pass.

---

## Confirmations

The QSL / eQSL / LoTW / upload status **stamped on every new QSO**, per service —
for contacts typed by hand and for those logged automatically from WSJT-X, JTDX
or MSHV. It sends nothing; it sets the starting value that uploads and the QSL
Manager then act on. It applies only to QSOs logged from now on. Full
explanation in [QSL Management](QSL-Management).

> ⚠ **Y in Sent means already sent**: such QSOs are never uploaded to that
> service. If a service has stopped receiving your contacts, check here first.

Each dropdown offers: **— leave blank —**, **Y (yes)**, **N (no)**,
**R (requested)**, **Q (queued)**, **I (ignore)**. R, N and Q are uploaded; Y and I
are skipped; blank leaves the column empty.

| Row | Sent | Rcvd | Default |
|---|---|---|---|
| **Paper QSL** | ✔ | ✔ | Sent N (a card is only requested when someone asks), Rcvd N |
| **eQSL** | ✔ | ✔ | Sent R, Rcvd N |
| **LoTW** | ✔ | ✔ | Sent R, Rcvd N |
| **Clublog** | ✔ | ✔ | Sent R, Rcvd N |
| **HRDLog** | ✔ | — | Sent R |
| **QRZ.com** | ✔ | ✔ | Sent R, Rcvd N |
| **HamQTH** | ✔ | — | Sent R (the site publishes no confirmations) |
| **HAMLOG.online** | ✔ | ✔ | Sent R, Rcvd N |

**Sent** — The upload status a new QSO starts with. Keep **R** for services you
upload to automatically. Set **N** if you want to choose yourself, in the QSL
Manager, which contacts go out. Set **I** for a service you never use.

**Rcvd** — The confirmation status a new QSO starts with. Keep **N**: it becomes Y
when a confirmation is downloaded or entered.

---

## Awards

Which awards you follow, how they are recalculated, the DX Marathon period, and
the Russian districts tools. Full explanation in [Awards](Awards).

**Rescan the awards by hand** — With it on, logging a QSO no longer rescans the
whole log for the awards; you press **Rescan** in the Awards tab when you want
fresh figures. Turn it on for a very large log or a remote shared database, where
an automatic rescan after each QSO is slow. Off by default.

**All awards / Followed** — Click an award to move it between the columns. The
followed ones are those shown in the Awards tab. Leave the right side empty to
show them all.

**Add all** / **Clear** — Follow every award, or none (which shows all).

**Filter…** — Narrows the left column by code or name.

### DX Marathon

**I am doing the DX Marathon (year)** — With it on, the whole application judges
"new" on the current year: an entity or zone worked in earlier years but not
since 1 January shows as NEW on spots and in the entry matrix, with a MARATHON
badge saying why. Turn it on only if you take part; off by default, since DXCC is
otherwise a lifetime count.

**from / to** — Appear when the switch is on. Set dates for a shorter event (a
Marathon "sprint" of a few days); leave both empty for the whole calendar year.

**whole year** — Clears the dates and returns to the full year.

### Russian Districts (RDA)

**District database** — Shows how many Russian callsigns the built-in database
holds. Nothing to set.

**Also use the current district for stations with no recorded history** — When
filling districts, a callsign with no dated history gets its current district.
True for most stations but an assumption rather than a dated fact, so it is off
unless you tick it.

**Fill districts** — Goes through every Russian QSO and assigns its RDA reference
using the district the station was in on the day of the contact. A reference you
assigned by hand is never overwritten.

**Compare** — Compares the district written in your log with the database and
lists the disagreements. It changes nothing by itself. Click a callsign to open
that QSO.

**Keep** (two buttons per row) — Choose, for each disagreement, the log's value or
the database's.

**keep the database everywhere** / **keep the log everywhere** / **clear the
decisions** — Choose for every row at once, or start over.

**Apply N decisions** — Writes the chosen districts into the contacts (county
field and award reference). Settled rows leave the list.

---

## External services

Online logbooks your QSOs are uploaded to, each on its own tab. Everything is
per profile, so a contest callsign can upload to different services from your
home one. Full explanation in [QSL Management](QSL-Management).

**Also delete from QRZ.com, Club Log, HamQTH and CRX Cloud** — Above the tabs, for
all services. When you delete a QSO in OpsLog, it is withdrawn from those
services too. QRZ.com and CRX can only delete records OpsLog uploaded itself.
Leave it off if you want your online logs to keep everything regardless of local
clean-ups.

### Controls shared by most tabs

**Automatic upload on new QSO** — Sends each new QSO to the service as you log
it. Leave it off to upload in batches from the QSL Manager instead.

**Upload timing** — When the automatic upload happens:
- **Immediate** — as soon as the QSO is logged.
- **Delayed (1–2 min, lets you fix mistakes)** — gives you time to correct a
  mis-typed call before it leaves. A good default.
- **On app close (batch)** — everything goes in one batch when OpsLog closes.
  Offered for QRZ.com, Club Log, HRDLog.net, eQSL and DXNode only.

**Test connection** — Saves the tab and checks the credentials with the service.

### QRZ.com

**API key** — Your QRZ.com logbook API key, found in your logbook's settings on
QRZ.com.

**Force station callsign** — Sends this callsign as the station callsign on
every upload, whatever the QSO says. Use it when the QRZ logbook is under a
different call from the one you log; leave empty normally.

**Per callsign** — One API key per station callsign, so F4XYZ, F4XYZ/P and a
special-event call each go to their own QRZ logbook from one profile. **Add**
creates a row; buttons with callsigns found in your log add them in one click;
**Test** checks a row's key. A callsign with no row uses its base call's row, then
the default key above.

### Club Log

**Account email** / **Password** — Your Club Log login.

**Logbook callsign** — The Club Log logbook to upload into. Leave empty to use the
active profile's callsign.

### HRDLog.net

**Station callsign** — The HRDLog logbook callsign. Leave empty to use the active
profile's callsign.

**Upload code** — Found on HRDLog.net under My Account; it authorises uploads for
that callsign.

**Announce ON AIR on hrdlog.net** — Publishes your live frequency, mode and rig on
the site every two minutes while the radio is readable. Independent of QSO
upload; leave off if you do not want your activity shown.

### eQSL

**Username (callsign)** / **Password** — Your eQSL.cc login.

**QTH nickname** — Which eQSL location profile to file QSOs under. Required only
if your eQSL account has several QTHs; leave blank otherwise.

### LoTW

**LoTW user** / **LoTW password** — Your LoTW website login, used to **download**
confirmations. Uploading goes through TQSL instead.

**TQSL path** + **Browse** — Where ARRL's TQSL program is installed. Use Browse
rather than typing it.

**Station location** (+ reload) — The TQSL Station Location used to sign. It must
belong to the certificate of the callsign you log. Reload re-reads the list from
TQSL after you create one there.

**Force station callsign** — Signs every QSO as this callsign, overriding the
station callsign recorded on the QSO. Pick the matching Station Location with it.
Leave blank to use each QSO's own call.

**Per callsign** — One Station Location per station callsign, so several calls
upload from one profile. **Test** checks that a location works.

**Key password** — Only if your certificate's private key is protected by a
password in TQSL.

**Consider as unsent** — **No (N)** and/or **Requested (R)**: which sent-statuses
count as "still to upload". Must include your default LoTW sent status from
Confirmations, or nothing is ever picked up.

**Automatic upload on application close** — When OpsLog closes, signs and uploads
every unsent QSO in one TQSL batch. LoTW has no per-QSO upload.

**Write TQSL diagnostic log (-t)** — Asks TQSL to write a diagnostic log. Turn it
on only to investigate an upload problem.

**Download LoTW user list** — Downloads ARRL's public list of LoTW users, which
drives the coloured LoTW badge beside a callsign. The badge stays hidden until
the list is downloaded.

### Cloudlog (Cloudlog / Wavelog)

**Instance URL** — The address of **your** Cloudlog or Wavelog server (a LAN IP
works).

**API key** — A **read/write** key made in your instance under Account → API Keys.

**Station ID** — The number of the station location the QSOs are filed under, from
the instance's Station Locations page.

### CRX Cloud

**API key** — Your key, from your account on crx.cloud.

**Logbook** + **List my logbooks** — The CRX logbook the contacts are filed in.
Press "List my logbooks" to pick it by name, or type its number. Upload as you
log: CRX dates a contact on arrival, which is why "on app close" is not offered.

### DXNode

**Logbook key** — The key (starting `dxl_`) made on your dxnode.dev logbook page.
It is shown only once there; one key, one logbook. Uploads go in batches of up to
2000 and keep each QSO's date, so "on app close" is fine here.

### HAMLOG.online

**Connect to HAMLOG.online** — OpsLog shows a code; approve it on HAMLOG.online
(signed in with WWPass) and choose which callsigns OpsLog may use. Once connected
the panel lists those callsigns, and **Disconnect** removes the link.

### HamQTH

**Username** / **Password** — Your HamQTH account (the same one as for HamQTH
callsign lookups).

**Logbook callsign** — Leave empty unless your account holds several logbooks.

### POTA

**Session token** + **Save token** — Your pota.app session token (the
"Authorization" header of a request made by pota.app in your browser). Used to
sync park references from your POTA hunter log; then run the sync from the QSL
Manager. The token expires; paste a fresh one when the sync fails.

### OpsLog On Air

An on-air badge for your QRZ.com biography, hosted by OpsLog. See
[OpsLog On Air](OpsLog-On-Air). This tab saves itself with its own buttons.

**Publish my on-air status** — Turns publishing on.

**Subscriber key** — Your key for the service (eye button to show it).

**Service address** — Leave as is unless told otherwise.

**Paste in your QRZ.com bio** — Appears once the service is set up: copy this
snippet into your QRZ.com biography.

**Save** / **Save and test** — Saves, and optionally checks that the service
received your status.
