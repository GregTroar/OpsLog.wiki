# Amplifiers and Switches

> 🇫🇷 Cette page en français : **[Amplis et commutateurs](Amplifiers-and-Switches-fr)**

## Amplifiers

Settings → **Amplifier** is a **list**: configure several amps (e.g. two SPEs
run in parallel), each with its own name and connection. Brands:

- **SPE Expert** (1.3K / 1.5K / 2K) — USB serial or an RS232-to-Ethernet
  bridge. OPERATE/STANDBY, ON/OFF, Low/Mid/High power level, live status.
  Switching the amplifier **on and off** uses the remote-on control lines, so
  it needs the **USB (or RS-232) connection**, not a network bridge — the ON
  button works even while the amplifier is off and reporting nothing.

  The older **Expert 1K-FA** is in the same list, at 9600 baud. It speaks
  another dialect and is **experimental**: its support was written from SPE's
  protocol document, so a report from an owner is welcome.
- **ACOM** (500S / 600S / 700S / 1200S / 2020S) — serial or bridge.
  OPERATE/STANDBY/OFF, live power / SWR / PA temperature / band / fan.
  Power-ON is the one thing the **cable** decides. The amplifier's remote
  power-on inputs are **pins 6 and 8** of its RS-232 socket (its manual, Table
  2-2), and pins 4 and 7 are not connected — so the pins a PC actually drives,
  DTR on 4 and RTS on 7, face nothing. An ordinary straight cable carries
  telemetry, OPERATE, STANDBY and OFF perfectly and **cannot** switch the
  amplifier on. It takes a cable with two extra wires, **4 to 6 and 7 to 8**,
  which is what ACOM's own remote-control cable and the eBox provide. (A
  null-modem cable is not the answer: crossing 2 and 3 breaks the telemetry.)
  OpsLog now says this instead of reporting a press that went nowhere. A
  **600S** is different again: its remote power-on is pin 11 of the HD-15
  CAT/AUX socket, not the RS-232 at all.
- **PowerGenius XL** (4O3A) — direct TCP. Operate/Standby, fault display, and a
  **fan-mode** selector (Standard / Contest / Broadcast).
- **Elecraft KPA** (KPA500 / KPA1500) — serial, or the network on a KPA1500.
  Operate/Standby, main supplies on/off, power / SWR / volts / amps /
  temperature, the ATU's tuning state and the fault code in words. The band
  can be sent to it (`^BN`), so it needs no second COM port.
- **OM Power** (OM1700A+ … OM4001C) — its Lantronix XPort (port 10001).
  Operate/Standby, on/off with the heating and cooling countdowns, every
  meter, its antenna switch and the alerts.

  **The network, and nothing else.** The amplifier's DB9 looks like a control
  port and is not one: it repeats the transceiver socket beside it so a
  logging program can still reach the radio, and the amplifier never speaks a
  word on that line — measured on an OM4000A, where no speed and no cable
  produced a single byte. OpsLog offered a USB connection for one release;
  it is withdrawn.

  **OM4000A / OM2500A: the network is in the remote controller, not in the
  amplifier.** Those two are driven by their own remote box (OM-4000AREM /
  OM-2500AREM), and it is that box which carries the Lantronix XPort — so
  OpsLog connects to the REMOTE UNIT's address on port 10001, with the
  amplifier on the other end of its cable. The RJ45 on the amplifier itself
  is the link to that box and carries voltages that will destroy a network
  card: never into a switch or a PC.
- **RF-KIT RF2K-S** — over its **REST API** (firmware 2.x), plain HTTP on port
  **8080**: brand *RF-KIT*, with the amplifier's IP address. OPERATE/STANDBY,
  the meters (forward and reflected power, SWR, temperature, voltage,
  current), antennas **1 – 4** selectable, and the **error reset**. The external antenna is shown, not selected. There is **no power
  on/off**: the API has none. Band-following is a separate thing — it stays on
  the *RF2K-S amplifier* RadioInfo row of the UDP settings, see [[Connections]].


- An **amplifier card** in the FlexRadio panel and in **Station Control**:
  OPERATE/STANDBY, ON/OFF, power level, output-power bar and live FWD /
  drain-current / temperature meters. Several amps → one card each.
- A **status chip per amp** in the bottom bar: green ON AIR = OPERATE, orange =
  STANDBY, red = offline. Clicking it toggles OPERATE/STANDBY.
- A **docked widget** (flame icon, next to the keyers): Operate, power ON/OFF,
  the SPE power level and live watts / SWR / temperature, in the narrow column
  format of the Tuner Genius widget. With several amplifiers configured, a
  dropdown on the icon picks which one it shows — or **All**.

### Two amplifiers on one combiner

Tick the ones that **share a combiner**, and ON, OFF and OPERATE act on all of
them at once. That is the point: one left in STANDBY would be feeding power into
a single input of the combiner. An amplifier left unticked keeps its own buttons,
and every amplifier keeps its own meters either way.

### Reaching a PowerGenius XL remotely

The **password** field is PowerGenius XL only, and only needed from outside the
local network: the amplifier then announces `AUTH` and rejects every command with
*Unauthorized* until you log in. Leave it blank on the LAN.

### Band-follow (amp on a second COM port)

An ACOM or SPE that normally polls the radio for its frequency can follow
OpsLog instead: OpsLog answers the amp's polls **as a Kenwood rig** on a second
COM port (Settings → Amplifier → frequency port). Useful when the real radio's
CAT port is already taken by OpsLog itself.

Set the amplifier to the **Kenwood command set** (set 5 on an ACOM) at the same
baud rate, and put it in **OPERATE** — in standby it acknowledges but does not
change band.

- An amplifier that **polls** (ACOM) needs nothing more.
- One that only **listens** to the radio's CAT line hears nothing unless you
  also switch on the unprompted send.

An **Elecraft KPA** instead takes the band number **on the link already open**,
with no second serial port at all. Turn that off if the amplifier is wired
straight to the radio and takes its band from there.

### Powering an amplifier on through a network bridge

Switching on drives the amplifier's remote-on input. Over a serial-to-network
bridge, OpsLog drops and redials the connection, which takes the bridge's
RTS/DTR lines down and back up — so it works if the bridge drives those lines
from the TCP connection, as `ser2net` does by default. The log says whether the
amplifier answered.

## Idle standby — standing the amplifier down by itself

An amplifier left in OPERATE all evening idles hot for nothing, and the one
thing nobody remembers is to stand it down before dinner. Set **minutes** on an
amplifier that has a working OPERATE/STANDBY and OpsLog does it: no
transmission for that long and it goes to STANDBY; the next transmission brings
it back. 0 turns it off.

The card shows the countdown, red and pulsing under a minute.

The rules that make it safe, which were learned on a PowerGenius and are the
same for every family:

- **A press of OPERATE is activity**, whoever made it and wherever from — the
  front panel, the manufacturer’s software, OpsLog. The clock restarts.
- **An amplifier the operator stood down himself is never woken.** OpsLog
  remembers that IT was the one that stood this one down, and that memory now
  survives closing and reopening the program.
- **Busy is not idle.** An ATU mid-tune, a self-check, a valve warming up: the
  clock restarts and the amplifier stays on.
- **A state it cannot read leaves the amplifier ON.** Never stood down on a
  guess.
- **Two on a combiner move together.** Half a combiner in standby is a bypassed
  path beside a live one, and the next transmission goes into it. Amplifiers
  linked in Settings are stood down and brought back as one.

Coming back has two paths, and both are needed. The **PTT** is watched five
times a second, so a paddle, a footswitch or a CW macro wakes it before the
carrier rather than after. And an OPERATE the amplifier does not take is said
**again** — several families answer it fire-and-forget, so a lost command used
to be final.
## Tuner Genius XL (4O3A)

Settings → Tuner Genius (IP only; port fixed at 9010). Live **SWR and forward
power** with peak-hold, **Tune / Bypass / Operate-Standby**, and the two
channels A/B (source, frequency, antenna) shown and click-selectable. Available
as a docked widget, a card in the FlexRadio panel and a card in Station
Control. Direct TCP — uses one of the box's connection slots.

## Antenna Genius (4O3A) antenna switch

Over TCP / GSCP — a docked **A/B antenna-switch** widget:

- One row per configured antenna, with a **Port A** and **Port B** button.
- Colours: green = selected on port A, blue = selected on port B, red (pulsing) =
  that port is transmitting. Clicking a selected port deselects it (→ None).
- **Band filter** (funnel icon): shows only the antennas configured for the
  current band. Antennas with an unknown band mask are always shown.

Configure the host / password in Settings → Antenna Genius.

---

## qro.cz Easy Controller (6-to-2 antenna switch)

Six antennas, two radios, over the network — **Settings → Antenna switch**, with
*qro.cz* chosen in the make list. Give the controller's address; the port is
**59** on the units seen so far. There is no password: the controller asks for
none.

Name the six antennas and the widget shows the names instead of numbers.

The widget is the A/B one the Antenna Genius uses, and the switch's own rule
shows through it: **a 6-to-2 cannot put one antenna on both radios**, and the
controller refuses rather than warns — the frame comes back unchanged. OpsLog
carries that refusal to the widget so a button that will not take says why,
instead of simply doing nothing.

The makes are **not exclusive**: a station can run an Antenna Genius and a
qro.cz at once, each with its own enable box. The list chooses which one you
are looking at, not which one you have.

> The protocol is not published by qro.cz; OpsLog's was read off the
> controller's own web interface. If a firmware revision changes it, the
> symptom is a widget that reads the switch and cannot move it.

---

## Relay boards (Station Control)

Relay boards for antenna/accessory switching, with named buttons in Station
Control:

- **WebSwitch 1216H** (5 relays, LAN) and **KMTronic** 8-relay WEB (LAN, with
  optional HTTP authentication).
- **Dingtian IOT relay** (2 to 32 relays, LAN or WiFi), driven over its HTTP
  CGI. Give its IP address and pick the relay count; the **relay password** and
  **session ID** fields are only needed if you enabled them on the board's own
  web page — a factory board needs neither.
- **Devantech ETH002 / ETH484 / ETH008 / ETH8020** (2, 4, 8 or 20 relays, LAN),
  over their TCP protocol on port **17494** (write `ip:port` in Host for a
  board moved off it). Pick the channel count to match the model. The
  **password** is only needed if you set a TCP password on the board. It reads
  its relays back, so the buttons follow the board. OpsLog connects for each
  command rather than holding the board, which accepts few clients at once —
  its own web page and phone app keep working.
- **KMTronic USB** (1, 2, 4 or 8 relays) — the serial cousin of the WEB board
  above, on a COM port at 9600 baud. **It reads its relays back**, which no
  other USB board here does: the buttons follow the board even when something
  else has switched it, instead of showing what OpsLog last sent. Pick the COM
  port and the board's channel count — the count is checked against what the
  board answers, so a wrong one is reported rather than silently believed.
- **Denkovi** USB (4/8 relays, FT245). Driven over **FTDI bit-bang, not the COM
  port** — so you pick the board's *serial number* (e.g. `DAE0006K`), not a
  port, and the **FTDI D2XX driver** has to be installed. It will show a COM
  port anyway; that port is not the way in.
- Generic **CH340 / LCUS** USB-serial boards, using the `A0` command protocol.
  If yours does not switch, send the model and its command set.
- **USB relay (custom commands)** — any USB-serial board, its own frames
  typed in. See below.
- **HTTP relay (home-made / generic)** — see below.

### A relay that lets go by itself

Some things are wired to a **button**, not a switch: a remote power button, an
amplifier reset, a rotator controller's preset, the PTT contact of a box that
keys on a closure. A latching relay on one of those has to be switched off by
hand, and forgetting is how an amplifier spends the evening with its reset held
down.

Give that relay a **duration in milliseconds**, beside its name in the device
editor. Pressing it closes the contact and OpsLog opens it again that long
after — 200 ms for a button press, 3000 for something that wants holding. 0,
the default, is an ordinary relay that stays where you put it.

The timer runs in OpsLog itself and not in the window, so closing the panel,
changing tab or the screen going to sleep cannot leave the contact closed.
Pressing the same relay again restarts the count rather than cutting the press
in two.

### Reaching a board from outside the house

For a LAN board, **Host** is just its IP. To reach it from elsewhere, put a
**full URL** there instead — `https://relay.yourdomain.com` — pointing at a
reverse proxy (Nginx Proxy Manager or similar) that fronts the board's HTTP
port.

That changes what the **"accept an unverifiable certificate"** option is for:

- A board on your own network signs its own certificate, which nothing can
  verify — so the option has to be **on** for it to work at all.
- A board reached over the internet through a proxy has a **real** certificate,
  and checking it is exactly what protects the link. Leave the option **off**
  there.

### USB relay (custom commands)

For any board on a COM port whose frames you know. The unbranded eight-channel
boards sold for a few euros answer to whatever their firmware was given, and no
two of them agree — so rather than a driver per purchase, you give OpsLog the
bytes. Pick the COM port, the baud rate (9600 on nearly all of them) and the
number of channels, then type the ON and OFF frame of each relay.

| Relay | ON command | OFF command |
|---|---|---|
| 1 | `0A01` | `0A00` |
| 2 | `0A02` | `0A00` |
| 3 | `0A04` | `0A00` |
| 4 | `0A08` | `0A00` |

**Hex or text.** `0A01`, `0a 01`, `0x0A,0x01` and `A0 01 01 A2` are all read as
bytes — spaces, commas, colons and `0x` are ignored. Anything that is not pure
hex is sent as text, with `\r`, `\n`, `\t` and `\xNN` understood: `ON1\r`. To send text
that happens to look like hex, quote it: `"ABBA"`.

**One frame often carries the whole board.** In the table above the second byte
is a bitmask, so `0A00` means "every relay off" and is the OFF command of all of
them. That is the right answer for an antenna switch, where one way is live at a
time.

Nothing is read back, as on every board of this kind: the panel shows what was
sent, and the **Test** button only checks that the COM port opens.

### HTTP relay (home-made / generic)

For any box that switches on a plain HTTP GET: an ESP8266 with a web page, a
Shelly, a Sonoff on third-party firmware, a qro.cz board, a home-brew switch.
Pick the relay count, name the relays, and give the addresses.

There is **no Host field and no connection test**. This device type has no
address of its own — each relay carries its own full URL, and they need not
even be on the same box. Nothing is read back either: OpsLog remembers what it
commanded, so after a restart each managed relay is re-commanded once.

**Two ways to give the addresses**, and you can mix them.

**A — one URL per relay.** The reason this type exists: a hand-made switch
often has addresses with nothing in common between channels.

| Relay | ON URL | OFF URL |
|---|---|---|
| 1 | `http://192.168.1.9/FF0101` | `http://192.168.1.9/FF0100` |
| 2 | `http://192.168.1.9/relay2/on` | `http://192.168.1.9/relay2/off` |

**B — one pattern for the whole board**, with the relay number filled in:

```
ON  pattern:  http://192.168.1.9/relay?n={relay}&state=on
OFF pattern:  http://192.168.1.9/relay?n={relay}&state=off
```

#### Substitutions

| In a URL or a pattern | Becomes |
|---|---|
| `{relay}` | the relay number, 1-based |
| `{relay-1}` | the relay number counting **from zero** — for boards whose channels are 0, 1, 2… |
| `{value}` | **that relay's label**, from the *Relay labels* row below |

`http` may be left off — it is assumed. `https` works and is used as typed.

`{value}` is for a switch addressed by antenna name rather than by channel
number. Name relay 1 **Ant1**, and:

```
Per-relay ON URL for relay 1:   http://10.10.10.100/relay?on={value}
Sent:                           http://10.10.10.100/relay?on=Ant1
```

Rename the antenna and the address follows it — the name on the button and the
name on the wire cannot drift apart, because they are the same text. A label
with a space or an accent is percent-encoded automatically. A relay whose URL
uses `{value}` **must have a label**; the editor warns you while you type.

A per-relay URL always wins over the pattern, so you can write a pattern for
the seven ordinary channels and one full URL for the odd one out.

### Manual switching

Every relay is a button in **Station Control** — click to toggle. The generic
HTTP board is never greyed out (there is no connection to wait for); the other
types are enabled once the board answers.

---

## Relay automatic control

Settings → **Relay automatic control** turns relays by frequency or band, the
equivalent of PstRotator's automatic control. Each relay of each configured
board gets a rule:

| Mode | Meaning |
|---|---|
| **Off** | OpsLog never touches this relay. |
| **Band** | ON while the current band is one of the bands you tick. |
| **Frequency** | ON while the frequency is inside a kHz range you type. |
| **Time** | ON inside a daily window, whatever the radio does. |
| **Azimuth** | ON while a rotor points into a sector. |

**+ time window** on a Band or Frequency rule adds the window as a second
condition: both must hold — "160m and from 18:00 to 07:00" is a receive antenna
for the night. A window whose start is later than its end runs past midnight.
Times are local unless **UTC** is ticked. Day buttons pick the days the window
**opens** on (none = every day): a Saturday night window still holds at 02:00 on
Sunday. The clock is checked every 30 seconds, and a window that cannot be read
leaves the relay where it is.

**+ azimuth** adds a sector, in degrees, read from one rotor or from whichever
is active. The start is included and the end is not, so two neighbouring
sectors are never on together; a start larger than the end runs through north
(315 – 45). A four square on 40 m is four relays, each "Band 40m + azimuth" on
its own quarter.

For an antenna steered by relays rather than a motor, add a rotor of type
**Virtual** in Settings → Rotator. It has no connection: the compass, the map
click, the auto-turn on the call being entered and the band follow move it like
any other, and its direction is kept across a restart.

**Nothing is switched while transmitting.** A change that arrives during TX is
applied as soon as the radio is back in receive.

### Directions (switched arrays)

When a direction is a **combination** of relays, a rule per relay cannot say
it. **Directions** is a table instead: one row per direction, its sector, and
a tick for each relay that row closes. Every relay of the table not ticked on
the row is opened.

| Direction | Sector | R1 | R2 | R3 | R4 |
|---|---|---|---|---|---|
| NE | 0 – 90 | ✓ | ✓ | ✓ | |
| SE | 90 – 180 | | | | |
| SW | 180 – 270 | | | ✓ | ✓ |
| NW | 270 – 360 | ✓ | | | ✓ |

Each table has a rotor (usually a virtual one) and, optionally, its bands.
Outside its bands, with no known direction, or in a gap between the sectors,
the table leaves its relays where they are. A relay in a table overrides a
per-relay rule on the same output.

Example — a three-way antenna switch on a KMTronic board:

| Relay | Label | Mode | Setting |
|---|---|---|---|
| 1 | Beam 20-10 | Band | 20m, 17m, 15m, 12m, 10m |
| 2 | 40 m dipole | Band | 40m |
| 3 | 80 m inverted-V | Band | 80m, 160m |
| 4 | 6 m preamp | Frequency | 50000 – 54000 kHz |

Rules to know:

- A relay is only switched when it is **not already** in the wanted position.
  On the first evaluation after launch OpsLog reads the boards' live state, so
  a relay already correct is left alone rather than clunking.
- An **unknown** frequency or band changes nothing. When CAT disconnects the
  frequency reads zero, and treating that as "out of range" would switch every
  relay off.
- The rules follow **your radio**. Changing band in the QSO entry strip drives
  the rig, the rig reports back, and the relays follow. **Without a CAT
  connection** the Band selector itself is the band change, and the relays
  follow that instead — unless the band or frequency 🔒 is on, which means the
  entry is deliberately decoupled from the rig (logging an old contact) and no
  hardware should move.

### Releasing the relays when OpsLog closes

**Release the relays managed here when OpsLog closes** drops every relay that
has a Band or Frequency rule on the way out, so leaving the shack does not leave
the antenna relays energised overnight.

Only the relays with a rule. The other outputs on the same board are whatever
you wired them to — a power contactor, a PTT line, a fan — and OpsLog has no
business switching those off on its way past. A relay set to **Off** here is not
one of ours.

It runs as a shutdown step, with the boards still open, and you will see it in
the closing progress list. A board that does not answer is logged and the rest
are still released. The next launch reads the boards and puts back whatever the
current band calls for, so nothing has to be restored by hand.

The qro.cz switch is not swept: its six ways share one output, so there is no
"all off" to go to, and it keeps the antenna it has.

For a switch driven by a URL or a UDP message rather than by a relay board, see
[[Connections]].

---

## Wattmeters

**Settings — Hardware — Wattmeters**, where the **Meter** list picks which one.

### TelePost LP-100A

**Settings — Hardware — Wattmeters.** A COM port and a speed (115200, which is
the meter’s own and is not settable on it) and OpsLog reads the LP-100A over its
USB port: forward and reflected power, SWR, return loss, dBm, and the load as
Z, phase, R and X.

**One program at a time owns a COM port.** The usual failure is the meter’s own
monitor or the UDP bridge already holding it — close that first, and the log says
so by name when the port will not open.

The reading appears in three places: the settings panel while you are setting
it up, a **widget** beside the rotor and the amplifier (the signal icon in the
widget row shows and hides it), and a card in **Station Control**. Forward,
reflected and SWR are the three meters; the button under them is the meter’s
own Average / Peak / Tune key, which only ever steps on — the LP-100A has no
command that sets a mode.

Reflected power and return loss are **derived from the SWR**, which is what the
meter does in the other direction anyway: exact, not an approximation.

### MetroPWR FX773 / FX775

Read over its **USB port**, at **115200 baud** unless you changed the speed on
the meter. The meter talks by itself; OpsLog only listens.

It appears in the same three places as the LP-100A. The card shows **PEP** and
**average** forward power (the meter measures both
at once, so there is no mode button), reflected power, the **SWR**, the
frequency it counts, the coupler **channel** (CH1 / CH2), its **supply**
voltage, R / Z / X, and the positions of its two antenna switches, **A** and
**B**.

**Read only.** OpsLog shows where the switches are and never moves them: an
antenna switched under power is the one costly mistake a wattmeter link can
make. Change them on the meter.

## Bench power supply

Settings → **Power supply**. A programmable supply on a serial port speaking
**Modbus RTU** — BSIDE, Wanptek and the other supplies that use function codes
03 and 06.

Give the COM port. The other two fields are the factory settings and only need
changing if you changed them on the supply: **9600 baud**, **Modbus address 1**
(8 data bits, no parity, 1 stop bit).

A card appears in **Station Control**: an **Output** on/off button, the measured
volts / amps / watts, and — in small type — the voltage and current the supply
is *set* to. That pairing is the useful part: `13.80 V set` beside `0.020 A`
says at a glance that the supply is on and the radio is drawing nothing.

> **OpsLog only ever writes the output on/off.** The supply's register map also
> exposes the voltage and current set points and the three protection trip
> levels, and none of them belong to a logbook — a wrong value there is 30 V
> where a radio expected 13.8. They are read and displayed, never changed.
> Set them on the supply's own front panel.

If the protection has tripped, the card says so with the supply's status word.

---

## Station Control

The Station Control tab is a dashboard of fixed-width panels that wrap to fill
the window — amplifier(s), tuner, relays, rotator, power supply, Ultrabeam…
Drag a panel by the grip on its left edge to reorder; the order is remembered.
A column-count selector (Auto / 1–6) caps how many sit side by side.
