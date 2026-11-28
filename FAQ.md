# FAQ

> 🇫🇷 Cette page en français : **[FAQ](FAQ-fr)**

## My QSOs are not sent to QRZ.com, Club Log, LoTW… (external services)

Three causes, in the order to check them:

1. **Automatic upload is not ticked for that service.**
   **Settings → External services →** the service's tab **→ Automatic upload
   on new QSO.** Each service has its own box: ticking it on QRZ.com does
   nothing for Club Log.

2. **Contest mode is on.**
   Nothing leaves the station during a contest: a contest log is sent as a
   log, once checked and corrected, not contact by contact. Contacts logged in
   contest mode carry a `CONTEST_ID` and are not uploaded as they are made.
   Turn contest mode off for normal operating; to send a contest afterwards,
   select its QSOs in the QSO list → right-click → **Send to external services**.

3. **Confirmations sets the "sent" status of new QSOs to Y or I.**
   **Settings → Confirmations** gives every new QSO a default QSL / eQSL /
   LoTW status. **Sent = Y** means "already sent" and **I** means "ignore":
   either way the service sees nothing to do. Leave **Sent** blank (or **N**)
   for the services you upload to.

Still nothing? Each upload attempt is written in OpsLog's log with the
service's answer — **Help → Send log to F4BPO**.

See also [[QSL Management]].

## Exporting only part of the log (ADIF)

**File → Export ADIF** exports the whole logbook. To export only part of it (a
period, a band, a callsign, a contest…), go through the **Recent QSOs** list:

1. Open the **QSO filter** above the list and set your conditions (field,
   operator, value; several conditions with AND / OR).
2. Right-click in the list → **Export**:
   - **Export filtered view to ADIF (no limit)**: every QSO matching the
     filter, including those the list does not show;
   - or **Ctrl+A** to select all, then right-click → **Export selected to
     ADIF**.

The "with OpsLog fields" variants add the award references; Cabrillo and Excel
are in the same menu.

## The radio transmits in FT8 but puts out no power (Yaesu FTX-1…)

Update to 0.51.55 or later: OpsLog now keys a Yaesu with `TX1` for the digital
modes, as WSJT-X does. Older versions sent `MX1` (MOX), which on an FTX-1 opens
the microphone. On an older version, set both PTTs:

1. **Settings → Audio → Voice keyer messages → PTT method**: **CAT**, box
   **Keyer audio arrives on the DATA / USB input** unticked.
2. **Settings → Digital modes → PTT**: **Same as the voice keyer**.

See [[Yaesu]] (*FT8 / digital modes transmit with no audio*) and
[[Audio and Keyers]] (*Which PTT for the digital modes*).

## No audio out in FT8 / RTTY since an update, works with VOX (Kenwood TS-890…)

Since 0.51.52, OpsLog keys a Kenwood with `TX1` (DATA SEND) for the digital
modes, whatever the voice keyer's PTT. Older versions could send `TX0` (SEND),
the microphone key. `TX1` takes its audio from the input set in the radio's
menu for **data communication**: set that input to **USB** (on a TS-890:
*Audio Input Line Selection for Data Communication* → USB).

See [[Audio and Keyers]] (*Which PTT for the digital modes*).

## Can OpsLog use several screens?

No. OpsLog is a single window: its panels cannot be detached and moved to
another monitor.

## QO-100: which band is a contact logged on?

**13 cm, the uplink** — not 3 cm, where you hear it. That is the ADIF
convention: `FREQ` is where you transmit, `FREQ_RX` where you listen, and the
band follows `FREQ`. It is what LoTW and the QO-100 logs expect, and it is why
a QO-100 entity you have already worked must not come up as a new band.

Two ways to set the station up. Pick one.

**The satellite panel.** QO-100 is in OpsLog's bird list with both transponders
— narrowband linear and the wideband DATV one. The contact is filed with
`SAT_NAME`, the uplink as its frequency and the downlink as its receive
frequency, with no offsets to type in anywhere.

**The two transverter offsets.** **Settings → CAT → Transverter offset**, then
*TX offset* and *RX offset*. A single offset is for a transverter that sends
and receives on the same band; QO-100 is the case where the two differ, so the
RX offset is a field of its own. Leaving it at **0** means *the same as the TX
offset*, which on QO-100 files the contact as 13 cm both ways.

With either route the rig reads 2400.xxx MHz on transmit and 10489.xxx MHz on
receive, and the worked-before checks — the Digital decodes window, Wait &
Pounce, the band map — all judge the contact on 13 cm.

## FlexRadio: no meters when connecting by the radio's public IP

The radio is found, CAT works, but the meter bar stays on *No meters yet —
waiting for the radio's UDP stream…*. Over **SmartLink** everything works.

**Why.** The meters do not travel on the TCP link: the radio streams them over
UDP to a port OpsLog names in advance. From a hotel, a campsite or a 4G
hotspot, the router in front of your PC rewrites that port. OpsLog asks a STUN
server which public port it got and gives that one to the radio, which is
enough behind most routers. Some networks, however, are a **symmetric NAT**:
they pick a new random port for every destination, so the radio's stream lands
on a port nobody listens on. Nothing on the PC or at the station can fix that;
OpsLog's log then says *symmetric NAT* in so many words. SmartLink works
because the radio answers wherever the packet came from instead of a port
named in advance.

**What to do, in order:**

1. **Use SmartLink** from such a network.
2. **Or a VPN to the station** (WireGuard on the router, Tailscale…): connect
   to the radio's LAN address as at home, and set **Settings → CAT →
   FlexRadio → Network MTU** to **1200**. No NAT stands in between any more, and
   the port forwards to the radio can be closed.

At the station side, a pfSense/OPNsense in front of the radio also needs a
*static port* outbound NAT rule for the radio's UDP 4991, or the stream leaves
from a rewritten port.
