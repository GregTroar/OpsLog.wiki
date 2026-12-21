# Settings reference — Amplifier, power, audio and decoders

> 🇫🇷 Cette page en français : **[Référence des réglages — Amplificateur, alimentation, audio et décodeurs](Settings-Reference-Station-Hardware-fr)**

The **Hardware** group of Settings, second half: the boxes around the radio
(amplifiers, power supply, wattmeter, relays), the FlexRadio extras, the sound
cards, and OpsLog's own CW and digital decoders. For the radio link itself, the
rotator, the keyer and the antennas, see [Radio, keyer and antennas](Settings-Reference-Radio).
Back to the [Settings reference](Settings-Reference).

Most of these settings belong to the **active profile**. A device that cannot
be reached never blocks the rest of OpsLog: its card simply says *not connected*.

---

## Amplifiers

A **list**: one card per amplifier, so a station with two SPEs on a combiner,
or an SPE and a PowerGenius on different antennas, configures each one. Every
amplifier gets its own status chip in the bottom bar, its own card in Station
Control and in the amplifier widget (a dropdown on the widget picks which one,
or *All*). Full guide: [Amplifiers and Switches](Amplifiers-and-Switches).

### Common to every amplifier

**Add amplifier** — adds a new card. A new card starts as an SPE; change the
brand first, then the rest.

**Enable checkbox** (left of the name) — unticked, the amplifier stays in the
list but OpsLog does not connect to it. Handy for an amplifier that is away for
repair.

**Name** — what the chip, the widget and the cards call it (*SPE left*,
*Shack 2*). Empty, the model is shown.

**Trash icon** (*Remove this amplifier*) — deletes the card.

**Brand** and **Model** — pick the make (4O3A, SPE, Acom, Elecraft, OM Power,
RF-KIT, DXWorld, Palstar, Icom), then the model. Changing the brand presets the
connection type, the serial speed and the usual network port for that family, so
a fresh choice is usually already right.

**Connection** — *USB (serial COM)* or *Network (RS232-to-Ethernet)*. Only shown
for the families that have both (SPE, Acom, Elecraft). The network choice is for
a serial-to-Ethernet bridge plugged into the amplifier's RS-232 port.

**COM port** and **Baud** (serial connection) — the port the amplifier appears
on, with the refresh button beside it, and its speed from a fixed list. The
speed is preset per family (see the table below); change it only if you changed
it on the amplifier.

**Host / IP** and **TCP port** (network connection) — the address of the
amplifier or of its bridge, and the port.

**Standby after … minutes** — the idle watchdog. After that many minutes
without transmitting, OpsLog puts the amplifier in STANDBY; the next
transmission brings it back to OPERATE. **0 = never** (default). Useful for an
amplifier left in OPERATE all evening; note that the first over after a standby
goes through a bypassed amplifier. An amplifier you stood down yourself is never
woken.

**Status card** — appears once the amplifier is saved and enabled: connected or
not, the last error, the live figures and an **OPERATE / STANDBY** button to
test the link without leaving Settings.

| Family | Default connection | Default speed / port |
|---|---|---|
| 4O3A PowerGenius XL | network only | TCP 9008 |
| SPE Expert 1.3K / 1.5K / 2K | serial or bridge | 115200 baud |
| SPE Expert 1K-FA | serial or bridge | 9600 baud |
| Acom 500S – 2020S | serial or bridge | 9600 baud (8N1) |
| Elecraft KPA500 | serial | 38400 baud |
| Elecraft KPA1500 | serial or network | 38400 baud / TCP 1500 |
| OM Power | network only | TCP 10001 |
| RF-KIT RF2K-S | network only | TCP 8080 |
| DXWorld DX-HF1000 / DX-HF500 | network only | TCP 80 |
| Palstar LA-1K | serial only | 9600 baud |
| Icom IC-PW2 | serial, bridge or its own LAN port | 19200 baud / TCP 50200 |

### 4O3A PowerGenius XL

**Model** is fixed (*PowerGenius XL*), and the connection is always the network,
TCP port **9008**. With a FlexRadio, the radio already reports the amplifier;
the direct link adds the fan mode and the temperature.

**Remote code** — only when you reach the amplifier from **outside** the local
network, where it asks for a code before accepting any command. Leave it blank
on the LAN.

### SPE Expert

Models 1.3K-FA, 1.5K-FA, 2K-FA and 1K-FA (the 1K-FA is experimental). OPERATE
toggle and live status over the amplifier's own serial protocol. Switching the
amplifier on needs the USB / RS-232 cable, not a network bridge.

**Send the frequency to the amplifier (band follow)** — for an SPE that normally
reads the radio's frequency on its CAT port, when that port is taken by OpsLog.
OpsLog then answers the amplifier **as a Kenwood radio** on a second COM port.
Leave it off if the amplifier is wired to the radio and follows it already.

- **CAT/AUX COM port** — the second port, cabled to the amplifier's CAT input.
  Not the same port as the control link above.
- **Baud** — default 9600; must match the speed set on the amplifier.
- **Also send unprompted** — *No — answer the amplifier only* (default) for an
  amplifier that polls; *Yes, every 500 ms* or *every 1000 ms* for one that only
  listens to the CAT line.

Set the amplifier to the Kenwood command set, at the same speed, and in
OPERATE: in standby it acknowledges but does not change band.

### Acom

Models 500S, 600S, 700S, 1200S, 2020S, serial at 9600 8N1 or through a bridge.
OPERATE / STANDBY / OFF and live telemetry. Powering **on** needs the extra
wires in the serial cable and is not possible through a network bridge (see
[Amplifiers and Switches](Amplifiers-and-Switches)).

**Send the frequency to the amplifier (band follow)** — the same block as for
the SPE above: second COM port, its speed, and the unprompted send. On an Acom,
choose the Kenwood command set (set 5).

### Elecraft KPA500 / KPA1500

The KPA500 is serial only (38400 baud); the KPA1500 is serial or network (TCP
1500).

**Keep the amplifier on the radio's band** — OpsLog sends the band number on the
link already open, no second port needed. On by default for a KPA. Turn it off
if the amplifier is wired to the radio and takes its band from there.

### OM Power

**Model** — *as the amplifier reports* reads the model from the amplifier
itself; choosing the exact model (OM1700A+ … OM4001C) scales the power bar to its
real maximum, so a 4 kW amplifier does not read a third of the way up at full
output.

Network only, through its Lantronix XPort on port **10001** (9999 is the XPort's
own configuration menu). On an OM4000A or OM2500A the XPort is in the remote
control box: give **that box's** address. The amplifier's DB9 is not a control
port.

### RF-KIT RF2K-S

Network only, its REST API on port **8080** (firmware 2.x): OPERATE / STANDBY,
the meters, antennas 1–4 and the error reset. There is no power on/off.
Band-following is not set here: it is the RF2K-S row of the UDP settings
(Settings → Connections).

### DXWorld DX-HF1000 / DX-HF500

Network only, through its web interface on port **80**.

**Web password** — the password of the amplifier's web page. Blank = *admin*,
the factory one.

### Palstar LA-1K

Serial only, over its RS-232 port at 9600 baud: OPERATE / STANDBY, the meters
and antennas 1–3.

### Icom IC-PW2

CI-V on its **REMOTE AUX** jack, through a USB-serial cable whose TX and RX
are tied together on the plug tip (RTS tied to CTS), or a serial bridge on the
network. The speed must match the amplifier's REMOTE AUX CI-V setting.

**CI-V address (hex)** — leave it blank and OpsLog asks the amplifier for it.

OPERATE / STANDBY, power ON / OFF, antennas ANT1–ANT6, the protection reset,
and the meters: output, SWR, ALC, drain current and voltage, temperature.
The amplifier takes its band from its exciter by itself, so there is no band
follow to set.

**Over its own LAN port** — choose *LAN (PW2 network port)* under Connection:
the amplifier's address, port 50200, and the **user ID and password** set in
the PW2 for remote control (the ones the RS-PW2 software uses). This is not
CI-V: OpsLog reads the amplifier's front panel, so the meters are what its bar
graphs show (power to about 50 W, SWR between 1.1 and 3.0, read while
transmitting) and the temperature is the intake air. OPERATE / STANDBY,
power ON / OFF and the antennas work as on CI-V; the protection reset is
done at the amplifier. Only one LAN client at a time: close RS-PW2 first.

The PW2's meter display must be set to **bar graph**: in needle view the
meters stay blank in OpsLog (the rest still works).

### Several amplifiers

Shown once two or more amplifiers are configured.

**Amplifiers commanded together** — tick the ones that share a combiner: ON, OFF
and OPERATE then act on all of them at once, so one is never left in STANDBY
feeding a single input of the combiner. An amplifier left unticked keeps its own
buttons. A new amplifier must be saved before it can be ticked.

**One power bar for the combined amplifiers** — shows the linked amplifiers'
output as one figure. Leave it off to watch each amplifier separately (to spot
one running away from the other).

---

## Power Supplies

A programmable bench supply on a serial port speaking **Modbus RTU** — BSIDE,
Wanptek and similar. A card in Station Control then shows the output on/off
button, the measured volts / amps / watts and the set points.

**Control this power supply** — switches the link on. Off, nothing is opened.

**COM port** — the supply's serial port (refresh button beside it).

**Baud** — default **9600** (8N1). Change it only if you changed it on the
supply.

**Modbus address** — default **1**. Same rule.

OpsLog only ever writes the **output on/off**. The voltage, current and
protection settings are read and shown, never changed: set them on the supply.

---

## Wattmeters

A station wattmeter that OpsLog reads: forward and reflected power, SWR and the
load figures. The readings appear in a widget, a Main-view pane and a Station
Control card. The panel itself shows what is arriving (FWD, REF, SWR, Z, phase,
R, X) so a wrong port is visible at once.

**Read a wattmeter** — switches the link on.

**Meter** — *TelePost LP-100A* or *MetroPWR FX773 / FX775*.

**Serial port** — the meter's USB port. Only one program can hold it: close the
meter's own software or any bridge first.

**Baud** — default **115200**. The LP-100A is fixed at that speed; the FX773/775
uses it unless you changed it on the meter.

**Network address (TCP bridge)** — FX773 / FX775 only, optional. `host:port` of
a serial-to-TCP bridge plugged into the meter; when filled it replaces the COM
port. Leave empty for a meter on USB.

**Mode button** (LP-100A, in the live readout) — steps the meter through
Average, Peak and Tune, as its front-panel key does. The LP-100A must stay on its
**Watts** screen, as the data follows the screen. The FX773/775 shows its
channel there instead; it is read only, and OpsLog never moves its antenna
switches.

---

## FlexRadio

Only shown when the CAT backend is a **FlexRadio**. Antenna lists come from the
radio, so connect it before opening this page. Most boxes here save as soon as
they are changed. Full guide: [FlexRadio](FlexRadio).

### FlexRadio — per-band antennas and power

One row per band of Settings → Bands.

**RX antenna** / **TX antenna** — the antenna ports the radio offers (ANT1,
ANT2, RX_A, XVTR…). Applied when the **band** changes. *— none —* leaves the
antenna alone on that band.

**Phone / CW / Digital** (power) — the transmit power (0–100) for that band in
that class of mode, applied when the band **or** the mode changes. An empty box
leaves the power alone. Useful to drop to the amplifier's drive level on the
bands where it is in line, or to keep digital modes low.

### AGC per mode

**Phone / CW / Digital** — *leave alone*, OFF, SLOW, MED or FAST. Applied each
time the mode changes, wherever the change comes from (the radio, OpsLog, a spot
click). Not per band. Leave all three on *leave alone* if you set the AGC on the
radio yourself.

### What OpsLog does with the radio

**Show WSJT-X decodes on the panadapter** — every FT8/FT4 station heard in your
WSJT-X / JTDX UDP feed becomes a marker on the radio, one per callsign. Useful to
see who is really on the band. Off by default.

**Display for … seconds** — shown when the above is on. How long a decoded
station stays on the panadapter after it was last heard; default **120**,
10–3600.

**Switch transmit audio to DAX for voice messages** — while a voice-keyer message
goes out, OpsLog switches the radio's transmit audio to DAX, then puts it back.
Tick it when your voice-keyer audio reaches the Flex through DAX and you
normally transmit on the microphone.

**Network MTU** — leave **empty on a LAN**. Only for a radio reached through a
tunnel (Tailscale, WireGuard, a VPN): the symptom is controls that work and
meters that never move. **1200** suits Tailscale.

**Reduced traffic (older radio)** — asks the radio for fewer meters (mic,
compression, PA temperature and supply voltage then read empty) and sends spots
only for the bands a receiver is on. For an older radio that crackles or turns
sluggish; leave it off on a recent one. Saving it reconnects the radio.

**PTT through the SDR app's CAT (macOS SmartSDR / AetherSDR)** — on a Mac,
SmartSDR and AetherSDR only send transmit audio when they key the radio
themselves. Enter the `address:port` of their CAT port (AetherSDR:
`127.0.0.1:5001`, with its CAT enabled). **Leave empty on Windows.**

**Split slice: same AGC and volume as the listening slice** — the slice OpsLog
creates for split copies the AGC and volume of the slice you listen on, instead
of the radio's defaults.

**Split slice: muted** — the split (transmit) slice is created muted, so you hear
the DX and not the pile-up twice.

### Panadapter width per mode

**Set the panadapter width from the mode** — when the mode changes, the
panadapter zooms to the width set for that mode. Off by default.

**CW / Phone / FM / AM / Digital (kHz)** — the width for each class. Defaults:
CW 25, Phone 200, Digital 50; FM and AM follow Phone when empty.

**Re-centre as well** — also re-centres the panadapter on the slice. Off, your
window stays where you put it and only its width changes.

### Spot colours on the panadapter

**Show cluster spots on the panadapter** — OpsLog's DX-cluster spots appear on
the radio and expire after 30 minutes. The master switch for spots on the radio.

**Colour spots by status** — colours each spot by what it means for you. Off,
spots are sent in the radio's default colour.

**One row per status** — *On my watch list*, *Entity never worked*, *Entity new
on this band AND mode*, *Entity new on this band*, *Entity new in this mode*,
*New slot*, *New POTA park*, *New US county*, *New WPX prefix*, *My own
callsign*, *Heard here (my own mark)*, *My CW skimmer*, *My CW skimmer — contest
dupe*, *Callsign already worked*, *Nothing new*. On each row:

- **Checkbox** (*Send this status to the panadapter*) — unticked, spots of that
  status are not sent at all. Untick *Nothing new* or *Callsign already worked*
  to declutter a busy band.
- **Text colour** / **Background colour** — the colours used, with a preview
  beside them.

**restore defaults** — puts every colour back.

---

## Relay Auto-Control

Switches the relays of the boards configured in **Station Control** from the
radio's frequency or band, a time window or a rotor direction, like PstRotator's
automatic control. Nothing is switched while transmitting. Changes save at once.
Full guide: [Amplifiers and Switches](Amplifiers-and-Switches).

**Enable relay auto-control** — the master switch. Off, every relay stays under
manual control.

**Release the relays managed here when OpsLog closes** — on exit, opens every
relay that has a rule here, so antenna relays are not left energised overnight.
The other outputs of the same boards are left alone. The next launch puts back
what the band calls for.

### Per relay

One row per relay of each board, named by its label. **Mode**:

| Mode | The relay is ON… |
|---|---|
| **Off (manual)** | never touched by OpsLog (default) |
| **Frequency** | while the frequency is inside the **from – to** range, in kHz |
| **Band** | while the band is one of the bands you click |
| **Time** | inside a daily window, whatever the radio does |
| **Azimuth** | while a rotor points into a sector |
| **At startup** | closed once when OpsLog starts (a station power relay), then left as you put it |

An unknown frequency or band (CAT disconnected) changes nothing.

Extra conditions on a Frequency, Band, Time or Azimuth rule:

- **+ time window** — adds a daily window as a second condition: **from – to**
  (a start later than the end runs past midnight), **UTC** (unticked = local
  time), and the **days** it opens on (none = every day). Example: 160 m *and*
  18:00–07:00 for a night receive antenna.
- **+ azimuth** — adds a sector in degrees (start included, end excluded; a start
  larger than the end runs through north), read from one rotor or from the
  **Active rotor**.
- **all slices** (Frequency and Band only) — with several receivers (Flex
  slices), the relay is ON only while **every** receiver matches, instead of any
  one. For a relay that gives the antenna to a skimmer unless a slice goes to a
  low band.

On a qro.cz or Trio switch, only one way is on at a time: a band without a rule
keeps the antenna it has.

### Directions (switched arrays)

For an antenna whose direction is a **combination** of relays (a four-square, a
switched array).

**+ array** — adds a table. **Name** it, and pick its rotor (usually a
*Virtual* rotor from Settings → Rotators) or **Active rotor**.

**Any band / band buttons** — the bands the table works on; *Any band* = all.
Outside them the relays are left where they are.

**+ relay** — adds a relay as a column. The cross next to a column removes it.

**+ direction** — adds a row: its **Direction** name, its sector **from – to**
in degrees, and a tick for each relay that direction closes. Every relay of the
table not ticked on that row is opened. The trash icon removes the row or the
table.

A relay used in a table overrides a per-relay rule on the same output.

---

## Audio Devices

The sound cards OpsLog uses for the voice keyer, the QSO recorder, the RX
monitor and, by default, the CW and digital decoders. Full guide:
[Audio and Keyers](Audio-and-Keyers).

**Refresh devices** — reloads the list after plugging in a USB sound card.

### Devices

**From Radio (RX in)** — the input carrying the receiver audio (the rig's USB
codec, *DAX RX* on a Flex). Used by the QSO recorder, the monitor and, unless
they name their own input, the decoders. With an Icom over the network or a TCI
radio, choose the radio's own network-audio entry.

**To Radio (TX out)** — the output feeding the rig's microphone / data input.
Voice-keyer messages and, by default, digital-mode transmit audio go here. The
network-audio entry is offered here too.

**Recording mic** — your microphone, used to record voice-keyer messages and
your side of a QSO recording.

**Listening / remote receive audio** — where you hear the radio (speakers,
headset). Empty = the system default.

**WSJT-X transmit audio** — only shown when *To Radio* is the radio's network
audio. The radio has no sound card on this PC, so WSJT-X plays into a **virtual
audio cable** and OpsLog picks up its other side here.

**Remote station** — on the PC that holds the radio, fill *From Radio* and *To
Radio*; on an operating position, which has no radio, fill *Listening* and
*Recording mic*. The panel says which role this PC has when a remote link is set
up. See [Remote Station](Remote-Station).

**▶ Listen here** — plays *From Radio* through *Listening* on this PC. Nothing is
transmitted. Not available when the radio itself is the source.

**🎙 Talk into the rig (TRANSMITS)** — keys the PTT and sends this PC's
microphone to *To Radio*. A quick way to check the sound card and the rig's
menus (ALC and power should move). Click again to stop.

### QSO recorder

**Record every QSO to an audio file (From Radio + your mic)** — keeps a rolling
capture and saves one file per logged QSO. Off, the red dot beside the callsign
still records a contact by hand.

**Recordings folder** — where the files go; **Browse…** to pick it.

**Pre-roll (seconds)** — how much audio before the moment you start the QSO is
kept, 0–60.

**File format** — *WAV* (lossless, larger) or *MP3* (compressed, small).

**From Radio level** — gain on the received audio, 10–300 %.

**QSO playback level** — the level when a recording is played back on the air to
the station worked, 10–300 %. Separate from the voice keyer, as a line-out needs
far less gain than a microphone.

**Mic level** — gain on your microphone in recordings, 10–300 %. If your voice
is louder than the station, lower it.

**Auto-send the recording to the station by e-mail when I log a QSO** — mails
the file to the station's address when you log. Needs Settings → E-mail set up
and an e-mail address for the station.

### Voice keyer messages (F1–F12)

**PTT method** — how the voice keyer keys the transmitter:

- **None (VOX)** — the radio's VOX does it.
- **CAT (the radio link)** — through whichever CAT backend is active (its name
  is shown). The usual choice.
- **Serial RTS** / **Serial DTR** — a line on a serial port.

**Test PTT** — keys briefly to check the method.

**The keyer's audio arrives on the DATA / USB input** — Kenwood and native Yaesu
CAT only. Keys with the radio's *data* transmit command, which takes the rear /
USB audio instead of the front microphone. Tick it when messages key the radio
but go out silent.

**PTT COM port** — for RTS / DTR: the serial port carrying the line.

**Voice keyer level** — playback gain of the messages, 10–400 %. Raise it if
messages are much quieter than your microphone.

**Message rows** — for each key: a **label** (*CQ*, *report*, *73*…),
**● Hold to rec** (records while held, using the Recording mic), **▶ Play**
(previews locally), the **folder** icon (*Import a WAV file*) and the **trash**
icon (*Delete this message*). The length of the recording is shown beside it.

---

## CW Decoder

OpsLog's built-in CW decoder (the ear button in the toolbar). It runs only in CW.
Full guide: [Audio and Keyers](Audio-and-Keyers).

**Decode the receiver audio** — switches the decoder on. The first use downloads
it (15 MB).

**Audio input** — *From radio (Audio settings)* (default) uses the From Radio
input of Audio Devices; or pick a device, e.g. *DAX RX 1* on a Flex. DAX IQ
inputs are not offered: they are not audio.

**Mode** (also switchable from the decoder line):

- **One station** — the deepest copy, behind a narrow filter.
- **Several stations (wide filter)** — every CW signal in the passband gets its
  own line in the *CW — several stations* widget. Open the filter.
- **Pile-up (radio IQ: Flex, TCI)** — decodes the callers in a window beside the
  DX from the radio's IQ, to find where the DX listens.
- **Skimmer (whole panadapter: Flex, TCI)** — a CW skimmer on the panadapter;
  every station copied giving its call becomes a spot.

**Window from the DX** (Pile-up) — the range searched, in kHz from the DX
frequency, default **0.5 → 6.5**. Negative values look below the DX.

**Show the several-stations widget only in split** (all modes but One station) —
the widget opens only while the radio is in split, when there is a pile-up to
watch.

**Show pile-up callsigns on the panadapter** (Pile-up) — each copied caller
becomes a marker. On by default; untick it in a big pile-up to keep only the
report marker.

**Only stations calling CQ / TEST** (Skimmer) — spots only the stations running.
Off, every station heard giving its call is spotted.

**Also list skimmer spots in the cluster and band map** (Skimmer) — off, the
skimmer's spots go to the panadapter only.

The CW tone must be **between 400 and 1200 Hz**.

---

## Digital modes

OpsLog's own FT8 / FT4 / FT2, WSPR, RTTY and PSK. Changes save at once. Full
guide: [Digital Modes in OpsLog](Digital-Modes-in-OpsLog).

### Sound card

Shared by every digital mode.

**Audio input** — the receiver audio. *From radio (Audio settings)* (default)
uses the From Radio input of Audio Devices. With a TCI radio or a networked
Icom, choose the radio's network-audio entry.

**TX output** — where transmit audio goes. *To radio (Audio settings)* (default)
uses the To Radio output of Audio Devices.

**TX channel** — *Both* (default), *Left*, *Right* or *Mono*, for an interface
that takes only one side of the stereo signal.

**PTT** — how a digital over keys the radio:

- **Auto (voice keyer PTT, else CAT)** (default) — the voice keyer's RTS/DTR if
  it uses one; otherwise CAT with the data key.
- **CAT (data input)** — always CAT with the data key (rear / USB audio).
- **As the voice keyer** — exactly the voice keyer's PTT, including its DATA /
  USB box.
- **None (VOX)** — OpsLog does not key.

If *Test PTT* works but FT8 goes out without power, try *As the voice keyer*
with the DATA / USB box unticked. See [Which PTT for the digital modes](Audio-and-Keyers#which-ptt-for-the-digital-modes).

**TX watchdog … min** — minutes without the QSO moving on before the
transmitter stands down, 1–60, default **6** (as in WSJT-X).

### FT8 / FT4 / FT2

**Decode with OpsLog** — switches the built-in decoder and transmitter on. Off
(default) if you use WSJT-X, JTDX or MSHV.

**Decode depth** — *Fast*, *Normal* or *Deep* (default). Lower it on a slow PC.

**AP decoding (my call, the DX's)** — the decoder uses your call and the DX's to
pull out weaker messages, tagged a1–a6 as in WSJT-X. Off by default.

**Mode follows the band plan (FT8 / FT4 / FT2 segments)** — on a QSY into a
segment that names one of them, the decoder switches (14.074 FT8, 14.080 FT4).
On by default.

**TX frequency follows RX** — the transmit tone follows the receive one; the same
as *TX = RX* on the strip. Off by default.

**Split operation** — *None* (default), *Rig* (the transmit VFO moves, split set
on the radio), *Fake It* (the dial moves by 500 Hz steps for the over so the
tone stays at 1500–2000 Hz). Rig or Fake It keep full power for a tone near the
edge of the transmit filter.

### Running CQ

**Caller order** — which caller is answered first: *Off* (as decoded), *Best
S/N* (default), *Farthest*.

**Special message: the RR73 also gives the next caller his report** — the
DXpedition-style combined message, e.g. `K1ABC RR73; DL1XYZ <F4XYZ> -12`. Off by
default.

**Give up a silent station after … sends (0 = never)** — while running CQ, drops
a caller who stops answering after that many repeats and moves on. Default 0.

**Stop calling a silent station after … sends (0 = never)** — when **you** call a
station, transmission stops after that many unanswered calls. Default 0 (an
expedition answers on its own schedule).

**Only reply to whom we call (CQ JA replies to JA only)** — after a directed CQ
(CQ NA, SA, EU, AS, AF, OC, AN, JA) only stations from there are answered.

### PSK Reporter

**TX on the free slot PSK Reporter finds at the DX** — when calling a DX, the
first message goes out where his passband is clear according to PSK Reporter.
Needs the PSK Reporter analysis on (Settings → DXHunter).

**Also running CQ, for the station that answers (PSK Reporter on the whole
band)** — the same for a station answering your CQ. Only available when the box
above is ticked and the PSK Reporter analysis covers the whole band.

**Send my decodes to PSK Reporter** — uploads the stations OpsLog's decoder
hears, every 5 minutes. Leave it off if WSJT-X or MSHV already reports for you.

The foot of the page shows the decoder state (*Last slot …: N decodes*) and any
error. Transmitting is done from the top of the FT decodes tab.
