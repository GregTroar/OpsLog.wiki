# DX Cluster and Spots

> 🇫🇷 Cette page en français : **[Cluster DX et spots](DX-Cluster-and-Spots-fr)**

## Servers

Add multiple cluster servers (Settings). They auto-reconnect; one is the
**master** used for sending commands. A quiet node is not treated as a dead one
— silence keeps its session, login and filters. The Cluster tab and the
Main-view cluster pane share the same live feed.

### A colour per node

**Any number of servers** can be given a **spot time colour** — each node has
the field in its own edit window (Settings → Cluster). The time of every spot a
node sends is then shown in that colour in the cluster grid.

It answers one question quickly: *did my own skimmer hear this?* A station your
local skimmer copied is one you can work now; the same callsign relayed from a
node three continents away often is not. The source column says the same thing,
but it is off by default because it is the same word on four hundred
consecutive rows — the colour costs no width.

Leave it empty for no colour, which is what every node starts with. Giving a
node a colour repaints the spots already on screen, not only the ones that
arrive next. A spot from a node you have since deleted keeps the colour it
arrived with.

### Connecting and disconnecting

Above the spots, **Connect all** and **Disconnect all** act on every server at
once, and each server has its own **pill**: its colour says whether it is
connected, and a click drops or reopens that one session without opening
Settings (the tooltip gives its state, retries, address and last error). A
disconnected server keeps its pill, so it can be reconnected. The buttons and
pills appear in the Cluster tab and in the Main-view cluster pane.

## Filter sidebar

A show/hide **filter sidebar** (shared by the Cluster tab and the Main pane):

- **Callsign** search, **hide worked**, **group duplicates**.
- Filter by **band / mode / status / source**, plus **NEW POTA** and
  **NEW COUNTY** chips.

## Per-spot status and tuning

Each spot is coloured by **status** relative to your log:

- **new** (entity never worked), **new-band**, **new-mode**, **new-slot**,
  **worked**.
- Settings → General → **Group digital modes as one (DXCC-style)** makes
  FT8/FT4/RTTY/PSK count as a single Digital mode for the colouring and the
  matrix badges, matching how DXCC counts.

Click a spot to **tune the rig** (fills the callsign into the entry strip). A
multi-band **Band Map** shows panadapter-style strips per band — see
*The band map* below.

**NEW ZONE** marks a CQ zone (WAZ) still missing. The badge carries the zone
number, and says `ZONE BAND` when the zone is worked elsewhere but not on this
band — a 5BWAZ slot. It is read from the `CQZ` field of your contacts, so a
QSO imported without one counts for nothing; Maintenance fills those in.
Settings → DXHunter turns the hunt off, as for parks, counties and squares.

**POTA** spots are tagged with their park reference (via `api.pota.app`).

The entry strip's band matrix can also show the **ClubLog Most Wanted rank**
(Settings → General): an `MW #rank` pill next to the entity name, personalised
to your callsign, refreshed daily.

## The band map

Panadapter-style strips, one per band, in the **Band Map** tab and as a map
docked beside the log. Its CW / data / phone sub-bands use their own
colour-blind-checked hues, and **Ctrl+↑ / Ctrl+↓** jumps to the next spot
above/below the current frequency and tunes it.

| Control | What it does |
|---|---|
| **CHASE** | Shows only the spots there is a reason to work: new entity, band, mode or slot, a new prefix, square, county or state you chase, and your watch list. The rest are counted in the footer. On by default; click it to show every spot. |
| **FIT** / **Fit to band** | Sizes the map to show the whole band edge to edge. |
| **Hide FTx** | Hides every digital (FT8/FT4/JS8/…) spot on every band map. |

**CHASE** and **FIT** are set separately for the Band Map tab and for the docked
map: you can fit every column in the tab and keep the docked one zoomed. Both are
remembered.

Watch-list stations wear a bright **WL** badge on the map, on top of their own
status colour.

By default the cluster's filters narrow the band map too. Untick **Also filter
the band map** in the cluster filter panel to narrow the list while the map keeps
showing the whole band.

## Sending a spot

Use the **Send Spot** window to announce a DX spot on the master cluster:
callsign + frequency + a message. The frequency defaults to the **live CAT
frequency** (full resolution, including sub-kHz).

## Spot alerts

**Tools — Alert management.** A rule says what is worth interrupting you for,
and every spot that arrives is judged against the rules that are switched on.

Every filter in a rule is optional, and an empty one matches anything. What is
filled in is **ANDed**: a rule with *France* and *20 m* fires only for French
stations on 20 m.

| Filter | |
|---|---|
| **Callsigns** | wildcards — `IW3*`, `*/P` |
| **Countries** | DXCC entities |
| **Continents** | AF AN AS EU NA OC SA |
| **Band and mode** | a MATRIX, and you tick the squares |
| **Spotter** | callsign (wildcards), continent, country |

> The band and mode are one grid and not two lists on purpose. Two lists can
> only say *these bands AND these modes*: ask for digital on 20 m and phone on
> 40 and you also get phone on 20, which is not what anybody means by that
> sentence. A ticked square is a band **and** its mode, so the rule fires on
> the squares you ticked and on no others. Rules written before the matrix
> existed still work on their old band and mode lists.

### What a rule does when it fires

**Sound**, **visual**, **e-mail** and **light**, in any combination. The
e-mail goes through the SMTP account in Settings.

Under the rule list, two settings shared by every rule:

- **Alert sound** — your own WAV, MP3 or OGG file and its volume; without one,
  the built-in two-tone chime. **Test** plays exactly what an alert will.
- **Blynclight** — an Embrava Blynclight USB light, for the rules with
  **Light** ticked: its colour, whether it flashes, and how many seconds it
  stays on. The line says whether a light is plugged in; **Test** lights it.
  On Linux the light needs a udev rule before OpsLog may write to it:

  ```
  # /etc/udev/rules.d/99-blynclight.rules
  SUBSYSTEM=="hidraw", ATTRS{idVendor}=="2c0d", MODE="0666"
  SUBSYSTEM=="hidraw", ATTRS{idVendor}=="0e53", MODE="0666"
  ```

  then `sudo udevadm control --reload` and plug the light in again. Not
  available on macOS.

Two things keep a rule from becoming noise:

- **Say it again after** — minutes to wait before the same callsign alerts
  again. **0** is once per session, **-1** is every single spot.
- **Skip a station already worked** on that band and mode.

Active alerts are a discreet **bell in the entry strip**; click it for the
**Recent alerts** list. Click an alert to tune the rig to that spot (frequency
and mode) and fill the callsign; **Clear** empties the list. The rules are kept per machine, not in the logbook: they are about how
you want to be interrupted, which is not a property of the log.

## Watch list

**Tools → Watchlist…** opens it as a tab. The callsigns you are hunting, with
the spots for each one underneath and what each spot is worth to you — the same
NEW badges as the cluster, and **Needed!** or **Worked** per slot. A station
being spotted wears **ON AIR**.

- A bare entry matches **exactly** that call.
- End it with `*` for a **family**: `VK9*` catches every VK9…, `RI0SP*` the
  expedition's portable forms.
- Start it with `*` for every **prefixed form**: `*F4BPO` catches TM/F4BPO and
  FM/F4BPO.
- **Right-click a spot** in the cluster → **Add to the watch list**. A station
  already watched says **Already on the watch list**.
- The bell on an entry (**Alert me when this station is spotted**) sends it
  through the normal alert path.
- **Auto-add as contest**: any spotted callsign *containing* a text you give
  joins the watch list by itself, as a contest entry. Empty switches it off, and
  entries already collected stay.
- A **contest station** is judged against the current **UTC day** — at 00:00 UTC
  every slot can be worked again.

### Filters

Beside the search and the **All / DX / Contest** chips, two pickers, **Bands** and
**Modes**, each take several values: tick 15, 20 and 30 m and CW and FT8
together. The bands offered are your own. Everything combines: a spot has to pass
the family, the search, the modes and the bands.

### Cleaning it automatically

**Settings → DXHunter → Clean the watch list automatically**: a callsign that has
been spotted and then stays quiet for the number of **days without a spot** you
set is removed. One never spotted is kept. Off by default.

### The docked widget and the badges

The bell button in the top bar shows a **Watch list — on the air and needed**
panel beside the entry form. It obeys the watch list's filters and the cluster's
(its header says **filtered** when they hide something). Click a station to tune
to it.

Watched stations are also marked wherever they appear: a **WATCH** badge in the
cluster list, a **WL** badge on the band map, and their own colour on the Flex
panadapter.

## DXpeditions

**Tools → DXpeditions** opens two feeds side by side:

- **Announced operations** — NG3K's ADXO list, each one judged against your log
  with the same badge the cluster would give it (new DXCC, new band, …).
  **Only what I need** hides the rest. A running operation wears **ON AIR**.
- **DX news** — DX-World's headlines; the callsigns in a title are picked out.

**Watch** adds an operation's callsigns to the watch list (**Watched** once
done). **Refresh** reloads the feeds.

## Band openings

On 10, 12, 6, 4 and 2 m, OpsLog can watch for an opening. Switching it on adds
the two **RBN** nodes and subscribes to the **PSK Reporter** feed: the detection
needs far more ears than a cluster alone can give it.

**Near distance** is the setting that matters. A report only proves *your* path
if it was collected near you, so:

- Smaller is more local, but leaves fewer receivers listening — too small and
  the watch has nothing to look at.
- **300 km** borrows the ears of a whole region, and suits HF.
- **100 km** suits 2 m, where a duct is narrow.
- Where stations are far apart — VK, ZL, much of North America — **1000 to
  2000 km** may be what it takes to find any receivers at all.

A detected opening stays on screen as a blinking badge in the status bar, rather
than passing in a toast, and goes out by itself when the spots stop arriving.

## Marking a station where you heard it

If you leave a callsign in the entry field and then move the VFO by more than
400 Hz, OpsLog marks that station **where you heard it** — on the band map and
on the panadapter, in its own colour — and clears the field. It is **never sent
to a cluster**: it is a note to yourself about a station you tuned past.

## POTA references on spots

Spots are tagged with the park reference from pota.app, in a green POTA column,
with a **NEW POTA** badge for a park you have not worked. Switch it off and the
badge, the filter and the column all go — a spot that is both a new band and a
new park then reads *NEW BAND* alone.

**NEW POTA** means a park never worked in your log, and the FT8/FT4/FT2 decodes
show it too, even when the station is not on the cluster.

## External spot sources

A **DXHunter** remote-call UDP packet fills the callsign, and when it carries
`<FREQ>` and `<MODE>` it also tunes whichever CAT backend is active. See
[[Settings and Data]] for the UDP configuration.

See also: [[Maps and Antennas]] for turning the beam to a spot.

## When the list looks empty

If spots are arriving and none are shown, the panel says so, names the filters
responsible and offers a button to clear them all. The two easiest to forget are
the **band and mode locks** (🔒), because they follow the radio rather than a
click — with the rig on 20 m SSB and both locked, a hundred spots on other bands
show nothing.

Filter selections are remembered between sessions; a fresh installation starts
with none set.

## Spotting

When you send a spot, the comment carries the mode and then the **award
references you have assigned** to that contact — the ones on the QSO, not the
ones OpsLog would compute for it.
