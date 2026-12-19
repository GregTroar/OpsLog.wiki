# Maps and Antennas

> 🇫🇷 Cette page en français : **[Cartes et antennes](Maps-and-Antennas-fr)**

## Main view

The Main view is a **configurable grid of panes** — up to **2 rows by 5
columns** — set per profile in Settings → General → *Main view*. The dividers
are **draggable** (double-click one to even that row or column out), and every
cell takes its own pane:

the great-circle map, the locator (street) map, the FT decodes map, the
**globe**, the propagation (MUF) map, the propagation wheel, the cluster grid, the worked-before grid, recent QSOs,
the watch list, the FT decodes list, the **FlexRadio** controls, the **Icom**,
**Yaesu**, **Elecraft/Kenwood**, **SunSDR (TCI)** or **remote** console, or the
**Net control** panel.

Empty cells close up: ask for 2 × 3 and fill four panes and you get 2 × 2
rather than two dead quarters of screen.

### Named layouts

An arrangement can be **named and switched from the status bar** — an "FT8" that
fills the screen with decodes and the cluster, an "SSB" with the map and the
worked-before grid. A layout holds which pane is in each cell, the grid, and
where the dividers sit; nothing else, so the station, the logbook and the
settings are untouched by switching.

A dot on the chip means the view has been changed since that layout was saved,
and the arrow beside a layout overwrites it with what is on screen.

A layout can also be **bound** to what you are doing, and the view then follows
on its own: CW, phone, digital — and **Contest**, which outranks the three while
contest mode is running, so the contest screen comes up whatever the rig is on
and the mode's own layout comes back when the contest ends. A binding belongs to
one layout at a time: giving it to another takes it off the first. Tick *Follow
the radio's mode, and contests* to arm it — the bindings can be set up before
it is.

## Great-circle map

- Short/long-path **distance & azimuth** to the worked station.
- Selectable, **key-free** basemaps: Light / Voyager / Street / Satellite.
- The **antenna beam lobe(s)** are drawn from the rotor azimuth.
- **Day/night terminator** and twilight band (button at the top right).

## Locator (street) map

An OSM street map centred on the contacted grid square — handy for local /
portable contacts. No API key.

## FT decodes map

The squares decoded on FT8/FT4 drawn on a map. **Grey line**, a switch beside
the basemaps, adds the day/night terminator and the twilight band — on this map
it says where the next stations will come from.

## Globe

**Globe — live spots** is a Main-view pane, and also a tab of its own
(**Tools → Globe**) when the Earth should have the whole window. Every live
cluster spot is a dot on a 3-D Earth, **coloured by band**: one dot per callsign
and band, so a station heard on 20 m and on 40 m is two dots, fanned out around
its country. It shows the same spots as the cluster list, so the band, mode and
continent filters you set there apply here too.

- **Drag** to turn the globe, the **wheel** to zoom. Hover a dot for its spots;
  **double-click** it to put the radio on that spot.
- **Rotate** spins the Earth slowly; it is off until you press it.
- **Satellite imagery** wraps a photographed Earth round the globe. When it
  cannot be loaded (*Imagery unavailable*), the drawn vector Earth is used
  instead, which needs nothing from the network.
- **Centre on my station** brings back your own side of the planet — the globe
  also opens on it.
- **How far back the spots go** steps through 15, 30 and 60 minutes and **∞**
  (everything the cluster list holds). Older dots fade before they go.

The night side follows the Sun, with a soft twilight, and paths are drawn from
your QTH.

## Rotators

An azimuthal-equidistant **click-to-turn** compass; the current heading and
target are shown. The needle follows a turning antenna smoothly — OpsLog polls
faster while the position is changing and backs off once it is parked.

**Two rotors** of any type can be configured — two towers, an ARCO and a
Rotator Genius side by side, or a Rotator Genius driving two. A Rotor 1 / 2
selector appears on the compass; OpsLog turns and displays the one you pick.
Set each one to *Motorized* only if it carries the Ultrabeam/SteppIR, so the
boom and pattern paths appear for that one alone.

**From the keyboard.** `Ctrl+F10` turns the antenna short path to the station in
the entry field, `Alt+F10` long path — DXLog's keys. Both work while you are
still typing the callsign, which is exactly when you want them, and while the
CW keyer has the other function keys. Nothing happens when there is nothing to
turn: no rotator configured, or no bearing yet because neither a grid nor a
country is known for what has been typed.

**Elevation by hand.** A mast with an elevation axis gets a second box, `0 – 90`
with its own GO, under the azimuth one — in the rotor widget and in Station
control alike. Raising the antenna keeps the bearing it is already on: a
controller is given an azimuth and an elevation together and there is no "leave
the azimuth alone" in that pair, so OpsLog re-states where the antenna is
pointing rather than sending it to north. During a satellite pass the tracker
drives the axis itself — see [Satellites](Satellites).

### AUTO: the antenna follows the station

The **AUTO** badge on the compass turns the antenna when you **leave the call
field**: the bearing to that station is known by then, and leaving the field is
the moment you have settled on it — when you move on to another box of the
entry panel; going off to VOACAP, the map or another tab turns nothing. Click the badge to switch it on or off;
**right-click** it for the settings:

- **How many degrees** the antenna must be off before it turns — 15 by default,
  about the beamwidth of a monoband yagi. Under that it is already pointing
  there, and a rotor setting off for three degrees only wears its mechanics.
- **Only on bands that have a rotor** — no turn on a band whose antenna does not
  rotate. A band counts when it is ticked in the **Rotor** column of
  **Settings → Bands** (nothing ticked there means every band) or when it is one
  of the active rotor's bands (below).

Each rotor keeps its own AUTO switch: a four square may follow every station
while the yagi on the other mast does not. If you leave the field before the
lookup has found a bearing, the turn happens as soon as it arrives. When AUTO
does not turn, the diagnostic log says why.

### Bands and offsets per mast

In **Settings → Rotators**, each rotor has a row of **Bands**: tick the bands
its antennas cover. A band belongs to one rotor at a time — one taken by
another rotor shows its name, and a click moves it here. On a **band change**,
the compass switches to the rotor that carries the new band; two masts on the
same band are still yours to pick on the compass.

Two corrections, in degrees:

- **Offset °**, per rotor — the difference between what the controller says and
  where the antenna really points (a sensor bolted on a few degrees out, or
  PstRotator showing a corrected heading the protocol does not carry). It is
  added to every reading and taken off every order.
- **An offset per band**, in the box under each ticked band, added to the rotor
  offset — for a 40 m dipole fixed at 90° to the tribander on the same mast,
  pointing the dipole means turning the mast to where the dipole faces.

### Rotor presets and the compact widget

The rotor widget's **quick-turn buttons** are shown next to the dial
(Settings → Rotators). Their azimuths start out computed from your own square,
so they point at those regions **from here** — change either field, or clear a
name to drop the button; **Recompute from my square** starts them again.

**Compact mode** shows only the dial and the short/long-path azimuths; the
quick-turn buttons, the azimuth box and Stop are hidden, and you turn the
antenna from the bearing pill in the entry strip instead.

### Types (Settings → Rotator)

Every rotator interface is configured here, once — including the az/el ones a
satellite pass needs. The satellite page does not configure a rotator; it picks
one of these.

| Type | Axes | Connection | Notes |
|---|---|---|---|
| **PstRotator** | Az, or Az + El | UDP | Enable PstRotator's UDP listener (Setup → Communication → UDP). Tick *This rotator has an elevation axis* if the mast behind PstRotator has one — PstRotator itself will forward elevation to a rotor that cannot use it. |
| **Hamlib rotctld** | Az, or Az + El | TCP, port 4533 | OpsLog is a client of a rotctld already running and connected to the controller (on this PC, a Raspberry Pi at the mast…). Tick *This rotator has an elevation axis* if the mast has one. |
| **Rotator Genius** (4O3A) | Az | TCP, port 9006 | Native. *Rotator #* picks which of the two the box drives; *Two rotors* adds the second as its own rotor. |
| **GS-232 azimuth** (microHAM ARCO, ERC) | Az | LAN or USB | Set the controller's CONTROL PROTOCOL to *Yaesu GS-232A*. An **ERC** must be in GS-232 emulation, **not** Hy-Gain DCU-1. |
| **ERC-M by DF9GR** | Az + El | USB COM or LAN | The az/el interface for a **Yaesu G-5500** and its relatives. GS-232 emulation, 19200 baud out of the box. Pick this rather than the GS-232 azimuth entry: it is what tells OpsLog the mast has an elevation motor. |
| **Green Heron RT-21 / Hy-Gain DCU-1** | Az | COM port, or TCP | Also Idiom Press Rotor-EZ and RotorCard DXA. Set the RT-21 to DCU-1 / Rotor-EZ — on GS-232 use the GS-232 row instead. With the Ethernet option, TCP reaches it directly; no serial-over-IP bridge. A DCU-1 is 4800 baud; others may differ — match the controller. |
| **SPID / AlfaSpid** | Az + El (Rot2Prog) | COM port | Native, so PstRotator is not needed in between. See below. |
| **EasyComm II** | Az + El | COM port or TCP | What SatPC32, Gpredict, Hamlib and K3NG firmware speak — the usual choice for a home-built az/el controller. |
| **Prosistel** (D series, Combi-Track) | Az, or Az + El | COM port or TCP | Pick the **model** beside it: *D azimuth*, *D elevation*, *Combi-Track* (az + el), or *D elevation with a CBOX azimuth*. It is not a label — see below. |

Each interface carries an **Az** or **Az + El** badge beside its name, so you can
see at a glance which of your rotors can follow a satellite.

**Rotator range (360° / 450°)** appears for the interfaces OpsLog drives itself.
A 450° mast follows a pass straight through north instead of unwinding. It is
deliberately absent for PstRotator: PstRotator knows which controller is on the
other end and does its own overlap, and two programs each deciding to go the
long way round is how an antenna unwinds mid-pass.

### Prosistel

The four models share one protocol and differ in two things that cannot be
guessed, which is why the model sits beside the type:

- **The axis letter.** A D azimuth answers on `A`; the elevation half of a
  Combi-Track is on `B`.
- **The scale.** A **D speaks whole degrees** and a **Combi-Track speaks
  tenths**. Choose the wrong one and the antenna turns ten times too far or a
  tenth of the way — the first command makes it obvious.

Serial is 9600 baud out of the box; over the network it is the controller's
raw TCP port (4001 on the usual serial-to-Ethernet bridges).

### SPID / AlfaSpid

Pick the dialect to match the controller — they are not interchangeable:

- **Rot2Prog** — RAS, BIG-RAS/HR, MD-01, MD-02. Azimuth **and** elevation.
  600 baud.
- **Rot1Prog** — the older azimuth-only controllers (RAK, RAU). 1200 baud.

The two use different frame lengths, so a wrong choice shows up at once: the
**Test** button reports a reply of the wrong length rather than leaving you to
find out when the antenna turns oddly.

Two towers means two controllers, each on its own COM port and each a separate
rotor in OpsLog.

> **The Test button on a SPID, an ARCO or a DCU-1 only READS the heading** — it
> confirms the port, the speed and the dialect without moving anything, and
> says so. (PstRotator and a Rotator Genius are instead sent a move to 0°.)

## Motorized antennas (Ultrabeam / SteppIR)

Both follow the **rig frequency** (band change → retune) and retune immediately
when you click a spot, with three modes — **Normal**, **180° reverse**,
**Bidirectional**:

- The **radiating direction** is shown in green and the **mechanical boom** in
  grey, on both the compass and the map.
- On a FlexRadio, transmit is **inhibited while the elements move**, and
  released as soon as the antenna is tuned.
- **SteppIR — Tunable range** (Settings → Hardware → Antenna, default
  13–54 MHz): outside it OpsLog leaves the antenna and the TX interlock
  completely alone, so tuning to 30 m on a 20 m–6 m SteppIR does nothing.
  Lower the bottom edge (e.g. to 6) for a SteppIR with the 40 m option.

### Intelligent rotation

Settings → Rotator, on the rotor that carries the motorized antenna:
**Intelligent rotation**. The antenna can reverse its pattern in a second, so
OpsLog compares the turn to the bearing with the turn to its reciprocal, and
takes the shorter one. Example: mast at 70°, DX at 250° — the rotor stays near
70° and the antenna goes to **180°**.

- The turn is counted the way the rotor travels, without crossing its end stop.
- The bearing is only reversed when it saves more than 20° of travel.
- Bidirectional is left alone, and nothing changes while the rotor's position
  is unknown.

### How the controller is wired

A **SteppIR controller is RS-232 serial**, on the **DATA OUT** DB9 port.

- **Serial** — a USB↔RS-232 (FTDI) adapter, which appears as a COM port.
- **Network** — a serial-to-Ethernet bridge, exactly as for the Ultrabeam.

### Tracking: every change, or step by step

**Follow every frequency change** gives the best resonance, but the motors run
constantly — and on a SteppIR every move blocks transmit while the elements
travel. The stepped modes retune only when the frequency has moved by more than
the chosen step (25 / 50 / 100 kHz), or only on a band change.

### Element lengths (Ultrabeam)

Each row is named from its **length**, not from the order the controller sends
them in: in a Yagi the reflector is the longest element and the director the
shortest, with the driven element between them. Each press of + or − moves that
element by 2 mm, and clicking the figure lets you type an exact one. When the
lengths cannot be told apart — retracted, mid-calibration — the rows are simply
numbered rather than given a role they might not have.

### Retract and calibrate

- **Retract** homes the elements into the hubs — the storage position, for a
  gale or for the winter. The next time the antenna is tuned it comes back out
  on its own.
- **Calibrate** (SteppIR) drives every element to its end stop so the
  controller re-learns where zero is. This is the cure for an antenna that
  tunes to the wrong length: after a power cut mid-move, after the elements
  were pushed by hand, after a motor slipped.

  It takes several minutes and the antenna is unusable until it finishes, so
  not during a contest.

### Recovering a wedged controller

Some controllers lock up and only come back when their power is pulled — which
nobody can do from another town. If the controller is plugged into one of your
**relay boards** ([[Amplifiers and Switches]]), OpsLog can power-cycle it.

> This switches mains power with nobody watching. **Check the relay number
> twice** — the wrong one cuts your amplifier or your radio.

It never fires while you are transmitting, and after the last attempt it stops
trying until the controller answers again.

Related hardware: [[Amplifiers and Switches]] (Antenna Genius switch, Tuner
Genius, relays).
