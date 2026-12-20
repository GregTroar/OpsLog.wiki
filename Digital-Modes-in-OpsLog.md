# Digital Modes in OpsLog

> 🇫🇷 Cette page en français : **[Modes numériques dans OpsLog](Digital-Modes-in-OpsLog-fr)**

OpsLog has its own digital modes: **FT8 / FT4 / FT2**, **RTTY**, **PSK31 / 63 /
125** and **WSPR**, decoded and transmitted on the radio's audio with no other
program running. This page is about those built-in modes. To run WSJT-X, JTDX
or MSHV beside OpsLog instead, see [[Digital Modes and GridTracker]].

---

## The Digital tab

The **Digital** menu opens one tab, **Digital**, for every mode. It holds one
mode at a time, chosen from the mode list at the top left: **FT8, FT4, FT2,
WSPR, RTTY, PSK, SSTV**.

**Only the mode on screen runs.** They share the one sound card and the one
transmitter, so:

- choosing WSPR, RTTY or PSK **pauses the FT decoder** and halts its
  transmitter; coming back to FT8 starts it again, with an empty list;
- WSPR, RTTY and PSK listen only while their panel is on screen, and stop when
  the tab is closed.

Choosing a mode also moves the radio:

| Chosen | The radio goes to |
|---|---|
| FT8 / FT4 / FT2 | that mode's dial on the band you are on (FT8 on 80 m picked to FT4 goes to 3.575) |
| WSPR | the band's WSPR frequency, in the data mode |
| RTTY | the RTTY mode |
| PSK | the band's PSK31 frequency |

The menu also has the **FT decodes** list, the **FT Map** and **Grid squares**,
all fed by the same decodes.

### In the Main view

The Main view can hold the same tab as a pane: **Settings → General → Main
view**, pane **Digital**. It switches between the modes in place, like the
tab. There are also **RTTY** and **WSPR** panes, one mode each.

---

## Settings → Digital modes

One settings page for the four modes. The **Sound card** group applies to all
of them:

| Setting | What it does |
|---|---|
| **Audio input** | the receiver audio. Left empty, the *From radio* input of **Settings → Audio**. With a TCI radio or an Icom over the network, choose **Radio (network audio)** |
| **TX output** | where the transmit audio goes. *To radio (Audio settings)* uses the one in **Settings → Audio** |
| **TX channel** | Both, Left, Right or Mono, for an interface that takes only one side |
| **PTT** | Auto, CAT (data input), As the voice keyer, None (VOX). Which to choose: [Which PTT for the digital modes](Audio-and-Keyers#which-ptt-for-the-digital-modes) |
| **TX watchdog** | minutes without the QSO moving on before the transmitter stands down. 6 by default, as in WSJT-X |

RTTY, PSK and WSPR transmit through the same output and PTT: a station that
sends FT8 from OpsLog sends the others without setting anything again.

The other two groups, **FT8 / FT4 / FT2** and **Running CQ**, belong to the FT
decoder and are below.

---

## FT8, FT4 and FT2

OpsLog's own decoder and transmitter, called **FT8 OpsLog** on screen. It
arrived in 0.51.39 marked **experimental**. It receives, transmits and runs the
QSO sequence itself, like WSJT-X.

### Switching it on

1. **Settings → Digital modes → Decode with OpsLog**.
2. Set the audio input, the TX output and the PTT (above).
3. Open the **Digital** tab on FT8. The **FT8 OpsLog** strip appears at the top
   of the FT decodes list, and its decodes appear in the list under the program
   name **OpsLog**.

The strip is not there while the decoder is off. Click its title to fold it to
the control row.

No slot is decoded while the radio is in **CW, LSB or AM**, or sitting on a WSPR
frequency. USB is decoded: plenty of stations run FT8 in plain USB.

### The FT8 OpsLog strip

**The control row:**

- **Mode** — FT8, FT4, FT2 (and WSPR, RTTY, PSK, which switch the tab).
- **Frequency picker** — every band with its main dial (green dot) and its
  alternates, for the bands in **Settings → Lists → Bands**. A click tunes the
  radio and sets the mode.
- **Enable TX** — lit red while the transmitter may send.
- **CQ** — calls CQ. The list beside it adds a modifier: **CQ DX, NA, SA, EU,
  AS, AF, OC, JA, POTA, SOTA, WWFF, TEST**.
- **Hound** — WSJT-X's Hound mode, below.
- **Waiting list** — callers queue while you run CQ, below.
- **Tune** — a 10 s carrier at the TX frequency and level, to set up the
  amplifier and the tuner. Press again, or **Halt**, to stop it.
- **TX level per band** — automatic: each band remembers the last level you set
  on it, and gets it back when you return. A band never set keeps the slider as
  it is. Settings → Digital modes lists the levels learnt, to edit or remove.
- **Clear DX** — empties the DX box and puts the sequence back on the CQ.
- **Even/1st / Odd/2nd** — which period you transmit in.
- **TX = RX** — the TX audio frequency follows the RX one. The same setting as
  *TX frequency follows RX* in Settings, kept here because it is switched on
  and off all evening.

**The levels row:**

- **Start** and **BW** — the audio band shown and decoded, up to 5000 Hz
  (MSHV's Start and BW).
- **TX power** — in dB, 0 down to -40, by 0.1 dB with the mouse wheel. It can be
  moved during an over.
- **RX level** and **RX gain** — the meter, and a gain from ×0.1 to ×10.
  **Auto** nudges the gain to hold the level near 59 dB; off by default.
- **Clock** — how far the PC clock is from the stations heard (see
  [The clock](#the-clock)).

**The waterfall**, with the spectrum under it: the green bar is where you
receive, the red one where you transmit. **Left click** moves RX, **right
click** moves TX, **Ctrl+click** moves both. Drag the handle under it to resize;
double-click the handle resets the height.

**The QSO**: the DX call, his locator, the report you send (and the one
received), then the six messages **TX1 to TX6** with the one going out next
ticked. Each message can be edited; emptied, it is generated again.

### Answering and calling CQ

**Double-click a decode** in the list to answer it. The answer goes out in the
other period, and the sequence runs by itself to the RR73 or 73. The finished
QSO is logged the way a WSJT-X contact is (see [[Logging Basics]]).

**Tick TX2 before the double-click** to answer with the report straight away,
skipping TX1: the DX already has your call, and TX1 would lengthen the QSO by a
period.

Stopping:

- **Halt** in the decodes panel cuts the transmission now.
- The **TX watchdog** stands the transmitter down after its minutes without
  progress.
- **Give up a silent station after N sends** (Running CQ): applies only while
  you run CQ. A station *you* call is not dropped by it — an expedition answers
  on its own schedule.

Because the decodes arrive as the program **OpsLog**, everything that works on
WSJT-X decodes works on them too: the colours, the "to you" badge, the
panadapter spots and **auto-call** (see [Auto-call](Digital-Modes-and-GridTracker#auto-call)).

### Split, Hound and the waiting list

**Split operation** (Settings → Digital modes), as in WSJT-X:

| Choice | What moves |
|---|---|
| **None** | nothing: the tone goes out where you put it |
| **Rig** | the transmit VFO takes the shift, with split set on the radio. If the radio refuses, Fake It is used instead |
| **Fake It** | the dial moves by 500 Hz steps for the over so the tone stays between 1500 and 2000 Hz, then comes back. This keeps full power for a TX bar at 200 or 2800 Hz, on the skirt of the transmit filter |

**Hound** is for a Fox/Hound DXpedition: the Fox is called above 1000 Hz, your
R+report goes where the Fox called you, and its RR73 ends the QSO. Hound
switches itself off once the Fox QSO is logged — the next station is most likely
an ordinary one.

**Waiting list**, while running CQ: every station calling during a QSO is kept
and worked in its turn, first come first served, then by the **Caller order**
of Settings among those who called in the same slot. The list is shown under the
control row, in the order it will be worked.

### Decoder settings

**Settings → Digital modes**, group **FT8 / FT4 / FT2**:

| Setting | Default | |
|---|---|---|
| **Decode with OpsLog** | off | switches the decoder and its transmitter on |
| **Decode depth** | Deep | Fast, Normal or Deep (MSHV's depth) |
| **AP decoding (my call, the DX's)** | off | the decoder is told your call and the DX's. Decodes it was helped to are tagged **a1** to **a6**, as in WSJT-X |
| **Mode follows the band plan** | on | on a QSY into a segment that names FT8, FT4 or FT2, the decoder follows: 14.074 is FT8, 14.080 FT4 |
| **TX frequency follows RX** | off | the same as the strip's TX = RX |
| **Split operation** | None | above |

Group **Running CQ**:

| Setting | |
|---|---|
| **Caller order** | which caller is taken first: Off (as decoded), Best S/N (default), Farthest |
| **Special message: the RR73 also gives the next caller his report** | the DXpedition line, as MSHV sends it |
| **Give up a silent station after N sends** | 0 = never |
| **Only reply to whom we call** | CQ NA, SA, EU, AS, AF, OC, AN: only that continent is answered. CQ JA: only Japan |
| **TX on the free slot PSK Reporter finds at the DX** | when calling a DX, TX1 goes out where his passband is clear. Needs the PSK Reporter analysis on (**Settings → DXHunter**) |
| **Also running CQ, for the station that answers** | the same for a station answering your CQ. Needs PSK Reporter on the whole band |
| **Send my decodes to PSK Reporter** | the stations OpsLog's decoder hears, every 5 minutes. WSJT-X and MSHV send their own |

The bottom of the page shows the last slot: *Last slot 143015: 23 decodes (850
ms)*.

### ALL.TXT

Every decode and every over sent is written to `data/ft/ALL_YYYY_MM.TXT`, in
WSJT-X's ALL.TXT format line for line — so JTAlert, GridTracker or your own
scripts can read it. One file a month, so it never grows into the
multi-gigabyte file WSJT-X's becomes. Where `data/` is: [[Settings and Data]].

### GridTracker with the built-in decoder

GridTracker can watch the built-in decoder as it watches WSJT-X. In
**Settings → Connections**, add an outbound **Relay the WSJT-X stream** row
pointing at GridTracker's port: OpsLog's decodes go out on it as WSJT-X
packets, the whole band.

GridTracker's **click-to-call** and **Halt Tx** then drive the built-in
decoder. GridTracker answers at the address the packets came from, and OpsLog
keeps that socket open and reads it.

A QSO the built-in decoder completes goes out on the same row, as WSJT-X
sends its own (QSO Logged and Logged ADIF), so GridTracker marks the station
worked.

### The clock

FT8 needs the PC clock within about a second of everybody else. OpsLog measures
the offset from the decodes (the DT of the stations heard), corrects it, and
keys the transmitter on the corrected time. **Clock** in the strip shows the
correction. Over 1 s, set the PC's time.

### When a decode is missing: `data/ftlive-dump`

A diagnostic, not a setting. **Create** a folder named `ftlive-dump` in the
`data/` folder and OpsLog writes each slot's audio there as a WAV, as the
decoder received it (`yymmdd_hhmmss_FT8.wav`, WSJT-X's naming). The last 40
are kept. Set them beside WSJT-X's own saves of the same slots to compare.
Delete the folder to stop.

---

## RTTY

**Digital tab → RTTY.** A waterfall to tune on, the decoded text, and a
transmitter with macros. Choosing RTTY puts the radio in its RTTY mode.

### Two decoders

| Decoder | Reads |
|---|---|
| **OpsLog's own decoder** | every speed and shift: 45.45, 50, 75, 100 Bd; 170, 200, 425, 850 Hz |
| **DeepRTTY** neural decoder | **45.45 Bd / 170 Hz only** |

At 45.45 Bd / 170 Hz both run, and the two buttons choose which one fills the
copy. At any other speed or shift DeepRTTY is greyed and OpsLog's decoder is
used. DeepRTTY (MIT licence, github.com/e04) is downloaded once, on first use,
into the data folder.

**Speed** and **shift** are set in the panel and apply to sending as well.

Callsigns in the copy are **clickable**: one click fills the entry.

### Tuning: mark, Rev and AFC

The pill beside the controls reads *rig mode · mark tone · mark high / low*.
The default pair is **2125 / 2295 Hz**.

**The CAT mode decides which tone is mark.** A rig's RTTY mode is LSB
underneath (mark low); its "-R" twin and any USB data mode put mark high.
OpsLog reads the mode, so **Rev** (swap mark and space) is only for a rig that
does it the other way round, or for a station sending reversed.

- **Click or drag** on the scale or the waterfall: the mark/space cursor moves
  and the decoder listens there; the radio stays put.
- **Double-click** the scale: back to 2125 / 2295.
- **Shift+click** a signal: the **radio** is tuned onto it, so the signal lands
  on the rig's own RTTY pair and inside its filter. This needs CAT and a mode
  that tells which way to go; otherwise the cursor moves instead.
- **AFC**: once a second the cursor follows the signal's two tones, within
  100 Hz. Only on a signal well clear of the noise, never while transmitting or
  while you drag.
- The **span** button switches the view between a zoom on the pair and the
  whole 0–3 kHz.

### Transmitting

- **AFSK / FSK** — OpsLog plays the tones, or the radio in RTTY mode makes them
  from a keyed line. FSK is described in
  [RTTY: AFSK or FSK](Audio-and-Keyers#rtty-afsk-or-fsk).
- **TX audio level** — for AFSK, in dB below full scale (-10 dB by default).
- The text field: **Enter** sends, **Esc** stops.
- **Macros F1 to F12**, edited with **Edit macros**. They take the CW macros'
  variables (`<MY_CALL>`, `<CALL>`, `<NAME>`, `<STX>`…, listed under the
  editor), plus `<CR>` for a new line, `<CLEAR>` to empty the receive screen,
  and `<LOGQSO>` to log the contact.

**ESC** and the **F-keys** work from anywhere in the window while the panel is
on screen, not only in its text field.

---

## PSK31, PSK63, PSK125

**Digital tab → PSK.** Choosing PSK moves the radio to the band's PSK31
frequency.

- **The waterfall** covers 200–3000 Hz. **Every signal in it is decoded at
  once**, one line each, in the **Signals** list beside the copy: frequency,
  signal quality (**Q**), callsign, last text.
- **Click a signal** — in the waterfall or the list — to read it and to answer
  it: PSK is sent where it is received, so the signal's frequency is your
  transmit frequency.
- **Speed**: PSK31, PSK63 or PSK125. It is also the mode the QSO is logged in.
- **Frequency picker**: each band's PSK31 spot; PSK63 and PSK125 sit beside it.
- **TX audio level**, the text field (Enter sends, Esc stops) and **macros F1
  to F12**, as in RTTY. In the macros, `<CR>` is a new line and `<LOG>` logs the
  QSO; `*` is your call and `!` his.
- **Send on type** (the box above the text field): each key goes on the air as
  you type, and the carrier stays up between keys, in idle reversals, so the
  other station keeps its lock. **Enter** sends a new line, **Send** ends the
  over once the text is out, **Esc** cuts it at once. A macro joins the over
  and ends it, unless it holds `<HOLD>`. Backspace erases at the far end too.

---

## SSTV (receive)

**SSTV**, in the Digital menu or the mode list, receives slow-scan television pictures. Choosing it puts the radio on the band's SSTV calling frequency, in its sideband (LSB on 80/40 m, USB above, 145.800 FM for the ISS); the frequency button in the panel lists them all. The audio comes from the same card as the other modes.

- **Modes:** Martin M1/M2, Scottie S1/S2/DX, Robot 36/72, PD50/90/120/160/180/240/290, Wraase SC2-180.
- **Auto (VIS):** the header sent before each picture names the mode and starts the reception. Unticked, a VIS still starts it but in the mode chosen in the list.
- **Force:** for a picture whose header was missed. In Auto, the mode is recognised from the spacing of the sync pulses and the picture is read from its first line still in memory (about a minute); otherwise the chosen mode is used.
- In Auto, a picture whose header was lost in QRM also starts on its own once a dozen regular sync pulses have been heard.
- **Auto slant:** straightens a picture that leans because the sender's (or your) sound card clock is slightly off. The panel shows the correction in ppm.
- **Noise reduction:** smooths each line a little; useful on weak pictures.
- **Frequency correction:** reads the picture relative to the measured sync tone, so a signal a few dozen Hz off tune keeps its colours.
- The waterfall marks 1200 Hz (sync), 1500 Hz (black), 1900 Hz and 2300 Hz (white): a well-tuned signal sits between the marks.

Every picture received is saved as a PNG in `data/sstv`, with a journal (date, mode, frequency).

## SSTV (transmit) — highly experimental

The **Transmit** section of the SSTV panel composes the picture and sends it. The preview is drawn at the chosen mode's exact size: what you see is what goes out.

- **Templates:** as many as you like (two to start with, *CQ* and *Reply*), chosen in the list, renamed in the box beside it, duplicated or deleted with the buttons.
- **Background:** a picture from disk, the last picture received, or a plain colour.
- **Texts:** *Text* adds one; click it to edit it (size, colour, outline, bold) and drag it into place. The outline keeps a text readable over a photo once it has crossed the band.
- **Variables:** the macro ones of the entry form — `<CALL>`, `<MY_CALL>`, `<STX>` (report sent), `<NAME>`, `<GRID>` — plus `<DATE>`, `<UTC>` and `<MODE>`. They are filled at the moment of sending, from the contact being worked.
- **Their picture:** ticked, the last picture received is set into yours as an inset, the classic reply. Drag it into place; the slider sets its size.
- **Mode:** the six common modes first (Martin M1, Scottie S1, Scottie DX, Robot 36, PD90, PD120), every other one under *Other modes*.
- **Level** sets the audio sent to the radio. **ID** (None by default) sends your callsign after the picture: **CW** in Morse at the speed set beside it (20 WPM to start with), which any ear or CW decoder reads; **FSK**, which MMSSTV and QSSTV print under the picture.
- **Send** keys the radio the way the other digital modes do (same output, same PTT), with a progress bar; **Stop** cuts it.

## WSPR

**Digital tab → WSPR.** A receiver, a beacon transmitter and the stations
heard. Choosing WSPR, or a band in the panel's frequency picker, puts the radio
on the band's WSPR frequency (WSJT-X's defaults) in its data mode.

The receiver runs only while the panel is on screen. The waterfall holds three
minutes, a whole two-minute slot and more.

### The beacon

| Control | |
|---|---|
| **Enable TX** | the beacon transmits on a share of the slots |
| **TX next** | the next slot is a transmission (turns Enable TX on) |
| **Tune** | a carrier at the TX frequency for up to 30 s; again to stop |
| **Halt** | ends a transmission now |
| **TX %** | the share of slots transmitted, 20 % by default. Never two in a row unless above 50 % |
| **Power** | the power the message announces, in dBm (37 dBm by default), with its value in watts |
| **TX Hz** | the audio centre of the transmission, 1410 to 1590 Hz |
| **Level** | the TX audio level, dB below full scale |
| **6-char locator (2 messages)** | by default the 4-character locator is sent in one message; this adds a second one carrying the 6-character locator |
| **Amplifier to Operate** | lets the beacon bring the amplifier out of standby. Off by default: a beacon runs barefoot, and an amplifier in standby stays there |

A transmission starts one second into its slot. When the panel opens in the
middle of a slot, that slot is listened to.

### Band hopping

Tick **Band hopping**, then **Schedule**: ranges **From (UTC)** → **To (UTC)**
with a **Band** each (**Add range**). An end before the start runs through
midnight. At each slot the radio moves to the band the schedule names. The
plan goes by UTC time ranges, not WSJT-X's grayline periods.

### Upload, Heard and Heard me

**Upload spots to wsprnet** sends each slot's decodes to wsprnet.org. A slot
with nothing heard sends a status instead, so the map still shows you
listening.

Two lists, every column sorting on a click of its heading:

- **Heard** — the stations you decode: frequency, drift, call, country, grid,
  dBm.
- **Heard me** — the stations that decoded **your** beacon in the last six
  hours (from wspr.live, refreshed at most every 90 s): reporter, country,
  grid, distance, dBm, with your best DX.

---

## Related

- [[Digital Modes and GridTracker]] — WSJT-X, JTDX, MSHV and GridTracker beside
  OpsLog, auto-call, the FT decodes table
- [[Audio and Keyers]] — the PTT for digital modes, RTTY in FSK, radios with no
  sound card here
- [[Connections]] — the relay row for GridTracker
- [[Logging Basics]] — how a decoded QSO is logged
