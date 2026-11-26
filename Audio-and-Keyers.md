# Audio and Keyers

> 🇫🇷 Cette page en français : **[Audio et manipulateurs](Audio-and-Keyers-fr)**

## CW keyer

A CW keyer with **macros** on F-keys (F1–F9; empty slots are hidden). The keyer
**engine** is selectable (Settings → CW Keyer):

- **WinKeyer** — K1EL WK1/2/3 over a COM port. The log names the generation
  detected, and a byte-level trace can be enabled for bug reports.
- **Serial port (DTR=CW / RTS=PTT)** — OpsLog keys CW by toggling a serial
  control line itself, the hardware method N1MM/WSJT-X use with a Yaesu SCU-17
  or a generic keying interface. No WinKeyer needed. Choose the COM port, which
  line carries CW, and *Invert keying* for interfaces that key backwards. This
  is also the engine for an **FTDX10** (whose CAT refuses `KY`), on the rig's
  second COM port.
- **Icom** — the radio's own keyer over CI-V (command `0x17`), no extra
  hardware, on the CAT port already set in Settings → CAT. Works over the remote
  link too. (Set break-in to SEMI/FULL or the rig keys the sidetone but stays in
  RX.)
- **FlexRadio (CWX)** — keys CW straight over the SmartSDR connection, with
  type-ahead and mid-send backspace. Put a slice in CW, and **break-in must be
  on** or nothing is transmitted.
- **Yaesu (rig keyer)** — the radio's internal keyer over CAT (`KY`), for the
  FTDX101 / FT-991A / FT-710 family. See [[Yaesu]].
- **Kenwood / Elecraft** — the `KY` command over the CAT link. This is the one
  for a **K3/K4**, whose single USB port *is* the CAT port.
- **TCI** — the radio's own macro keyer over the link already open. The radio
  can stop a message but cannot un-type one, so there is **no type-ahead
  correction** on this engine.

Every rig-keyer engine reuses the CAT connection, so there is nothing else to
wire up — but the CAT backend has to match: Icom CW needs the Icom backend,
CWX needs FlexRadio, and so on. OpsLog says so if they disagree.

On the rig keyers, **only the speed** is set from OpsLog (the radio's own KEY
SPEED). Weight, ratio, sidetone and paddle mode are the radio's settings.

**Keyer trace** writes every byte exchanged with a WinKeyer to the diagnostic
log. The WK1 / WK2 / WK3 command sets differ, and the trace is what shows which
command your firmware read differently. Turn it on, reproduce the problem, send
the log — it switches itself off at the next start.

**ESC** stops CW on whichever engine is active; typing a callsign aborts a
running macro. `<LOGQSO>` inside a macro logs the contact at that exact point.
**Auto-call** repeats a CQ with the gap you set measured *after* the message.

### Two sets of macros: everyday and contest

Each F-key holds **two messages**. The macro editor has three columns: the
label, the **Normal** text, and the **Contest** text.

While a contest session is running (the Contest tab's *Active* switch), every
key sends its **Contest** text. The rest of the time it sends the normal one.
Nothing is retyped at the start of a contest, and nothing has to be put back
afterwards.

**An empty contest box means "no special version of this one"**, not "send
nothing". Fill in the three that actually differ — the CQ, the report, the TU
— and leave the other nine alone: they go on sending what they always sent.

A typical pair:

| | Normal | Contest |
|---|--------|---------|
| **F1** | `CQ CQ DE <MY_CALL> <MY_CALL> K` | `CQ TEST <MY_CALL>` |
| **F2** | `<CALL> UR <STX> <STX> BK` | `<CALL> <STX>` |
| **F3** | `BK 73 TU <LOGQSO>` | `TU <MY_CALL> <LOGQSO>` |

This applies to everything that fires a macro: the keyer panel, the station
card, the F1-F12 keys, ESM below, and the auto-call loop. A slot filled in for
contests only appears during the contest and is hidden outside it.

Two variables are for these: **`<CONT_TX>`** is the exchange you are sending
this contact — the running serial, three digits as it goes out, or your fixed
exchange — and **`<CONT_RX>`** is what you typed in Rcv. `<CONT_TX>` is the same
string as the read-only Snt box in the entry strip, so the Morse and the screen
cannot say different numbers.

### ESM — Enter Sends Message

N1MM-style, for CW (Settings → CW Keyer). With the keyer on, **Enter** fires a
macro by QSO stage instead of logging: empty callsign → F1 (CQ); callsign
entered → F2 (report), focus jumps to RST; Enter in RST → F3 (TU), which logs
if the macro contains `<LOGQSO>`.

## CW decoder

The ear button in the toolbar switches it on and off. A line under the notices
shows the decoded text; the newest letter stays near the middle of the line.
Callsigns in it are **clickable**: one click fills the entry and looks the call
up, nothing is transmitted. The sending speed (wpm) is shown at the end of each
line, blank when the signal is too weak to time.

It only runs in **CW**: in any other mode the line hides and the decoder stops,
and both come back on the next CW. Without CAT it always runs.

The engine is **DeepCW**, a neural network trained on real CW (MIT licence,
github.com/e04/deepcw-engine). It is downloaded once, on first use (15 MB), into
the data folder. It copies cleanly down to about -6 dB in 2.5 kHz.

**Audio input** (Settings → CW decoder): leave it on *From radio* to use the
receiver audio set in Settings → Audio, or pick the device, e.g. *DAX RX 1* on a
Flex. Not *DAX IQ*: that is IQ, not audio, and is not offered. The tone must be
**between 400 and 1200 Hz**.

**Mode:**

- **One station** — the full model on the station you listen to. The deepest
  copy; the right choice behind a narrow filter.
- **Several stations** — every CW signal in the audio passband gets its own
  line, labelled with its tone (up to four), in the **CW — several stations**
  widget (button beside the ear); the strip keeps one line, the latest. Open the filter to give it
  something to separate.
- **Pile-up (FlexRadio IQ)** — OpsLog asks the radio for its IQ (no DAX driver
  needed) and decodes a window beside the DX, by default **+0.5 to +6.5 kHz**;
  negative values look below, and **only in split**. Every caller gets a line
  with its frequency in the widget, while the strip shows the station you
  listen to (**DX**) and, at its right end, where the DX listens. When a station in
  the window sends **5NN / 599 / TU**, it is the one the DX just worked, so the
  line *DX listens ≈ 14027.20 kHz* tells you where he is listening. Put the
  radio in **split** with the DX on the receive slice. With the panel's **599**
  button on, your transmit frequency follows those reports, plus its offset —
  see [[FlexRadio]] (*Chasing the pile-up*); no SDC needed. If the panadapter
  has no DAX IQ channel, OpsLog gives it channel 1.

## Digital Voice Keyer (DVK)

Record **F1–F6** voice messages and transmit them. Set the audio devices, PTT
method and gains in Settings → Audio.

- **PTT** method: CAT (whichever backend is active — every one supports PTT),
  RTS, DTR, or none (VOX).
- **Keyer audio arrives on the DATA / USB input** keys with the radio's *data*
  transmit command instead of the ordinary one (Kenwood and Yaesu only — see
  [Which PTT for the digital modes](#which-ptt-for-the-digital-modes)).
- **Auto CQ** repeats a CQ-labelled message on a timer until you stop it.
- The DVK refuses to transmit on non-phone modes — no speech on FT8.
- A **message level** control (Settings → Audio) drives the rig at the right
  level even from a quietly recorded microphone. If the rig transmits almost
  nothing, check its rear-input setting (on an FTDX10: SSB MOD SOURCE = REAR).

## Which PTT for the digital modes

**Settings → Digital modes → PTT** keys the radio for OpsLog's own FT8/FT4,
RTTY, PSK and WSPR. Kenwood and Yaesu have **two** CAT transmit commands:

| Radio | Ordinary key | Data key |
|---|---|---|
| Kenwood (TS-590, TS-890…) | `TX0` — front microphone | `TX1` — ACC2 / USB |
| Yaesu (native CAT) | `TX1` — the one WSJT-X uses | `TX1` too since 0.51.55 (it was `MX1`, MOX, which keys an FTX-1 on its microphone) |
| Every other radio | one PTT, the same for both | |

The four choices:

- **Auto** — the voice keyer's PTT when it is RTS or DTR; when it is CAT (or
  not set), the **data key**.
- **CAT (data input)** — always the **data key**.
- **Same as the voice keyer** — exactly the voice keyer's PTT
  (Settings → Audio), including its *Keyer audio arrives on the DATA / USB
  input* box: ticked = data key, unticked = ordinary key.
- **None (VOX)** — OpsLog does not key; the radio's VOX does.

**Test PTT works but FT8 does not transmit** (or transmits with no power): the
data key is the wrong one for that radio. Choose **Same as the voice keyer**
with the DATA / USB box **unticked** — the ordinary key, as WSJT-X does. Seen
on a Yaesu FTX-1.

On a Kenwood it is the other way round: the ordinary key opens the front
microphone, so keep **CAT (data input)** or **Auto**.

## RTTY: AFSK or FSK

The RTTY panel's **AFSK / FSK** switch chooses how an over is sent.

- **AFSK** — OpsLog plays the two tones to the radio, which is in USB-D or a
  data mode. Set the TX level with the slider.
- **FSK** — the radio is in its **RTTY** mode and makes the signal itself:
  its own shift, its narrow RTTY filter, no audio level or ALC to set. OpsLog
  only keys its FSK input on a serial line.

For FSK choose the **port** and the **line**:

- **CAT port** — the line on the port OpsLog's CAT already holds. This is the
  one for a radio with a single USB port, like the IC-7300.
- **A COM port** — a port of its own: an interface's FSK output, or the
  radio's second USB port.
- **RTS or DTR** — the one the radio's menu keys FSK with: Icom *USB Keying
  (RTTY)*, Yaesu *RPTT / FSK* on the Enhanced or Standard port, Kenwood *COM
  FSK*.
- **Invert** — tick it if the other station copies garbage.

The PTT stays the one in **Settings → Digital modes → PTT**. It cannot be RTS
or DTR on the same COM port as the FSK line: key the PTT by CAT. Receiving does
not change — the decoder still reads the audio.

## QSO audio recording

Continuous rolling capture. On **Log QSO** the contact is saved to a per-QSO
WAV/MP3 (`CALL_YYYYMMDD_HHMMSS`), with pre-roll. With automatic recording off, a
**red dot** beside the callsign records the contact by hand.

A recording can be **replayed on the air** to the station being worked, like a
voice-keyer message — with its **own level**, separate from the voice keyer (a
receiver line-out needs far less gain than a microphone). The play button
becomes a **stop** button while it transmits. Hidden on CW.

## RX audio monitor

Settings → Audio → **Listen to radio** pipes the rig's received audio through
your speakers — the level applies live as you drag it. **Talk to radio** keys
PTT and pipes your mic to the rig's audio input.

Which device to name depends on how the radio is connected:

- **USB rig** — its "USB Audio CODEC" input and output.
- **Icom over Ethernet, or a SunSDR over TCI** — choose **Radio (network
  audio)**. There is no sound card in the path at all: the audio travels on the
  radio's own link, in both directions, and the same two buttons drive it. See
  [[Remote Icom over the Internet]] for the full setup, including what WSJT-X
  needs.

**Listen** and **Talk** are both about *this* PC: "From radio" → "Listening" so
you hear the rig through this computer, and your own microphone → "To radio".
Nothing is transmitted by the first, and neither one involves a remote link.
Talk is also the way to test the sound card on its own: if the rig shows ALC and
power while you talk, the codec and the rig's menus are fine.

With a **TCI** radio, listening here is not available: the TCI stream feeds the
QSO recorder, not the monitor. Listen on the radio itself.

On a **remote link** the same two device pairs mean different things at the two
ends — on the PC that holds the radio the link uses *From radio* / *To radio*,
the rig's own sound card; at the operating position, which has no radio, it uses
*Listening* and *Recording mic* like any other program there. See
[[Remote Station]].

## Digital modes when the radio has no sound card here

If the radio is reached over the network — an Icom over Ethernet, a SunSDR over
TCI, or a remote station — there is **no Windows sound device** for a digital
program to write to. WSJT-X and its relatives need one, so a **virtual audio
cable** goes in between:

1. Install a virtual audio cable.
2. Set **WSJT-X's output** to that cable.
3. In Settings → Audio, choose the **same cable's recording side** as the
   digital input. OpsLog streams it to the radio while WSJT-X holds PTT through
   the shared CAT link ([[CAT Control]]).
4. For receive, point **WSJT-X's input** at a *second* cable and set
   **Listening** to it.

## On Linux and macOS

Every keyer engine and every audio feature on this page works on all three
platforms — the WinKeyer, serial DTR/RTS keying, the rig keyers, the voice
keyer, the QSO recorder and the RX monitor. Two things read
differently:

- **The sound card** is WASAPI on Windows, **CoreAudio** on macOS and
  **PulseAudio / PipeWire** on Linux. The device list is the system's own, and
  the fixed 16 kHz mono format is the same everywhere. On Linux, without a sound
  server running, the three audio features say they cannot reach it and
  everything else works normally.
- **"COM port"** means `/dev/ttyUSB0` or `/dev/ttyACM0` on Linux and
  `/dev/cu.usbserial-…` on a Mac. On macOS, pick the **`cu.`** entry, never the
  `tty.` twin. On Linux, be in the `dialout` group or every port says
  *permission denied*.

The first time anything records on a **Mac**, macOS asks for the microphone;
answer yes, or find the switch later in System Settings → Privacy & Security →
Microphone. See [[Platforms]].

## Rotor presets and the compact widget

Not audio, but it lives beside the keyers on screen: the rotor widget's
**presets** are shown next to the dial. Their azimuths start out computed from
your own square, so they point at those regions **from here** — change either
field, or clear a name to drop the button.

**Compact** shows only the dial and the short/long-path azimuths; the quick-turn
buttons, the azimuth box and Stop are hidden, and you turn the antenna from the
bearing pill in the entry strip instead.

Two **independent rotors** of any type can be configured — an ARCO and a Rotator
Genius side by side, say. A Rotor 1/2 toggle on the compass picks which one
OpsLog turns and shows. Set each to *Motorized* only if it carries the
Ultrabeam/SteppIR, so the boom and pattern paths appear for that one alone.
See [[Maps and Antennas]].
