# CAT Control

> 🇫🇷 Cette page en français : **[Pilotage CAT](CAT-Control-fr)**

OpsLog has **twelve CAT backends** (Settings → CAT). Each auto-reconnects and
connects *non-blocking*, so a powered-off radio never freezes the app. Backends
are named by **how the radio is reached**:

| Backend | Use it for |
|---------|-----------|
| **OmniRig** | Any OmniRig-supported rig (Rig 1 / Rig 2, hot-swap). **Windows only** → [[Platforms]] |
| **Hamlib rigctld (any rig)** | The NET rigctl daemon every other program in the shack already talks to — any radio Hamlib knows, and a radio another logger is already holding. |
| **FLRig (any rig)** | W1HKJ's rig-control program over XML-RPC — the fallback for a radio with no native backend, and the right choice on a station already running it for fldigi. |
| **FlexRadio (API)** | FlexRadio 6000/8000 over the TCP API, on the LAN or through **SmartLink**. → [[FlexRadio]] |
| **Yaesu (USB)** | The modern ASCII sets: FTDX10 / FTDX101 / FT-991 / FT-710 and relatives, direct serial — no OmniRig. → [[Yaesu]] |
| **Yaesu FT-817/857/897** | The five-byte binary CAT, FT-100 and the two FT-847s included. A separate protocol, hence a separate backend. → [[Yaesu]] |
| **Yaesu FT-1000 family** | FT-1000, FT-1000D, FT-1000MP and Mark-V — the same five-byte frame, a different command set again. Pick the right model: the MP reads its VFO in 1.6 Hz steps and the D in 10 Hz. → [[Yaesu]] |
| **Kenwood (USB, network)** | TS-590 / TS-890 / TS-990 / TS-2000, serial or a `host:port` serial bridge. → [[Kenwood and Xiegu]] |
| **Elecraft (K3 / K4)** | The same transport as Kenwood with the Elecraft specifics turned on (DATA A, the K4's own meters and its second noise reducer). → [[Kenwood and Xiegu]] |
| **Xiegu (USB)** | G90 / X6100 / X6200 / X5105 — CI-V with their reduced command set. → [[Kenwood and Xiegu]] |
| **Icom (CI-V USB)** | Any Icom over USB. → [[Icom]] |
| **Icom (CI-V network)** | An Icom's built-in LAN/internet server, replacing RS-BA1. → [[Remote Icom over the Internet]] |
| **TCI** | SunSDR / ExpertSDR2 and any TCI (WebSocket) server. |
| **Remote station (OpsLog)** | The radio is on another OpsLog, anywhere on the internet — CAT and audio over one encrypted link. → [[Remote Station]] |

All of them work on Windows, Linux and macOS **except OmniRig**, which is
Windows COM automation. Serial ports are `COM3` on Windows, `/dev/ttyUSB0` on
Linux and `/dev/cu.usbserial-…` on a Mac; OpsLog lists what is there.

### The port can be TYPED as well as picked

The port box offers what was detected and accepts anything you write into it.

**That is what Linux needs.** `/dev/ttyUSB0` is handed out in the order devices
appear, so it moves when another adapter is plugged in or the machine reboots.
The name that does not move is the by-id path:

```
/dev/serial/by-id/usb-Silicon_Labs_CP2105_Dual_USB_to_UART_Bridge_Controller_01AE28BA-if00-port0
```

`ls -l /dev/serial/by-id/` lists them. Paste one in and the radio is found
whatever number the kernel gave it this time. On Windows the same box takes a
COM number that never appeared in the list.

Once connected, frequency / band / mode follow the radio, clicking a cluster
spot tunes the rig, and (for Flex) cluster spots can be pushed to the panadapter.

## More than one radio

Settings → CAT holds a **separate configuration per radio**, and everything in
the panel below the selector belongs to the radio selected there. Switch between
them from the **CAT button in the status bar**: the logbook, the callsign and the
rest of the station stay exactly as they are — only the radio changes.

Each radio can carry its own **MY_RIG**, written onto every QSO made with it.
That is a different question from the per-band station in *Operating conditions*:
that one says what you planned to use, this one says which radio is keying.
Leaving it empty keeps the old behaviour.

If the master **CAT enabled** box is unticked, nothing below it connects — the
radio, the address and a detector that found the rig by name can all be right and
it still will not come up. OpsLog says so at the top of the panel.

## Sharing the rig with WSJT-X / JTDX / MSHV (rigctld)

A native backend holds the radio's serial port **exclusively** — so OpsLog can
serve its rig connection to other programs instead: **Settings → CAT → Share
CAT**. In WSJT-X / JTDX / MSHV / Log4OM pick rig model **Hamlib NET rigctl** at
`127.0.0.1:4532`. Works with every backend and both Hamlib command dialects.

OpsLog can also serve **TCI** on `127.0.0.1:40001` for programs that speak it
— and that includes WSJT-X Improved and JTDX, which have a TCI client of
their own, as well as anything driven through Hamlib own TCI backend.

**Worth trying when "Fake It" fights your radio.** TCI carries split natively,
so a client using it asks for real split instead of shifting the dial up for
the transmission and back down afterwards. That matters because a radio
refuses a frequency change for a tenth of a second at the end of an over,
while the PA settles — which is exactly when Fake It puts the dial back. An
IC-7760 shared over Hamlib answered "command rejected by the rig while setting
frequency" every few overs for that reason. OpsLog retries a refused write
now, on both servers, but not asking for it at all is better still.

One warning: if your own CAT backend *is* TCI, ExpertSDR is probably already
listening on 40001 on that PC — give the server another port, or share over
Hamlib instead. OpsLog flags the clash.

### Kenwood TS-2000 (TCP)

For a program that can talk to a radio but not to rigctld, the third
**Protocol** is **Kenwood TS-2000 (TCP)**, on `127.0.0.1:4533` by default. The
TS-2000 is the profile nearly every logger and digital-mode program has. In the
client, pick a Kenwood TS-2000 on a network (TCP) port.

It answers what such programs ask: VFO A and B (`FA`, `FB`), the status frame
(`IF`), the mode (`MD`), the receive and transmit VFO — `FT1` is split — PTT
(`TX` / `RX`), and `ID`, `AI`, `PS`. Anything else gets `?;`, the radio's own
answer, so the client does not wait out a timeout.

The TS-2000 has no data mode, so **a digital mode reads as USB**. A client that
then writes back the mode it was just told — WSJT-X does on every over — is
**not passed on to the radio**: plain USB would take it out of USB-D.

### The transmit state is published

A rigctl client asking `t` gets **1 while the radio transmits**, and the N1MM
**RadioInfo** datagram OpsLog sends ([[Connections]]) carries
**IsTransmitting** — so a program watching the rig sees the TX, not only the
frequency.

> Never point two programs at the same COM port. If another logger or WSJT-X
> opens the rig's port directly while OpsLog holds it, you get "port busy"
> errors, garbled CI-V frames and erratic rig behaviour. One master — OpsLog —
> and everyone else through the shared rigctl port.

## Transmitting from the keyboard

A **PTT key** can be assigned: while OpsLog has the focus, that key keys the
transmitter — held down by default (release to stop), or latched if you choose
toggle mode. It uses the **Audio → PTT** method (CAT / RTS / DTR) and falls back
to CAT keying.

Pick a key you never type while logging — *Pause*, *ScrollLock*, or a footswitch
mapped to one. OpsLog swallows the key, so it never lands in a field.

## Radio macros

Buttons that send **your own CAT commands** — a filter, an antenna, a menu
setting, whatever your radio's manual says — over the CAT link OpsLog already
holds. OpsLog does not interpret them: you know your radio, it only carries the
bytes.

The **Radio macros** button in the toolbar (shown while CAT is enabled) opens
the widget. **+** creates a button; right-click one to edit, move or delete it, or switch
on the **pencil** and click it.
In the editor:

- **Label**, and a colour.
- **Command** — one per line, in the radio's own syntax: `FA00014074000;` then
  `MD3;` on a Kenwood or Yaesu; hex on an Icom or Xiegu, either the bare
  command (`1A 05 00 71 01`, framed for you) or a whole `FE FE … FD` frame.
  `{wait 500}` on a line of its own pauses 500 ms.
- **Test** sends it and shows what the radio answered (*Sent, no reply* when it
  answers nothing, which most settings commands do).

The buttons are kept **per CAT backend**, inside each profile: an Icom hex
string sent to a Flex is noise, so changing the radio in Settings → CAT shows
that radio's buttons, and changing back finds the old ones untouched. The two
Icom links (USB and network) share one set.

They work on the Kenwood, Elecraft, Yaesu, Icom, Xiegu, FlexRadio and TCI
backends; on the others the widget says the backend does not take raw commands.
A Kenwood that is switched off still takes a macro, so `PS1;` can power it on.

## The band plan, and the mode following the frequency

**Settings → Band plan** holds the table that decides which mode a frequency
belongs to: the shading on the band maps, the mode shown for a cluster spot, and
the mode the radio is switched to when you click one. Correct it for your country
or your licence class.

The table runs from 160 m to 1 mm. Above 70 cm each band carries only its
narrowband corner — CW from the bottom of the segment every IARU plan agrees
on, phone 100 kHz up — and then says nothing about the rest of the band rather
than guessing at it. **QO-100** is in there: the narrowband transponder as
AMSAT-DL publishes it, beacon slots included, in 3 cm, and its uplink in 13 cm.
1.25 m and 33 cm are Region 2 allocations and appear only in that plan.

A band is a **list of boundaries**: each row carries a mode and the frequency it
*starts* at, and runs until the next row starts. So the "to" column is normally
the next row's "from", shown because that is how a band plan is read — move one
edge and you move exactly one edge, and a row cannot shadow another.

The **last row is the exception**: its end is the band's upper edge, a real
number with no next row to come from, so it is a field you can type in — here or
in the *Band edges* box, which writes the same value.

### Mode follows the frequency

**This is off unless you switch it on.** With it on, tuning into a segment
switches the mode — in OpsLog **and on the radio**. A segment that names a mode
is followed (arriving on an SSTV segment switches to SSTV, even from another
data mode); the family labels **DATA** and **SSB** leave your own choice alone,
so RTTY in a DATA segment and AM in a phone segment are untouched.

The same switch also covers the digital **calling frequencies** — 14.074 FT8,
14.080 FT4 and the rest.

**A mode you choose by hand wins.** Pick FT8 in an SSB segment and the plan
stops having an opinion until the VFO reaches a stretch that says something
else — so the mode stays, and the per-band TX power follows the mode you are
actually in rather than the segment you are sitting in.

> **Why it is off by default.** The plan has a view on the WHOLE band, not only
> on the calling frequencies, so switching it on changes what the dial does: a
> segment the plan calls DATA puts the radio into DATA, and below 7.100 that is
> the whole segment. It is also the wrong thing during a contest, which spreads
> well outside its segments. The switch is the first thing in the Band plan panel.

## Digital modes as USB

Some rigs' CAT layer resolves "digital" to RTTY/FSK, which is not where FT8
lives. **Send digital modes as USB** puts the transceiver in USB instead of
asking for the mode by name. The QSO is still logged as FT8 (or FT4, PSK…) —
only the radio is told USB.

## OmniRig

Pick **Rig 1** or **Rig 2** (the two OmniRig slots). Configure the actual COM
port / baud in OmniRig's own settings.

- **VFO to read** — some OmniRig rig files declare the wrong active VFO (an
  IC-7610 file declared VFO B). If the frequency looks frozen or follows the
  wrong VFO, force **A** or **B** here.
- **CW is CW-R** — OmniRig has two CW modes, and nothing says which one a rig
  file calls plain CW: some Icom files map `PM_CW_U` to CW, others to CW-R.
  Tick this and OpsLog asks for the other one. It applies at once; the radio
  does not have to reconnect.
- **CAT delay** — raise it above 0 if your rig drops commands sent
  back-to-back (some older Kenwood and Yaesu do).
- **Default digital mode** — OmniRig only ever reports a generic `DIG`. This is
  the specific mode OpsLog will show, and log, when it sees one.
- OpsLog and OmniRig must run at the **same privilege level** — one elevated
  ("as administrator") and not the other cannot see each other; OpsLog detects
  and names this case.

## FLRig

FLRig is W1HKJ's rig-control program: it owns the serial port, knows a hundred
radios, and publishes an XML-RPC interface other programs talk to. Pick **FLRig
(any rig)** and OpsLog becomes one of those programs.

**FLRig is installed, configured and started outside OpsLog.** OpsLog does not
launch it, does not write its files and has no opinion about which rig is on
the desk: set the radio, the COM port and the baud rate in FLRig itself, check
that FLRig moves the VFO, and only then point OpsLog at it. If FLRig is not
running, the link simply shows as down.

- **FLRig host** — `127.0.0.1` unless FLRig runs on another machine.
- **Port** — `12345`, FLRig's own default. Change it only if you changed it in
  FLRig (its *Config → Xcvr select → …* / command-line `--xmlrpc-server-port`).
- **Default digital mode** — the mode a digital QSO is logged as, as everywhere
  else.

What OpsLog asks FLRig for: the frequency, the mode, PTT and split, and it sets
the first three. Modes are the **radio's own names** read from FLRig at
connection (`USB-D` on an IC-7300, `DATA-USB` on an FT-991, `DIG` on an FT-817)
and matched to what you ask for, so nothing has to be translated through a
table that would be wrong for the next radio. A rig with no data position gets
plain USB or LSB for FT8, which is what you would do by hand.

Why use it rather than a native backend: for a radio OpsLog has no backend for,
and for a station already running FLRig for fldigi — the rig file, the PTT and
the baud rate are already right, and configuring a second control path for the
same radio is a chance to get it wrong twice. Where OpsLog does have a native
backend for your radio, prefer it: it talks to the rig directly, with no second
program in the path.

## Hamlib rigctld

`rigctld` is Hamlib's rig-control daemon: it owns the serial port, speaks to
every radio Hamlib knows, and serves the NET rigctl protocol on a socket — the
one WSJT-X, fldigi and Log4OM already use. Pick **Hamlib rigctld (any rig)** and
OpsLog becomes one of its clients.

**rigctld is installed, configured and started outside OpsLog**, exactly as
FLRig is. You start it with your own model and port, for example:

```
rigctld -m 1035 -r COM5 -s 38400 -t 4532
```

- **rigctld host** — `127.0.0.1` unless it runs on another machine. Another
  machine is the interesting case: it is how OpsLog follows a radio held by a
  station PC, or by another logger, without touching the serial port.
- **Port** — `4532`, Hamlib's own default.

What OpsLog asks for: the frequency, the mode with its passband, and split, and
it sets frequency, mode, PTT and split. The passband is **read, never written**:
a mode change asks for the rig's own default width for that mode, because the
filter you had on CW is not the filter you want on SSB and a logger has no
business choosing it.

### Not on the port OpsLog shares

OpsLog *serves* this same protocol — see **Share CAT** — and both default to
**4532**. Pointing the client at OpsLog's own server builds a ring: OpsLog asks
OpsLog, and nothing works while nothing says why. OpsLog refuses the connection
and names the port, but the simpler answer is that you rarely need both: if a
rigctld is already running on the machine, the radio is already shared, and
Share CAT has nothing left to do.

## Icom CI-V (USB)

- **Rig model** — pick your model from the dropdown; it sets the correct **CI-V
  address** automatically (or choose *Other* and type the hex address).
- **COM port** + **baud** must match the radio (set *CI-V USB Echo Back* **OFF**
  on the rig).
- The model choice also tailors the console (e.g. attenuator steps: 20 dB on an
  IC-7300, 6/12/18 dB on an IC-7610/7800).

Full console details: **[[Icom]]**.

## TCI

Enter the TCI host + port (default 40001). Gives freq / mode / PTT / split and,
optionally, panorama spots.

The **SunSDR console** tab (and Main-view pane) carries the transmit and
receive chain:

- Drive, tune drive, mic gain, and **MONITOR** with its level in the radio's
  own dB (-60 is silence, 0 is full).
- Volume, squelch in dBm, AGC with its **threshold** in dB, and the filter
  edges.
- **NB** with its **threshold and pulse duration**, **NR**, **ANF**, **NF**
  (the notch module), **ANC** (adaptive noise cancellation, which lifts a
  voice out of the noise), **BIN** (pseudo-stereo), and in CW **APF** and
  **DSE** — the last places each signal between your ears by pitch, so several
  stations inside one filter can be told apart.
- **RX MUTE** silences this receiver alone; MUTE silences the whole output.
- In a digital mode, the **DIGL/DIGU carrier offsets** (0-4000 Hz). These
  decide where the passband sits, which is why a station can be tuned to the
  right frequency and decode nothing.

Everything here is state the radio pushes unasked, so unlike a serial console
it costs nothing to leave open.

## Serial lines (DTR / RTS)

Windows raises the DTR and RTS lines when a serial port opens, and some
interfaces read one of them as **PTT** — the radio goes into transmit the moment
OpsLog connects. Others need the lines **high** to work at all. So:

- **Xiegu** always lowers both on connect (a G90 behind a DE-19 keyed on open),
  and has a setting for which line keys the rig.
- **Yaesu and Kenwood** have an option (off by default) to lower both lines on
  connect — turn it on only if your interface transmits as soon as OpsLog opens
  the port.
- **Icom CI-V** has always dropped them.

### A separate PTT port

**Settings → CAT → Separate PTT port** keys the transmitter on **RTS or DTR
of a COM port of its own** instead of by CAT command — an interface's PTT port
beside the CAT cable, as WSJT-X's "PTT method RTS/DTR". It is saved with the
radio, so each one in **More than one radio** keeps its own.

Set, it is used by everything that keys through CAT: FT8 and RTTY, the voice
keyer on CAT PTT, the shared CAT and the PTT hotkey. It cannot be the CAT port
itself, which is already open: for that, use the radio's own PTT-line setting
(Icom, Xiegu).

## Protocol trace

Settings → CAT can log the **raw protocol** (every CI-V frame, or every Kenwood
command, as hex/text) to the diagnostic log — invaluable when reporting a radio
that answers oddly. The checkbox shows whether the trace is really running.

## Notes

- The **digital sub-mode** (FT4 vs FT8) is inferred from the frequency.
- A radio reporting LSB or USB selects **SSB** in the entry form.
- **Per-band Flex RX/TX antennas** can be configured and are applied
  automatically on band change (Settings → CAT → FlexRadio).
- Split, RIT/XIT and other rig-specific features are exposed on each backend's
  control tab where supported.
