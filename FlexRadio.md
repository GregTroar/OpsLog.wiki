# FlexRadio

> 🇫🇷 Cette page en français : **[FlexRadio](FlexRadio-fr)**

When the CAT backend is a **FlexRadio (SmartSDR)**, OpsLog shows a full
SmartSDR-style control panel (as a Main-view pane or the FlexRadio tab). It talks
the radio's TCP API directly and streams live meters over UDP (VITA-49).

## Slices (multi-slice)

FlexRadios can run several receiver slices (A/B/C/D…). OpsLog shows **every
in-use slice** as a row of buttons under the header:

- Click a slice to make it the **active** slice — the main frequency, mode, DSP
  and spot-clicks all follow it.
- Click a slice's **TX** badge to move the transmitter onto it.
- **Split** is detected only when the TX slice and a same-band RX slice form a
  genuine split; independent slices on other bands are not shown as split.

Everything you do targets the **active** slice, so a second slice monitoring
another band never hijacks your main frequency.

**Cross-band (QO-100, satellites).** When the TX slice and a slice on another
band form a **satellite transponder pair** — the two frequencies are put to the
satellite plans — that slice is read as the **downlink**: the contact is logged
on the uplink and the slice you are listening to fills the RX frequency and RX
band. Any other pair of bands stays two independent receivers, so SO2R logs on
one band as before.

## Header

Model + RX/TX state, plus compact **PA voltage** and **PA temperature** readouts
(temperature turns amber/red as it climbs).

## Transmit

RF power, tune power, **TUNE**, **MOX**, **SPLIT**, speech processor (NOR / DX /
DX+), VOX (+ level + delay), monitor (+ level), mic gain, **TX filter** low/high
cut, and the **mic profile** selector. On CW the panel switches to keyer controls
(speed / pitch / break-in / sidetone / filter).

## Receive (active slice)

RX/TX antenna, AGC mode + threshold, audio level, and the noise/notch filters:
**NB**, **WNB** (wideband noise blanker), **NR**, **ANF**, and **APF** on CW —
each a toggle plus level. Filter-width presets per mode.

## Amplifier (PowerGenius XL)

If a PowerGenius XL is detected, its **OPERATE / STANDBY**, **fan mode** and
**fault** show in an Amplifier card, with the amp's FWD / ID / TEMP meters
inline. See [[Amplifiers and Switches]].

## Meters

Live UDP meters under the slices: **S-meter** (S-units, click → fill RST),
**forward power** (W), **SWR**, **mic** level (−40…+10 dB, red = overdrive) and
**compression**. PA voltage and temperature are in the header.

## Antennas and power, per band

Configure Flex **RX/TX antennas per band** (Settings → FlexRadio), and a power
level with them. OpsLog applies the **antennas when the band changes**, and the
**power when the band or the mode changes** — leave a power box empty and it
does not touch the power for that band.

## RIT and XIT

**RIT** shifts your **receive** frequency only; **XIT** shifts your **transmit**
frequency only. Mouse wheel, the plus/minus buttons or the arrow keys adjust
them, with Ctrl for 100 Hz steps, and the offset is remembered when you switch
one off.

## Chasing the pile-up from the panadapter

When the CW skimmer writes a report on the panadapter — `599`, `5NN`, whatever
your skimmer sends — that is where the DX was listening a second ago. **RST
chase** moves your **transmit** frequency there in one click. The receiver never
moves.

The marker text is configurable, and several can be given, comma-separated; add
the old-report marker to chase those too. Right-click the marker to change it.
It works on a FlexRadio and on a TCI radio.

**Without a skimmer:** the CW decoder's *Pile-up* mode decodes the pile-up from
the radio's IQ and feeds its reports to the same button — see
[[Audio and Keyers]] (*CW decoder*). The offset is typed beside the button and
confirmed with Enter.

## Reaching the radio from away: SmartLink

**Settings → CAT → FlexRadio → Reach the radio through SmartLink.** For a radio
that is not on this network: no VPN, no port forwarding, nothing to open on the
router. It is the same mechanism SmartSDR itself uses.

SmartLink **replaces the IP address** rather than adding to it. The service is
asked where the radio is and hands out a handle; everything after that — slices,
spots, CWX, meters — is the same code on the same protocol. Untick it to go back
to the local network.

Signing in, two ways:

- **E-mail and password** straight in the panel. The password goes to FlexRadio
  for a token and is then discarded — OpsLog keeps only the token.
- **Open the browser…** if FlexRadio refuses that. Sign in on their page, then
  copy the **whole address** your browser ended on and paste it back. Their
  sign-in can only answer to their own page, so the answer has to be carried
  across by hand, once.

Then pick your radio from the list — an account with three Flexes shows three.

The panel says how the radio was reached: **directly**, when its router
forwarded the ports, or **through FlexRadio's relay** when it forwarded nothing.
Both work; the relay adds a little latency.

> **The sign-in renews itself**, but only from a sign-in that asked for a
> renewable token. If OpsLog was signed in before 0.51.0, sign out and in again
> once — otherwise the session dies when the old token expires and the only way
> back is the browser. The panel also shows whether the service is reachable
> **at this instant**, which "signed in" never did.

## Through a tunnel: the network MTU

**Settings → CAT → FlexRadio → Network MTU.** Leave it **empty on a LAN**. Set
it only for a radio reached through a tunnel — Tailscale, WireGuard, a company
VPN.

The symptom is unmistakable once you know it: **the controls all work and the
meters never move.** A Flex sizes its VITA-49 meter and panadapter datagrams for
a local network, and those are too big for a tunnel, so they are dropped while
the control connection — small packets, TCP — carries on perfectly.

**1200** suits Tailscale. Empty means a LAN, and nothing is said to the radio.

The same setting from the other direction, with the figures for each kind of
tunnel, is in [[Remote Station]].

## An older radio: reduced traffic

**Settings → CAT → FlexRadio → Reduced traffic.** Off by default, and on most
stations it should stay off.

Nothing OpsLog sends a Flex is periodic — there is no polling loop at all. What
OpsLog costs the radio is almost entirely what it **subscribes** to, and only one
of those subscriptions is continuous: the meters. Every meter asked for rides the
same VITA-49 stream SmartSDR's audio uses, which is why subscribing to all of
them — a 6600 announces over a hundred — once made a 6300 crackle.

OpsLog already asks only for the meters a widget reads. Ticking this asks for
less again: the ones an operator actually watches.

| Kept | Given up |
|---|---|
| S-meter, per slice | mic level and peak |
| forward and reverse power | compression |
| SWR | PA temperature |
| every meter the amplifier reports | supply voltage |

The bars that are given up read **empty** — in the console's Transmit section and
in the header. That is the trade, not a fault.

The amplifier keeps all of its meters whatever the setting. A PA flown with no
forward power and no SWR is flown blind, and it is the one box here that damage
can actually reach; a few packets a second is not worth that.

The setting is read when the link is made, so saving it reconnects the radio.

### Measure before you change it

Which flux costs *your* station the most is not something a setting can know: a
full cluster feed and four slices is a different radio from a quiet one and a
single receiver. So OpsLog writes one line a minute to the log while a Flex is
connected:

    cat: Flex: last minute - 3 commands out, 412 status lines in, 2437 meter
    datagrams in; 7 meters subscribed, 183 spots on the panadapter (full set)

Read it before and after ticking the box. If the large number is the **spots**,
the relief is there and not in the meters.

### Spots: only the bands you are receiving on

The same tick does this, and on the stations that have reported a sluggish radio
it is the half that matters.

A cluster feed covers every band. A panadapter shows one. A spot carries a
thirty-minute lifetime. So the radio used to be asked to hold — and, since
OpsLog subscribes to its spot list, to echo back — thousands of markers it could
never draw, which is why switching the spots on was what made an older radio
sluggish.

With it on, a spot goes out only when the radio has a **receiver** on its band.
Every slice counts, so a second panadapter on another band keeps its spots. And
when you change band, the spots OpsLog has heard for the new one go up at once,
from a memory of the feed one spot-lifetime deep.

**What you land on is the same either way.** The radio holds one spot lifetime
of every band; the memory that refills it holds the same window, and each spot
goes back up with the life it has LEFT, so nothing lingers on screen longer than
it would have. What the option costs is that the refill arrives up to two seconds
after the band change and in one burst, and that on an RBN-sized feed the
memory's backstop can truncate what the radio would simply have kept. A 6600,
8400 or 8600 has no reason to take that for a problem it does not have.

Two levers are yours whether or not it is ticked, for the band you are *on*:
untick the statuses you do not need under *Spot colours*, and shorten how long a
spot is displayed.

## WSJT-X decodes on the panadapter

Two kinds of marker can be pushed to the radio (Settings → CAT → FlexRadio):

- **Cluster spots** from OpsLog's own DX cluster, which expire after 30 minutes.
- **WSJT-X decodes** — every FT8/FT4 station your decoder hears, from the UDP
  feed OpsLog is already reading, one marker per callsign, in their own colour
  and with a display time you set. The band in front of you then shows who is
  actually on it rather than who someone else spotted.
