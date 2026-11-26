# Connections

> 🇫🇷 Cette page en français : **[Connexions](Connections-fr)**

Settings → **Connections** is where OpsLog talks to other programs and to
hardware over the network: what it **listens** to, what it **sends**, and
messages you write yourself.

It was called *UDP* until it grew a second transport — a row can now send an
**HTTP GET** instead of a datagram, which is what most home-made antenna
switches understand.

Each row has a name, a direction, a service type, a port, and an on/off switch.
**Everything sent and received is written to the application log**, so a row
that does not work can be diagnosed rather than guessed at — see
[[Troubleshooting]] for where the log lives.

---

## Inbound — what OpsLog listens to

| Service | Sends it | Use |
|---|---|---|
| **WSJT-X / JTDX / MSHV** | those programs, port 2237 | Log their QSOs automatically, follow the DX call being worked, and show their decodes. Multicast is normal here. |
| **WSJT-X protocol over TCP** (own section, *Inbound TCP*) | YONIQ (SSTV), port 52001 | The same WSJT-X messages, over a TCP connection; the logged QSOs are recorded like WSJT-X ones. |
| **ADIF over UDP** | JTAlert, GridTracker, FLDIGI | A text ADIF record per logged QSO. |
| **N1MM Logger+** | N1MM | Its XML contact record. |
| **Remote callsign** | DXHunter and similar | A callsign — and optionally a frequency and mode — to load into the entry form and tune to. |

### What arrives, on the wire

Real datagrams, so a program on the other side can be checked against something
rather than guessed at. Every one of them is written to the application log as
it arrives.

**ADIF over UDP** — one record, the tags in any order, `<EOR>` at the end. The
number after the colon is the length of the value, in characters:

```
<CALL:4>VP5G <QSO_DATE:8>20261026 <TIME_ON:6>142315 <BAND:3>30m <MODE:3>FT8
<FREQ:9>10.136000 <RST_SENT:3>-14 <RST_RCVD:3>-12 <GRIDSQUARE:4>FL31
<STATION_CALLSIGN:5>F4BPO <EOR>
```

(broken over three lines to fit this page — on the wire it is one.)

**N1MM Logger+** — `<contactinfo>` for a new contact, `<contactreplace>` for an
edit and `<contactdelete>` for a removal, all carrying the same fields. `band`
is the band edge in MHz, the frequencies are in **tens of Hz**, and the
timestamp is UTC:

```xml
<?xml version="1.0" encoding="utf-8"?>
<contactinfo>
  <app>N1MMLogger+</app>
  <ID>a1b2c3d4e5f60718293a4b5c6d7e8f90</ID>
  <contestname>CQ-WW-CW</contestname>
  <timestamp>2026-10-26 14:23:15</timestamp>
  <mycall>F4BPO</mycall>
  <band>14</band>
  <rxfreq>1402550</rxfreq>
  <txfreq>1402550</txfreq>
  <mode>CW</mode>
  <call>VP5G</call>
  <snt>599</snt><sntnr>14</sntnr>
  <rcv>599</rcv><rcvnr>08</rcvnr>
  <gridsquare>FL31</gridsquare>
  <IsOriginal>True</IsOriginal>
</contactinfo>
```

`<ID>` is the one field that matters for an edit: the callsign and the time
both change under one, which is exactly when the contact has to be found again.
`IsOriginal=False` marks a contact logged by another station on the network.

**Remote callsign** — plain text, tags run together, no spaces. The callsign
alone fills the entry field; the two optional tags also tune the radio:

```
<CALLSIGN>VP5G
<CALLSIGN>VP5G<FREQ>10.136<MODE>FT8
```

The frequency is accepted in MHz, kHz or Hz — whichever of the three lands in
an amateur band is the one that was meant, and a value that lands in none is
refused rather than guessed at.

**WSJT-X / JTDX / MSHV** is a binary protocol, not text — its frame is in the
outbound section below.

### Multicast or unicast?

WSJT-X and MSHV normally broadcast to a **multicast group** (usually
`239.255.0.1`) so several programs can hear them at once. Tick *Multicast* and
give the group. A program sending to one address only needs unicast — leave it
unticked.

#### The two sides, filled in

Multicast, which is the one to prefer — every program that listens gets its own
copy, so OpsLog, JTAlert and GridTracker can all run at once:

| WSJT-X — *File → Settings → Reporting* | |
|---|---|
| UDP Server | `239.255.0.1` |
| UDP Server port number | `2237` |
| Accept UDP requests | ticked |

| OpsLog — *Settings → Connections → inbound* | |
|---|---|
| Service type | WSJT-X / JTDX / MSHV |
| Port | `2237` |
| Multicast | ticked |
| Multicast group | `239.255.0.1` |

Unicast, when the decoder sends to one address only — then one program gets
everything and the others get nothing:

| WSJT-X | |
|---|---|
| UDP Server | `127.0.0.1` (the decoder's own PC) or the IP of the PC running OpsLog |
| UDP Server port number | `2237` |

| OpsLog | |
|---|---|
| Service type | WSJT-X / JTDX / MSHV |
| Port | `2237` |
| Multicast | unticked |

JTDX keeps WSJT-X's Reporting tab, and MSHV has the same two boxes under
*Options → Settings → Reporting*. **Accept UDP requests** is the one that is
easy to miss: without it the decoder reads nothing OpsLog sends, so the
colours in its Band Activity window and the mode switch from a spot do nothing.

The startup log says which of the two actually happened:

```
udp: [WSJT-X] listening on multicast 239.255.0.1:2237 on 2 interface(s)
udp: [WSJT-X] listening on unicast :2237
```

If you also run **GridTracker**, or anything else that listens to your decoder,
read [[Digital Modes and GridTracker]] first: two programs on one unicast port
work or not depending on which started first, which is the usual cause of
"the decodes arrived yesterday and not today".

A multicast group is an address between `224.0.0.0` and `239.255.255.255`.
`127.0.0.1` is not one — a row ticked *Multicast* with a loopback or LAN
address in the group box listens on unicast instead, and says so in the log.

> **Do not put an inbound row and an outbound row on the same port.** OpsLog
> then receives its own messages, and something it publishes can come back as a
> command. It says so in the log when it spots the arrangement:
> *"X sends on port 2241 and Y listens on it — OpsLog will receive its own
> messages there; give one of the two another port."*

---

## Outbound — what OpsLog sends

| Service | Format | Fires on |
|---|---|---|
| **ADIF message** | a plain ADIF record | each QSO logged |
| **WSJT-X logged QSO** | the same ADIF wrapped in a WSJT-X datagram | each QSO logged |
| **Relay the WSJT-X stream** | every datagram received, byte for byte | as it arrives |
| **PstRotator frequency** | `<PST><FREQUENCY>` | frequency change |
| **N1MM RadioInfo** | N1MM's RadioInfo XML | frequency or mode change |
| **RF2K-S amplifier** | the same RadioInfo XML, sent to the broadcast address | frequency or mode change |
| **Custom message** | whatever you write | a trigger you pick |

### What goes on the wire

**ADIF message** — the contact as a single ADIF record, the same shape the
inbound reader above accepts. One datagram per QSO logged.

**WSJT-X logged QSO** — two binary datagrams per contact, *QSO Logged* (type 5)
then *Logged ADIF* (type 12), which is exactly what WSJT-X itself sends. Every
frame starts with the same twelve bytes, and each string is a 4-byte big-endian
length followed by its bytes:

```
ad bc cb da                  magic
00 00 00 02                  schema 2 (what WSJT-X 2.x speaks)
00 00 00 0c                  message type — 12, Logged ADIF (05 for QSO Logged)
00 00 00 06                  string length
4f 70 73 4c 6f 67            "OpsLog" — the sending program
00 00 00 6d                  string length
3c 43 41 4c 4c 3a 34 3e …    "<CALL:4>VP5G …" — the ADIF record
```

Which of the two a receiver takes is its own business: some read the structured
message, others the ADIF.

**PstRotator frequency** — one tag, the frequency in **tens of Hz**
(14 025 500 Hz → 1 402 550):

```
<PST><FREQUENCY>1402550</FREQUENCY></PST>
```

**N1MM RadioInfo** — and the **RF2K-S** row sends the same thing to the
broadcast address. `<Freq>` and `<TXFreq>` are in tens of Hz:

```xml
<?xml version="1.0" encoding="utf-8"?>
<RadioInfo>
  <StationName>F4BPO</StationName>
  <RadioNr>1</RadioNr>
  <Freq>1402550</Freq>
  <TXFreq>1402550</TXFreq>
  <Mode>CW</Mode>
  <OpCall>F4BPO</OpCall>
  <IsRunning>True</IsRunning>
  <FocusEntry>0</FocusEntry>
  <Antenna>0</Antenna>
  <Rotors></Rotors>
  <FocusRadioNr>1</FocusRadioNr>
  <IsStereo>False</IsStereo>
  <ActiveRadioNr>1</ActiveRadioNr>
</RadioInfo>
```

It goes out on one line, without the indentation shown here. A receiver that
only wants the frequency can ignore the rest — those fields are there because
N1MM sends them, not because OpsLog has something to say with each.

### Relay the WSJT-X stream

WSJT-X, JTDX and MSHV each send to **one address**. Without a relay the choice
is between OpsLog and JTAlert / GridTracker, not both.

This row re-sends every datagram an inbound WSJT-X row receives, **byte for
byte**, to another program — so OpsLog stops being the reason you cannot run the
two together:

```
WSJT-X ──▶ OpsLog (inbound, 2237) ──relay──▶ GridTracker (2238)
```

Point it at the **other** program's port. Pointing it at one of OpsLog's own
listening ports would feed the stream back into itself for ever; the relay
refuses and says so in the log rather than flooding the network.

Nothing is added to the datagrams — no origin header. Some relays in the field
prepend one (`127.0.0.1:2237|`), which is exactly the kind of thing OpsLog has
had to write code to survive on the receiving side; passing it on downstream
would be repeating that mistake.

> If every program involved can do **multicast**, prefer that: each one gets its
> own copy and no relay is needed. See [[Digital Modes and GridTracker]].

### RF2K-S: the address is the whole configuration

The RF-POWER **RF2K-S** follows the band by reading N1MM's RadioInfo datagram,
so the format is the row above it. What differs is where it goes: the amplifier
**listens on its subnet's broadcast address**, not on its own IP — `192.168.1.255`
on a 192.168.1.x network, port **12060**.

That is why it has a row of its own. An operator copying the N1MM row and
typing the amplifier's address gets silence, with nothing to see at either end.

This row only makes the band follow. Since firmware 2.x the amplifier also
runs a REST API (port 8080), and OpsLog uses it for the status card and the
OPERATE / STANDBY button: add the amplifier under **Settings → Amplifier**,
brand **RF-KIT**, with its own IP address. The two are independent — keep this
row for band-following.

### N1MM Logger+: edits and deletes, not just new contacts

The **N1MM Logger+ (contest XML)** inbound row reads three of its datagrams:

| N1MM sends | when | OpsLog |
|---|---|---|
| `contactinfo` | a contact is logged | inserts it |
| `contactreplace` | a contact is edited | replaces the row it already has |
| `contactdelete` | a contact is deleted — **and just before every edit** | removes the row |

The row is found by N1MM's own 32-character id, which is the only thing that
survives an edit: the callsign and the time are exactly what an edit changes.
It is stored on the QSO (`APP_N1MM_ID`), so it still works after a restart; if
the id is missing the old callsign and timestamp in the packet are used, within
the same ±2 minutes the duplicate check allows.

**Port 12060 can be shared.** The socket is opened with SO_REUSEADDR (and
SO_REUSEPORT where the system has it), so another program already listening on
12060 keeps working — which is how N1MM expects it to be done. The port is
yours to set anyway.

**The exchange is mapped, and kept raw.** `section` and `zone` mean whatever the
contest's rules say: a section, a county, an oblast; CQ zone, sometimes ITU. The
common reading is written to ARRL_SECT and CQZ, and what was actually sent is
kept beside it in `APP_N1MM_SECTION`, `APP_N1MM_ZONE`, `APP_N1MM_PREC`,
`APP_N1MM_CK` and `APP_N1MM_EXCH1` — so nothing is lost to a guess.

`contestname`, `sntnr` / `rcvnr` and `snt` / `rcv` go to CONTEST_ID, STX / SRX
and RST_SENT / RST_RCVD. The frequency arrives in tens of Hz and the band is
derived from it; the `band` tag is only a fallback, and it is read with either
decimal separator (`3.5` or `3,5` — N1MM writes the one Windows is set to).

Every packet is named in the log (`n1mm: logged …`, `n1mm: deleted QSO …`,
`n1mm: delete … matched no QSO`), which is where to look when a contact did not
arrive. `IsOriginal=False` — a contact another station on the network logged and
forwarded — is noted there too.

### PstRotator: which tracker to select

For the **PstRotator frequency** row, set PstRotatorAz's tracker to
**DXLog.net** — that is the format OpsLog sends, and its default port is
**12040**. The **N1MM RadioInfo** row is read by PstRotator's *N1MM* tracker
instead, and by a good many other tools. Either works; pick one and set the
matching tracker.

### Colouring the decoder's own window

OpsLog can colour callsigns **inside WSJT-X's / JTDX's own Band Activity
window**, from your log: a watch-list member, a new DXCC, a new band for its
entity, a new US state. It is applied live as the decodes arrive, and the
colours are yours to choose (Connections → highlighting).

### Which one for another logger?

If a logger says it accepts "WSJT-X UDP", it wants the **WSJT-X logged QSO**
row — it listens on the WSJT-X interface and silently discards a bare ADIF
record. Logger32 is the usual case. A logger that documents a plain ADIF
listener wants the **ADIF message** row instead. They are two rows because they
are two different things on the wire; enable the one your logger asks for, not
both, or the QSO arrives twice.

---

## Custom messages

The general case: **you choose when it fires, what it says, and how it leaves.**
This is how a home-made antenna switch, a relay box or a home-automation server
gets told what the station is doing.

### 1. Pick the trigger

| Trigger | Fires when |
|---|---|
| **QSO logged** | a contact is saved |
| **Band change** | the radio changes band — or, on a station with no CAT, the Band selector in the entry strip |
| **Rotator command** | the antenna is told to turn (compass, SP/LP buttons, a spot click) |
| **Lookup done** | a callbook lookup returns |

### 2. Write the message

Anything in `{braces}` is replaced. What is available depends on the trigger:

| Trigger | Placeholders |
|---|---|
| QSO logged | `{call}` `{band}` `{band_m}` `{mode}` `{grid}` `{name}` `{country}` `{rst_s}` `{rst_r}` `{comment}` `{date}` `{time}` `{freq_hz}` `{freq_mhz}` `{dxcc}` |
| Band change | `{band}` `{band_m}` `{mode}` `{freq_hz}` `{freq_mhz}` |
| Rotator command | `{az}` `{el}` `{path}` (`SP`, `LP` or empty) |
| Lookup done | `{call}` `{name}` `{grid}` `{country}` `{qth}` `{state}` `{dxcc}` |

`{band}` is `20m`; `{band_m}` is just `20`, because an antenna switch usually
wants the number and nothing else.

### 3. Choose the transport

- **UDP** — a datagram to an address and port. You choose the line ending.
- **URL** — an HTTP GET. Values are URL-encoded automatically. Credentials may
  be written in as `http://user:pass@host/…`; they are stored exactly as typed,
  so keep that to your own network.

> For an antenna switch or a relay board, **Station Control → relays** is the
> better tool: it holds the state, reads the boards back at startup, and does not
> re-switch every time you tune inside a band. A home-made switch is the
> *HTTP relay* type there — see [[Amplifiers and Switches]]. Custom messages are
> for everything that is not a relay.

### Examples

**Turn an antenna switch on every band change, over HTTP:**

```
Trigger:    Band change
Transport:  URL
URL:        http://192.168.1.50/set?band={band_m}
```
20 m → `http://192.168.1.50/set?band=20`

**Tell a rotator display where the antenna is going:**

```
Trigger:    Rotator command
Transport:  UDP  →  192.168.1.77:8100
Message:    <AZIMUT>{az}</AZIMUT><PATH>{path}</PATH>
```

**Announce each QSO to a shack dashboard:**

```
Trigger:    QSO logged
Transport:  URL
URL:        http://homeassistant.local:8123/api/webhook/qso?call={call}&band={band}&mode={mode}
```

> Credentials in a URL are sent as typed — this is meant for a LAN. Passwords
> are **redacted in the log** so a log file can be shared safely.

### When a band change is a band change

The Band-change trigger follows **the radio**, because an antenna switch should
follow the radio and not what is being typed. Changing band in the entry strip
drives the rig, the rig reports the new band, and the trigger fires from that.

On a station whose rig OpsLog does not control there is nothing to report back,
so the **Band selector itself** counts as the band change. The 🔒 lock on Band
or Frequency suppresses it: a lock means the entry is deliberately decoupled
from the rig, and nothing should move for a contact logged from last year.

---

## Diagnosing a row that does nothing

The log names every message. In order, check:

1. **Is the row enabled?** The list shows it.
2. **`udp: Reload done — N server(s) running`** at startup, and one
   `cfg id=… name=… dir=… service=… port=…` line per row. A row that failed to
   start is listed with its error.
3. **Outbound:** `udp: [NAME] sent N bytes to ADDRESS (service)` for a datagram,
   or the URL for an HTTP row.
4. **A message that renders empty is skipped** and the log says so — usually a
   placeholder that the trigger does not provide.
5. **`a QSO was logged but no outbound "ADIF message" row is enabled`** — the
   answer to "why does my other logger get nothing".

See also: [[Amplifiers and Switches]] for relay boards and their own automatic
control, and [[DX Cluster and Spots]] for spot sources.
