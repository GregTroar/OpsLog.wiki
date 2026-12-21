# Settings reference — Radio, keyer and antennas

> 🇫🇷 Cette page en français : **[Référence des réglages — Radio, manipulateur et antennes](Settings-Reference-Radio-fr)**

Every setting of the **Hardware Configuration** group of Settings, in the order
the sidebar shows them: **CAT Interface**, **Rotators**, **CW Keyer**,
**microHAM**, **Ultrabeam / Steppir**, **Antenna Switches** and **Antenna
Tuners**. This page says what each box does and when to touch it; the feature
pages linked in each section explain how the features work.

Unless a section says otherwise, the settings belong to the **active profile**
and are applied when you press **Save** at the bottom of the Settings window.

---

## CAT Interface

The link to the radio: OpsLog reads the frequency, band and mode into the entry
strip, and tunes the radio when you click a spot. Background: [CAT Control](CAT-Control).

### Radios

The block at the top holds **one configuration per radio**. Everything below it
in the panel belongs to the radio selected here.

- **Radio** (dropdown) — the radio whose settings you are editing. Changing it
  saves the current radio first. In daily use you switch radios from the **CAT
  button in the status bar**; the logbook and the rest of the station stay as
  they are.
- **Name (e.g. FTDX10)** — the name shown in the dropdown and on the status-bar
  button. Optional, but useful as soon as you have two radios.
- **+** — adds a radio, **copied from the current one**, so a second rig of the
  same kind only needs its port changed.
- **Bin icon** — removes the selected radio. Disabled while only one is left.
- **MY_RIG** — text written into the MY_RIG field of every QSO made with this
  radio (e.g. `IC-7610 + PGXL`). Leave it empty to keep the previous behaviour
  (MY_RIG coming from the operating conditions, if any).

### Common settings

- **Enable CAT** — the master switch. While it is unticked nothing connects,
  even if everything below is correct; a yellow notice says so. Untick it to
  log without a radio, or while another program must hold the rig.
- **Radio** (make) — the make of the radio, or the program that holds it:
  *OpsLog Master (remote station)*, *OmniRig (any rig)* (Windows only), *FLRig
  (any rig)*, *Hamlib rigctld (any rig)*, *Elecraft K3 / K4*, *Expert
  Electronics / SunSDR (TCI)*, *FlexRadio (SmartSDR)*, *Icom*, *Kenwood*,
  *Xiegu*, *Yaesu*. The fields further down change with this choice.
- **Connection** — shown only when the make can be reached in more than one way:
  *USB / serial*, *RS-232 to Ethernet (serial bridge)* (Kenwood, Elecraft) or
  *The radio's own network protocol* (Icom LAN/internet).
- **Model** — Yaesu only; see [Yaesu](#yaesu).
- **Poll interval (ms)** — how often OpsLog asks the radio for its state, for
  every radio. 50–2000 ms, default 250. On a serial link each poll costs a
  round trip: raise it if the radio stutters or drops commands, lower it for a
  snappier display.
- **CAT delay (ms)** — a pause between two commands, 0–500 ms, default 0. Raise
  it only for a rig that drops commands sent back to back (some older Kenwood
  and Yaesu sets).
- **Separate PTT port** — keys the transmitter on the RTS or DTR line of a COM
  port of its own instead of by CAT command, like WSJT-X's "PTT method
  RTS/DTR". Used by everything that keys through CAT: FT8, RTTY, the voice
  keyer, shared CAT and the PTT hotkey. Saved with this radio. Leave it on
  *— none, PTT by CAT —* unless your interface has a dedicated PTT port. It
  cannot be the CAT port itself: for that, use the radio's own PTT-line option
  (Icom, Xiegu). The **↻** button reloads the list of ports.
- **PTT line** — RTS (default) or DTR on that separate port. Greyed out while
  no separate port is chosen.
- **Transverter offset** — tick when the radio works on an IF and a transverter
  takes it to the real band. The radio shows its IF; OpsLog logs, spots and
  tunes on the real band. Leave it off for a radio used on its own bands.
  - **TX offset (MHz)** — what to add to the radio's frequency, e.g. `116` for
    a 28 MHz IF on 144 MHz. A negative value is allowed.
  - **RX offset (MHz)** — the receive side when it differs, for cross-band
    work such as QO-100 (up on 13 cm, down on 3 cm). `0` means "same as TX".
  - **None** — tick when the receive side has **no** offset at all (because 0
    already means "same as TX").
- **Default digital mode (when rig reports DIG)** — the mode shown and logged
  when the radio (or OmniRig) only says "digital". Default FT8; choose what you
  mostly run (FT4, RTTY, PSK31, JS8…).
- **Set the radio to USB for digital modes** — puts the radio in plain USB for
  FT8 and the like, instead of asking it for a data mode. For rigs whose CAT
  turns "digital" into RTTY/FSK. The QSO is still logged as FT8. Off by default.
- **Send CW to the radio as CW-R** — for operators who always work CW-R: a
  click on a CW spot puts the radio in CW-R. The QSO is still logged as CW.
  Off by default.
- **RTTY sets the radio to** — *RTTY (FSK)* (default) puts the radio in its
  RTTY mode; *LSB (AFSK)* or *USB (AFSK)* leave it in sideband for a sound-card
  RTTY program. The QSO is logged as RTTY either way. See
  [RTTY: AFSK or FSK](Audio-and-Keyers#rtty-afsk-or-fsk).
- **Log the CAT protocol** — shown for the Icom, Xiegu, Kenwood, Elecraft and
  Yaesu links. Writes every command and answer to the diagnostic log. Turn it
  on to report a radio that answers oddly, reproduce the problem, then turn it
  off: it fills the log quickly.

### Share CAT with other programs

A native link holds the radio's port exclusively; sharing lets WSJT-X, JTDX,
MSHV, Log4OM and others use the radio through OpsLog. See
[Sharing the rig](CAT-Control#sharing-the-rig-with-wsjt-x--jtdx--mshv-rigctld).

- **Share CAT with other programs** — starts the server. Off by default.
- **Protocol**:
  - *Hamlib NET rigctl — WSJT-X, JTDX, MSHV, Log4OM* — in the other program
    pick rig model **Hamlib NET rigctl** at `127.0.0.1:4532`. The usual choice.
  - *TCI — Expert Electronics* — for programs that speak TCI (WSJT-X Improved,
    JTDX…), `127.0.0.1:40001`. Worth trying when "Fake It" split fights your
    radio.
  - *Kenwood TS-2000 (TCP)* — for a program that knows radios but not rigctld:
    pick a Kenwood TS-2000 on a TCP port, `127.0.0.1:4533`.
  - *OpsLog remote station (CAT + audio)* — makes this PC the **station** of a
    [Remote Station](Remote-Station): another OpsLog operates the radio over
    the internet.
- **Sharing port** — each protocol has its own port: 4532 (rigctl), 40001
  (TCI), 4533 (TS-2000), 8300 (remote station). Change it only on a clash.
  When your own CAT is TCI, ExpertSDR probably already holds 40001 and OpsLog
  warns you: pick another port or share over Hamlib.

With the *OpsLog remote station* protocol:

- **Shared secret** — compulsory, **at least 12 characters**; the operating
  position must type the same one. This port keys a transmitter from the
  internet.
- **A position may also drive** — **the rotators** / **the amplifiers**. Both off
  by default: the radio travels with the link, but turning your antenna or
  putting your amplifier on the air is yours to grant.
- **Audio sent as** — the codec this end sends: *Opus (~55 kbit/s, best voice)*,
  *Compressed (~55 kbit/s)*, *Clear voice (~90 kbit/s)*, *Uncompressed
  (~150 kbit/s)*. Takes effect at the next transmission. Pick a lighter one on
  a slow link.
- **Audio buffer** — 40 / 80 / 120 / 160 ms. More means fewer clicks on a
  jittery link but more delay.
- **Record 10 s of the audio** — writes a short file of what this end sends to
  the sound card, to send along with a sound-quality report.

### PTT hotkey

- **Enable PTT hotkey** — a keyboard key that keys the transmitter while
  OpsLog has the focus. It uses the PTT method of **Settings → Audio** and falls
  back to CAT. Off by default.
- **Click to set a key** — click, then press the key (Esc cancels). Choose one
  you never type while logging: Pause, ScrollLock, or a footswitch mapped to
  one. **Clear** removes it.
- **Toggle mode (press to key, press again to unkey)** — off: the transmitter is
  keyed only while the key is held. On: one press keys, the next one unkeys.

### OmniRig

Windows only. Set the COM port, the baud rate and the radio model **in OmniRig
itself first**; OpsLog only chooses the slot.

- **OmniRig rig slot** — *Rig 1* or *Rig 2*, the two OmniRig slots.
- **VFO to read** — *As reported by the rig file* (default), *Always VFO A
  (main)* or *Always VFO B (sub)*. Force a VFO if the frequency looks frozen or
  follows the wrong one: some rig files declare the wrong active VFO.
- **This rig file calls CW "PM_CW_L" — tick if clicking a CW spot lands the
  radio in CW-R** — some rig files map CW and CW-R the other way round. Tick it
  only if CW comes out as CW-R. Applies at once.
- **Set mode before frequency** — sends the mode first, then the frequency. For
  older rigs that lose the mode after a band change. Off by default.

OpsLog and OmniRig must run at the same privilege level (both normal, or both
"as administrator"), or they cannot see each other.

### FLRig

FLRig is installed, configured and started outside OpsLog: it holds the radio,
OpsLog asks it.

- **FLRig host** — `127.0.0.1` unless FLRig runs on another machine.
- **Port** — 12345, FLRig's own default. Change it only if you changed it in
  FLRig.

### Hamlib rigctld

rigctld is installed, configured and started outside OpsLog, with your rig model
and serial port (e.g. `rigctld -m 1035 -r COM5 -s 38400 -t 4532`).

- **rigctld host** — `127.0.0.1`, or the machine that holds the radio (a
  station PC, a Raspberry Pi…).
- **Port** — 4532, Hamlib's default. If OpsLog also **shares** CAT over rigctl
  on the same port of this PC, OpsLog would ask itself: a warning appears, move
  one of the two.

### FlexRadio

Only the link is set here; panadapter spots, the per-band antennas and power and
the DAX options are in **Settings → FlexRadio**. See [FlexRadio](FlexRadio).

- **FlexRadio IP** — the radio's address on your network.
- **Port** — 4992, the SmartSDR API port. Leave it.
- **Detect radios** — listens for the radios' broadcast on the LAN and lists
  them; click one to fill the address and port. If nothing is found, check the
  radio is on the same network or type the address.
- **Reach the radio through SmartLink (no VPN, no port forwarding)** — for a
  radio that is not on this network. It **replaces** the address above, which
  is greyed out while it is on. Untick it to go back to the local network.
  - **FlexRadio e-mail** / **Password** — your SmartLink account. The password is
    sent to FlexRadio to obtain a token, then forgotten; OpsLog only keeps the
    token. **Sign in to SmartLink…** signs in.
  - **sign in through the browser instead** — if FlexRadio refuses the direct
    method: **Open the browser…**, sign in, then copy the whole address the
    browser ended on into **Address of the page the browser ended on** and
    press **Validate**.
  - **Radio** — once signed in, choose which of your radios to reach.
  - **Sign out** — forgets the token.

### Icom

Pick *Icom*, then the **Connection**: *USB / serial* or *The radio's own network
protocol*. See [Icom](Icom) and
[Remote Icom over the Internet](Remote-Icom-over-the-Internet).

USB / serial:

- **Icom CI-V port** — the radio's COM port. You can type a port as well as pick
  one (on Linux, a stable `/dev/serial/by-id/…` path).
- **Baud rate** — must match the radio's CI-V baud rate (1200 to 115200, default
  115200). Old radios behind a CT-17 converter may need 1200–9600.
- **Rig model** — sets the correct CI-V address and tailors the console
  (attenuator steps, available controls). *Other (custom address)* lets you type
  the address yourself.
- **CI-V address (hex)** — filled by the model; change it only if you changed the
  radio's CI-V address.
- **How the rig is keyed** — *CI-V command* (default), *RTS* or *DTR*. An IC-706
  (all marks) and an IC-718 have no CI-V PTT command: key them on the line your
  cable wires to PTT.

On the radio, set **CI-V USB Echo Back** to OFF and match the CI-V baud rate.

Network (the radio's built-in LAN server, replacing RS-BA1):

- **Rig IP / hostname** — the radio's address, on the LAN or over the internet.
- **Rig model** and **CI-V address (hex)** — as above.
- **Network user (ID)** / **Network password** — the radio's *Network User1* ID
  and password.
- **Rig network ports** — control / CI-V / audio. Empty means Icom's factory
  50001 / 50002 / 50003; fill them only if you changed them in the radio.
- **Stream RX audio over the network (experimental)** — receives the radio's
  audio over the same link. Leave it off if control misbehaves.
- **Play it through the speakers** — shown with the stream on. Untick to keep the
  stream silent; recordings and the voice keyer still work. Applies at once.

Close RS-BA1 and Remote Utility before connecting: the radio takes one such
session.

### Kenwood and Elecraft

See [Kenwood and Xiegu](Kenwood-and-Xiegu). **Connection**: *USB / serial* or
*RS-232 to Ethernet (serial bridge)*.

- **Kenwood COM port** and **Baud rate** (USB / serial) — must match the radio's
  menu. Default 9600.
- **Or over the network (host:port)** (serial bridge) — e.g.
  `192.168.1.50:4999`: the same CAT commands over TCP through ser2net or a
  serial-to-Ethernet adapter. Not the radio's own RJ45, and not Hamlib.
- **Lower the DTR and RTS lines on connect** — tick it only if the radio goes
  into transmit as soon as OpsLog opens the port (an interface reading DTR or
  RTS as PTT). Off by default.
- **Data modes (FT8/PSK…) use** — Kenwood only: *USB* (default), *DATA A —
  MD6+DT0 (Elecraft K3/K4)* or *Leave the rig's mode unchanged*. On a TS-590 /
  TS-990, keep USB or "unchanged" (the data mode is set on the radio): MD6
  would land on FSK. With *Elecraft K3 / K4* chosen as the make, data modes use
  DATA A automatically and this list is not shown.

### Yaesu

See [Yaesu](Yaesu).

- **Model** — **pick the radio you own**: it chooses between three different
  protocols. Modern sets (FTDX10, FTX-1, FTDX101, FT-991, FT-891, FT-710,
  FT-450, FTDX3000/5000, FT-2000, FT-950, or *Another modern Yaesu*) use ASCII
  CAT; FT-817/857/897, FT-100 and FT-847 use the five-byte binary CAT;
  FT-1000MP and FT-1000/1000D have their own. For an FT-847, the serial number
  decides which entry (the earlier ones cannot be read back).

Modern sets:

- **Yaesu CAT port** — on an FTDX10/FTDX101 over USB this is the **Enhanced**
  COM port, not the Standard one.
- **Baud rate** — must match the radio's menu (FTDX10/FTDX101 default 38400).
- **Lower the DTR and RTS lines on connect** — as for Kenwood: only if the radio
  transmits as soon as the port opens.
- **RTTY on USB (RTTY-U)** — off, the radio is set to RTTY-L (the usual
  convention); tick it if your FSK decoder wants the upper sideband.
- **Digital modes key with MOX (MX1)** — off, digital modes key with `TX1`, as
  WSJT-X does. Tick it only if FT8 transmits with no audio using `TX1`.

FT-817/857/897 family:

- **CAT port** and **Baud rate** (4800 / 9600 / 38400) — match the radio's CAT
  RATE menu.
- **Lower the DTR and RTS lines on connect** — as above.

FT-1000 family:

- **CAT port** and **Baud rate** (4800 to 38400, default 4800) — an FT-1000D
  runs at 4800 with no menu to change it; the MP offers the others. Choosing
  the wrong model reads every frequency out by a factor of 1.6.

### Xiegu

See [Kenwood and Xiegu](Kenwood-and-Xiegu).

- **Xiegu CAT port** — the radio's COM port.
- **Baud rate** — must match the radio's menu (G90 default 19200).
- **CI-V address (hex)** — factory address of the G90/X6100 family is `0x70`.
- **How the rig is keyed** — *CI-V command*, *RTS* or *DTR*. A **G90 ignores the
  CI-V PTT command**: pick the line your interface uses. OpsLog lowers both
  lines on connect, so the radio does not key when the port opens.

### Expert Electronics / SunSDR (TCI)

Enable the TCI server in ExpertSDR first (Options → TCI).

- **TCI host** — `127.0.0.1` when ExpertSDR runs on this PC.
- **Port** — default 40001 (ExpertSDR2). ExpertSDR3 uses 50001.
- **Show cluster spots on the panorama** — spots from OpsLog's DX cluster appear
  on the SDR panadapter. Off by default.

### OpsLog Master (remote station)

This PC is the **operating position**; the radio is on another OpsLog. See
[Remote Station](Remote-Station).

- **Station address** — public address, LAN address or overlay (Tailscale,
  ZeroTier) of the station.
- **Port (TCP + UDP)** — the port set on the station, default 8300.
- **Shared secret** — the same string as on the station, at least 12 characters.
- **Audio sent as**, **Audio buffer**, **Record 10 s of the audio** — as for the
  station, above; here they apply to what this position sends (your
  microphone). Receive audio plays on your *Listening* device, and the
  *Recording* device is the microphone (Settings → Audio).

---

## Rotators

One block per rotor, added with **Add rotor** and removed with the bin icon.
Background: [Maps and Antennas](Maps-and-Antennas#rotators).

### Per rotor

- **Name** — the rotor's name on the compass (default *Rotor 1*, *Rotor 2*…).
  The **Az** / **Az + El** badge beside it says whether this interface can
  follow a satellite.
- **Rotator type**:

  | Type | Connection, default |
  |---|---|
  | PstRotator (UDP) | UDP 12000 — enable PstRotator's UDP listener (Setup → Communication → UDP) |
  | Hamlib rotctld (TCP) | TCP 4533, to a rotctld already running |
  | Rotator Genius (4O3A, native) | TCP 9006 |
  | GS-232 azimuth controller (microHAM ARCO, ERC) | LAN 4001 or COM 9600 baud; controller set to Yaesu GS-232A |
  | ERC-M by DF9GR (Yaesu G-5500 az/el) | LAN 4001 or COM 19200 baud; GS-232 emulation |
  | Green Heron RT-21 / Hy-Gain DCU-1 (Rotor-EZ, RotorCard DXA) | LAN 4001 or COM 4800 baud |
  | Green Heron GH Everywhere (server, TCP) | TCP 17220 |
  | SPID / AlfaSpid (RAS, BIG-RAS, MD-01, MD-02) | COM only, 600 baud |
  | EasyComm II (SatPC32, Gpredict, K3NG…) | TCP 4533 or COM 9600 baud |
  | Prosistel (D series, Combi-Track) | LAN 4001 or COM 9600 baud |
  | Virtual (no hardware — steers relays) | none: a direction the relay rules read (four-square, switched arrays) |

  Choosing a type fills its default port and baud rate.
- **Rotator #** — Rotator Genius only: which of its two outputs this rotor is.
- **This Rotator Genius drives two rotors (adds a second one)** — makes one
  Rotator Genius entry two rotors, each with its own name, antenna, offset and
  bands.
- **SPID protocol** — *Rot2Prog (RAS, BIG-RAS/HR, MD-01, MD-02)*, az + el at 600
  baud, or *Rot1Prog (azimuth only)* at 1200 baud. Must match the controller; a
  wrong choice never answers.
- **Prosistel model** — *D series — azimuth*, *D series — elevation*,
  *Combi-Track — azimuth + elevation*, *D elevation with a CBOX azimuth*. Not
  cosmetic: a D speaks whole degrees and a Combi-Track tenths, so the wrong
  model turns the antenna ten times too far.
- **Connection** — *Network (LAN)* or *USB (serial COM)*, for the types that
  have both.
- **COM port** + baud rate (serial) — the controller's port and speed; must match
  the controller.
- **Host / IP** + **TCP port** / **UDP port** (network) — the controller,
  bridge or program address. `127.0.0.1` for PstRotator on this PC.
- **This rotator has an elevation axis (VHF / satellite)** — PstRotator, rotctld
  and Prosistel only, where OpsLog cannot know: tick it if the mast really has
  an elevation motor, so it can be chosen for satellite tracking.
- **Rotator range** — 360° or 450°, for the controllers OpsLog drives itself
  (ERC-M, EasyComm). 450° lets a pass go through north without unwinding; leave
  360° unless the mast really has the overlap.
- **Offset °** — the difference between what the controller says and where the
  antenna points (a sensor a few degrees out). Added to every reading and taken
  off every order. 0 by default.
- **Antenna** — shown with more than one rotor: *Standard antenna* or
  *Motorized (Ultrabeam/SteppIR)*. Set *Motorized* only on the rotor that
  carries the motorized antenna.
- **Intelligent rotation** — motorized antenna only: turns to the nearer of the
  bearing and its reciprocal and reverses the antenna's pattern, saving rotor
  travel.
- **Band** row — the bands this mast carries. A band belongs to one rotor at a
  time: one taken elsewhere shows the other rotor's name, and a click moves it
  here. On a band change the compass switches to the rotor carrying the band.
- **Offset °** row (under each ticked band) — an offset for this band, added to
  the rotor offset; e.g. a 40 m dipole fixed at 90° to the tribander.
- **Rotor 2 name**, **Offset ° 2**, **Rotor 2 antenna** (and its band row) — the
  second rotor of a dual Rotator Genius.
- **Test (point to 0°)** / **Test rotor 1** / **Test rotor 2** — checks the link.
  PstRotator and a Rotator Genius are sent to 0°; a SPID, ARCO, DCU-1 or GH
  Everywhere is only asked its heading and nothing moves.

### For all rotors

- **Stop** — stops every rotor. **Park** — PstRotator only, sends it to its park
  position.
- **Dial** — *World map (new)* or *Classic dial* for the rotor widget.
- **Compact mode** — only the dial and the short/long-path azimuths; the
  quick-turn buttons and controls are hidden, and you turn the antenna from the
  bearing pill in the entry strip.
- **Quick-turn buttons** — up to eight buttons, each a **Name** (6 characters)
  and an azimuth. They start out computed from your square, so they point at
  those regions from here. **Add button** adds one, the bin removes one,
  **Recompute from my square** starts them again (after a move, for example).

---

## CW Keyer

Background: [Audio and Keyers](Audio-and-Keyers#cw-keyer).

### General

- **Enable CW keyer (shows the keyer panel)** — turns the keyer on and shows its
  panel and macro keys.
- **Keyer engine**:
  - *WinKeyer (K1EL, serial)* — a WK1/2/3 on a COM port.
  - *Serial port (DTR=CW / RTS=PTT)* — OpsLog keys a serial line itself (Yaesu
    SCU-17, a home-made interface, the FTDX10's second port).
  - *Icom CI-V (rig keyer)*, *Yaesu (rig keyer)*, *Kenwood / Elecraft (rig
    keyer)*, *FlexRadio (CWX)*, *TCI (SunSDR / Expert Electronics)*, *Hamlib rigctld (rig keyer)* — the
    radio's own keyer, over the CAT link already open. The CAT make must match;
    a warning says so when it does not.
- **ESC clears the callsign too (otherwise ESC only stops transmission)** — off,
  Esc only stops the CW; on, it also empties the call field.
- **ESM — Enter Sends Message (CW)** — N1MM-style: Enter sends F1 / F2 / F3
  depending on the QSO stage instead of logging straight away.
- **Connect the keyer when OpsLog starts** — WinKeyer and serial engines only.
  Leave it off if the keyer is not always plugged in.
- **Follow the other station's speed (CW decoder)** — sends at the speed the CW
  decoder reads, plus the **WPM** offset beside it (−20 to +20, negative =
  slower).
  - **Contest: only in S&P, not on RUN** — keeps your own speed while calling
    CQ in a contest.

### Rig keyers (Icom, Yaesu, Kenwood / Elecraft, FlexRadio, TCI)

- **Speed (WPM)** — the only keyer setting OpsLog sends; weight, sidetone and
  paddle mode stay the radio's own settings. The Yaesu rig keyer works on
  FTDX101 / FT-991A / FT-710; an FTDX10 refuses it (use the serial engine). TCI
  has no type-ahead correction. FlexRadio needs break-in on; Icom needs SEMI or
  FULL break-in.

### Serial port engine

- **Keying COM port** — the port whose lines key the radio. Not the CAT port nor
  the CAT's separate PTT port, which are already open.
- **CW key line** — *DTR = CW, RTS = PTT* (default) or *RTS = CW, DTR = PTT*.
- **Speed (WPM)** — 10 to 99.
- **Farnsworth** — character speed for Farnsworth spacing; 0 = off.
- **Lead-in (ms)** / **Tail (ms)** — delay between PTT and the first element, and
  how long PTT is held after the last one. Active only with **Key PTT line**.
- **Key PTT line** — raises the PTT line while sending. On by default with this
  engine: without it, the rig drops to receive between words.
- **Invert keying (active-LOW)** — tick it only if the rig transmits at rest or
  keys backwards.
- **Key down (hold)** — a test button: holds the key line down while pressed (10 s
  maximum). Watch the rig's TX light while you change one setting at a time.

### WinKeyer engine

- **Serial port** — the WinKeyer's COM port.
- **Baud** — 1200 (the WinKeyer standard) or 9600.
- **Speed (WPM)** — 10 to 99, default 25.
- **Weight** — 10–90, default 50: element weight.
- **Lead-in (ms)** / **Tail (ms)** — PTT lead-in and hang after sending (defaults
  10 / 50).
- **Ratio (33-66)** — dah/dit ratio, 50 = standard 3:1.
- **Farnsworth** — 0 = off.
- **Sidetone (Hz)** — the keyer's sidetone pitch, default 600.
- **Paddle mode** — Iambic B, Iambic A, Ultimatic or Bug.
- **Swap paddles** — for a left-handed or reversed paddle.
- **Auto-space** — the keyer inserts letter spacing when you pause on the paddle.
- **Key PTT** — the keyer drives its PTT output while sending.
- **Serial echo** — the keyer echoes each character it sends back to OpsLog.
- **Speed knob controls nothing** — the speed is set only in OpsLog and the
  keyer's knob is ignored (DXLog's "Pot controls: Nothing"). For a remote
  station, where the knob sits wherever it was left.
- **Key output** — *Output 1*, *Output 2* or *Both*: which keyer output keys the
  radio. Match your wiring.
- **PTT hang time** — 1 word + 1 / 2 / 4 / 8 dits: how long PTT stays up after
  paddle sending, proportional to the speed. Paddle only.
- **Log the keyer protocol (diagnostic)** — writes every byte exchanged with the
  keyer to the diagnostic log, for a bug report. Off again at the next start.

### CW message macros (F1…)

Twelve keys, F1 to F12, each with:

- **Label** and **Normal** text — what the button shows and sends. Variables:
  `<MY_CALL> <CALL> <STX> <STRX> <MY_NAME> <HIS_NAME> <MY_QTH> <GRID> <CONT_TX> <n>`;
  `*` = my call, `!` = his call; `<LOGQSO>` logs the QSO at that point;
  prosigns `<AR> <BT> <KN> <SK> <BK>`. An empty slot is hidden.
- **Contest label** and **Contest** text — sent instead while a contest session
  is running. Leave them empty to keep the normal one for that key.

---

## microHAM

**Windows only** (microHAM Router does not exist elsewhere). Plays the memories
of a microHAM keyer through Router's control port. These settings have their own
**Save** button and are kept for the whole station, not per profile. See
[microHAM keyer](Audio-and-Keyers#microham-keyer-router).

- **Enable microHAM control** — shows the microHAM button in the toolbar.
- **Router control port** — the virtual COM port Router assigns to the keyer's
  CONTROL channel (not the CAT or the CW port). **↻** reloads the list.
- **CQ loop gap (s)** — 0 to 9 seconds between two repeats of a looped message,
  default 3.
- **MK2R focus buttons (SO2R)** — adds the TX/RX radio-focus buttons for an
  MK2R/MK2R+. Leave it off on a single-radio keyer.
- **Message names** — labels for the nine memory buttons (12 characters max);
  empty shows M1…M9.
- **Save** — saves this page. The dot beside it shows whether the port is
  connected, or the last error.

---

## Ultrabeam / Steppir

The motorized antenna. Background:
[Maps and Antennas](Maps-and-Antennas#motorized-antennas-ultrabeam--steppir).

- **Enable antenna control** — connects to the controller and shows the antenna
  widget.
- **Antenna type** — *Ultrabeam* or *SteppIR*.
- **Connection** — *Network (TCP)* (a serial-to-Ethernet bridge) or *Serial
  (COM)*.
- **Serial port** — the controller's COM port. For an Ultrabeam over its USB
  cable, it is the cable's **second** port. A SteppIR uses its **DATA OUT** DB9
  port.
- **Baud** — fixed at 19200 for an Ultrabeam; for a SteppIR choose the rate set
  in the controller (default 9600).
- **Host / IP** and **TCP port** — the bridge's address and port (default 23).
- **Follow rig frequency (auto-tune the antenna)** — retunes the antenna when the
  radio moves. Off: the antenna is tuned only from its widget.
  - **When the antenna is allowed to re-tune** — *Every frequency change* (best
    resonance, motors run constantly), *Past a step* (default: follows a QSY,
    ignores tuning around) or *Band change only* (motors move a few times a
    day).
  - **Re-tune step** — 25, 50 (default) or 100 kHz, in *Past a step* mode.
  - **Flex port** — only on a FlexRadio with several antenna ports: the port the
    antenna is wired to, so it follows the slice on that port. *Active slice*
    (default) follows whichever slice has the focus.
- **Covered bands** — the bands the antenna may be tuned to; click to toggle.
  Under each selected band, the frequency (kHz) its band button tunes to. Leave
  it empty for the default shown.
- **Inhibit transmission while the antenna is moving** — blocks transmit while
  the elements travel. Needs a FlexRadio in API mode; no effect with other
  radios.
- **Switch the controller off and on again when it stops answering** — for a
  controller that only recovers when its power is pulled, plugged into one of
  your relay boards. Never fires while transmitting.
  - **Relay** — the board, then the relay that feeds the controller. **Check the
    number twice**: it switches mains power with nobody watching.
  - **Silent for (s)** — how long the controller must stay silent before a
    power cycle (default 180, minimum 30).
  - **off for (s)** — how long the power stays off (default 10).
  - **tries** — how many power cycles before giving up until it answers again
    (default 3).
- **Test connection** — opens the link and waits for a status frame.

---

## Antenna Switches

**Make** chooses which switch you are **looking at**, not which one you have:
each make keeps its own enable box, and several can run at once. See
[Amplifiers and Switches](Amplifiers-and-Switches).

### Antenna Genius (4O3A)

Over TCP on port 9007, so only the address is needed.

- **Enable Antenna Genius control** — connects and shows the A/B antenna-switch
  widget.
- **Host / IP** — the switch's address.
- **Remote password** — only when reaching the switch remotely; blank on the
  local network.
- **Use the selected antenna as MY_ANTENNA** — writes the antenna selected on the
  switch into every QSO, ahead of the band's default antenna. Off by default:
  leave it off if your antennas are named differently in the switch and in the
  operating conditions.
- **The radio's ANT1 jack is wired to** — *Port A* or *Port B*. Station wiring
  that neither the radio nor the switch can report; ANT2 then goes to the other
  port.

### qro.cz Easy Controller

Easy Controller (IP) in front of a 6-to-2 switch.

- **Enable the qro.cz controller** — connects and shows the widget.
- **Host / IP** — the controller's address.
- **Port** — 59 on the units seen so far.
- **Antenna names** — six names; the controller only reports a number, so these
  are what the widget shows.

### microHAM TRIO

Beta. Shows the radio that has focus and its six antennas, and selects one.

- **Connect to the microHAM TRIO** — connects to the box.
- **Host / IP** — the TRIO's address (e.g. `trio.local`).
- **Web user** / **Web password** — only if a web password is set on the TRIO.
- **TRIO input of the radio OpsLog drives** — *Whichever radio has focus*
  (default), or RADIO 1 / 2 / 3. The TRIO only describes and switches the
  focused radio; OpsLog switches antennas only when that is its own radio, and
  never while transmitting.

The TRIO accepts one network session at a time: while OpsLog is connected, its
web page in a browser is disconnected, and the other way round.

---

## Antenna Tuners

As for the switches, **Make** chooses the tuner you are looking at; each keeps
its own enable box.

### Tuner Genius XL (4O3A)

- **Enable Tuner Genius control** — connects and shows the tuner widget and
  cards.
- **Host / IP** — the tuner's address. The TCP port is fixed at 9010.
- **Remote code** — only when reaching the tuner remotely; blank on the local
  network.

### Palstar HF-AUTO

Automatic tuner on a serial port.

- **Enable Palstar HF-AUTO** — connects and shows the tuner widget.
- **COM port** — the tuner's serial port.
- **Baud** — 4800 (default), 9600, 19200 or 38400; match the tuner.
- **Follow TX frequency** — sends the radio's transmit frequency to the tuner
  once it has been stable for a moment, so it preselects for the band. Leave it
  off to tune only from the tuner itself.
- **Dummy load on ANT3** — tick only if a dummy load is connected to the tuner's
  ANT3 output: it enables the dummy-load switching (ANT3 in bypass, and back).
