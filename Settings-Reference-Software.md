# Settings reference — Software

> 🇫🇷 Cette page en français : **[Référence des réglages — Logiciel](Settings-Reference-Software-fr)**

Every setting of the **Software Configuration** group of the Settings window, in
the order the tree shows them: General, Appearance, E-mail, Callsign Lookup,
Lists → Bands, Lists → Modes, DX Cluster, DXHunter and Connections (the UDP
integrations).

The ADIF, Sync, Web Publishing, Database and Autostart sections of the same
group are covered in [Settings reference — Data, sync and maintenance](Settings-Reference-Data).

---

## General

**Language** — The interface language: English, Français, Deutsch, Español,
Nederlands, Русский, Italiano or Português. It switches at once. A string not
yet translated shows in English.

**Date display** — **Standard** (2026-07-30 14:25), **French** (30-07-2026) or
**US** (07-30-2026). Display only: the log always stores dates in the ADIF
format, so changing this never alters a QSO and never breaks an export.

**Frequency display** — **Hz** (14.025.350) or **kHz** (14.025). Display only;
the log keeps the frequency to the hertz either way. Pick kHz if you find the
long form noisy and never need the last three digits.

**IARU region** — Region 1 (Europe, Africa, Middle East), Region 2 (Americas) or
Region 3 (Asia-Pacific). It decides the band edges and mode segments drawn on
the band maps — Region 2's 40 m runs to 7.300, Region 1's stops at 7.200. It does
not filter spots or change what you can log. Set it to where you operate.

**Theme** — The colour theme of the whole interface: Auto (follows the system)
or one of the light, dark and high-contrast themes. Fresh installations start in
Graphite dark.

**Auto-focus "Worked before" for known stations** — When the callsign you type
has already been worked, the Worked before tab comes forward by itself. Off by
default, because jumping tabs while you are still typing is disruptive; turn it
on if the first thing you always look at is the previous QSOs.

**Clicking a recent QSO fills an empty callsign field** — A click on a row of
Recent QSOs puts that callsign in the entry field, as long as the field is
empty. Handy for working the same station again on another band. Off by
default.

**"Worked before" folds portable callsigns together** — RK3DWA also finds
RK3DWA/3, /P, /MM, and the other way round, in the worked-before list and the
band matrix. On by default. Turn it off if you want a portable operation to look
new. Contest dupe checking always stays exact.

**Show the antenna beam heading on the Main map** — Draws the rotator heading as
a lobe on the Main map. On by default. Which bands draw it is set in
[Lists → Bands](#lists--bands) (the Rotor column).

**Open the US States tab on a US callsign** — Brings the US States tab forward
when you type a US call. The tab exists either way; this only decides whether it
opens by itself. Off by default; useful if you chase WAS.

**Super Check Partial / N+1 callsign helper** — Shows two columns as you type a
callsign: known calls that contain what you typed (Partial) and calls one
character away (N+1). Ticking it downloads the community MASTER.SCP list. Turn
it on for contests and pile-ups, where a busted call costs points. See
[Super Check Partial / N+1](Logging-Basics#super-check-partial--n1).

**Also use Club Log's call list (~180k calls, weekly)** — Shown once SCP is on.
Merges Club Log's list of calls active on the air in the last three years with
MASTER.SCP, which is mostly contest stations. Turn it on if you work a lot of
non-contest DX and want them suggested too.

**Update SCP list** — Downloads the lists again now. The line beside it shows
how many calls are loaded and the date.

**QSO start time = end time** — Logs the start time equal to the moment the QSO
is completed. Use it when you call a station for a long time: otherwise the
start time is when you first typed the call, minutes early, and LoTW may not
match it. Off by default.

**Show QSO rate in the header** — Adds a QSOs-per-hour meter to the top bar,
projected from the last 10 and 60 minutes. Useful in contests and pile-up runs.
Off by default.

**Look up the callsign only after leaving the field** — The callbook lookup
waits until you leave the callsign field instead of firing as you type, and the
start time waits too. Turn it on if partial lookups cost you quota or slow a
weak connection. Off by default.

**Group digital modes as one (DXCC-style)** — FT8, FT4, RTTY… count as one
Digital mode in the band matrix and the cluster, the way DXCC counts them. Off,
each digital mode is its own slot, so FT4 after FT8 is a new mode. Turn it on if
you only chase the award's mode categories.

**Digital row in the band matrix** / **Rows** — Which digital row the band
matrix opens on (DIGI is every digital mode together, or pick one mode such as
FT8), and how many digital rows it shows (1 to 3, each with its own mode). The
row still rotates through your modes when you click it; this only says where it
starts. Pick your main mode if you work only FT8 and are tired of clicking past
DIGI.

**SAT column in the band matrix** — Adds a satellite column to the band matrix.
Turn it on if you work satellites. Off by default.

**OpsLog chat with every user (your callsign and name)** — Joins the chat room
shared by every OpsLog user; a globe button appears in the header. You appear
with the active profile's callsign and operator name. Off by default. See
[OpsLog chat](OpsLog-On-Air#opslog-chat).

**Distances in miles** — Shows every distance in miles instead of kilometres.
Display only.

**Check for updates at startup** — Looks for a new version when OpsLog starts.
On by default. Turn it off only on a station with no internet access or where
updates are managed by hand.

**Send anonymous usage statistics** — A once-a-day heartbeat: installation ID,
version and operating system. No callsign, no QSO data. On by default; untick to
opt out.

**Draw the window with the graphics card** — Linux only. On by default. Turn it
off if small text looks blurred; restart OpsLog to apply.

**Beta code** — A code given by the author offers pre-release builds in the
updater. Leave it empty (the normal channel) unless you were asked to test a
build. The field says **active** or **unknown code** as you type.

### Main view

What the Main tab shows, saved per profile. Details:
[Settings and Data](Settings-and-Data).

**Columns** — How many columns of panes the Main tab has (1 to 5).

**Rows** (one per column) — How many panes each column holds (1 to 3), so
column 1 can have two panes and column 2 one.

**Pane separation** — How panes are told apart on screen: **None**, **Outline**,
**Outline + titles** or **Colour + titles**. Per computer.

**Pane pickers** — One dropdown per cell, for example the two maps, Recent QSOs,
Cluster spots, Digital, Worked before, Station Control, Watchlist, Wattmeter,
Globe, Who hears me, Net control, and the radio consoles available with your CAT backend (Flex, Icom, Yaesu, Elecraft,
SunSDR, Remote). Every cell but the first can be **— none —**. Empty cells close
up; the panel says so when the drawn shape differs from the one you asked for.

### Password encryption

**Passphrase** / **Confirm** / **Encrypt** — Encrypts every saved password
(callbook, cluster, e-mail, online logbooks…) with a passphrase that OpsLog asks
for at each launch. The encrypted values travel with your data folder; on
another PC you only type the passphrase. Use it if other people can reach your
data folder. If you forget the passphrase, the passwords cannot be recovered and
must be typed again. See [Security](Security).

**New passphrase** / **Change** — Shown once encryption is on and unlocked:
replaces the passphrase.

**Remove encryption (store passwords in clear)** — Goes back to plain storage.

### ClubLog exceptions (DXpedition overrides)

**Use ClubLog Country File for callsign resolution** — Adds Club Log's
date-ranged callsign exceptions, which cty.dat does not have: a DXpedition call
or a reused call then resolves to the right entity for the date of the QSO.
Recommended for DXCC chasers. The first time you tick it, the data is
downloaded.

**Download / Update ClubLog data** — Fetches the file again now. The line beside
it shows how many exceptions are loaded and the date.

### ClubLog Most Wanted

**Show ClubLog "Most Wanted" rank in the entry matrix** — Adds an `MW #rank` pill
next to the entity name, personalised to your callsign. Turn it on to see at a
glance how rare an entity is. The list is downloaded the first time.

**Download / Update Most Wanted** — Fetches the list again now.

---

## Appearance

**Entry strip and widgets at the bottom** — Swaps the whole top band (entry
strip, F1-F5 panel, widgets) with the tabbed area, so the field you type in is
at the bottom. For a screen mounted above eye level. Off by default.

**Entry and details size** — 100 % to 200 %. Enlarges only the entry strip and
the details panel, the parts you read while working a station, and leaves the
log and maps at their density. Meant for operators who do not see well.

**Font** — The typeface of the whole interface, chosen from the fonts installed
on this computer. **Default** keeps OpsLog's own.

**Size** — The base text size, 11 to 16 (13 is the default).

**Zoom** — 100 % to 175 %. Scales everything, text and boxes alike. Use it on a
high-resolution screen where everything looks tiny. Ctrl+0 puts it back to
100 %.

**Mark LoTW users on the band map** — Shows the same **L** badge as the cluster
list on band-map spots of stations that use LoTW.

**Mark eQSL members on the band maps** — **E** for a member, **AG** for
Authenticity Guaranteed. On by default; untick if you do not care about eQSL.

**Alternate row colours in Recent QSOs** — One row in two on a slightly
different background, to keep your line across a wide table. On by default.
**Alternate row** picks the colour; **Follow the theme** goes back to the
theme's own.

**Colour whole rows by QSL status** — Colours the rows of the log grid by QSL
status, as Logger32 does. When ticked:

- **Style** — **Left stripe**, **Filled row**, **Both** or **Text**. With a
  filled row, **Strength** sets how strong the tint is.
- **The rules**, in priority order — **To be sent**, **Confirmed**,
  **QSL sent**, **Worked, nothing sent**. A contact is often several at once;
  the first rule that matches decides the colour. Each rule can be switched on
  or off, given a colour (palette or **Pick any colour**), and narrowed to some
  channels: Paper QSL, LoTW, eQSL, QRZ.com, HAMLOG.online. None ticked means all
  of them.

**Choose the band/mode matrix colours** — Recolours the PH/CW/DIG grid in Stats
(F1): call confirmed, call worked, entity confirmed, entity worked, not worked,
current entry, and the two dots for this callsign worked or confirmed. A sample
row shows the result live. Off, each theme uses its own colours. **Back to the
theme's colours** resets them.

**Widget order** — The order of the whole strip beside the entry: QSO entry,
the F1-F5 panel and each widget. Drag a row to move it; a widget switched off
keeps its place. **Reset to the default order** restores it. See
[The widget strip, in your own order](Logging-Basics#the-widget-strip-in-your-own-order).

---

## E-mail

The mail account OpsLog sends from: QSO audio recordings, OpsLog QSL cards, and
**Help → Send log to F4BPO**. More in [E-mail eQSL](QSL-Management#e-mail-eqsl).

**Enable e-mail sending** — The master switch. Off, nothing is ever sent.

**SMTP server** — Your provider's outgoing mail server, for example
`smtp.gmail.com`.

**Port / encryption** — **STARTTLS (587)**, **SSL/TLS (465)** or **None**.
Use what your provider documents; 587 with STARTTLS is the common case. None is
only for a local relay.

**SMTP requires authorization** — Ticked for almost every provider. Untick only
for a relay that accepts mail without a login.

**Username** / **Password** — The mail account login. With Gmail or Microsoft,
use an **app password**: their normal password is refused.

**From address** — The address the mail is sent from.

**Reply-To address** — Optional. Where your correspondents' replies go, for
example your personal inbox. Leave it empty to use the From address.

**Send test e-mail** — Saves the settings and sends a test message to check
them.

**QSO recording e-mail** — **Subject** and **Body** of the message that carries
a QSO's audio recording. Variables: `{CALL}` `{DATE}` `{BAND}` `{MODE}`
`{MYCALL}`.

**OpsLog QSL card e-mail** — **Subject** and **Body** of the message that
carries an OpsLog QSL card, with the same variables.

**Auto-send OpsLog QSL when a QSO is logged** — Sends the card as soon as the
QSO is saved, but only when the contact has an e-mail address (from the
callbook) and a default QSL design exists. Off by default; leave it off if you
prefer to choose who gets a card.

**Pick one of my designs at random** — Each card uses one of your QSL designs at
random instead of the default one. Tick the designs to draw from (shown when you
have at least two); none ticked means all of them.

**Default QSL message (on the card)** — Printed on the card when the QSO has no
QSL Message of its own, e.g. "Thanks for the QSO". A QSO's own QSL Message
always wins.

---

## Callsign Lookup

A **Primary** provider and an optional **Failsafe**, consulted only when the
Primary finds nothing or errors. More in
[Callbook lookup options](Logging-Basics#callbook-lookup-options).

**QRZ.com** / **HamQTH** — **User** and **Password** for each service. QRZ.com
needs an XML subscription for full data; HamQTH is free.

**Primary** / **Failsafe** — Which service is asked first and which one is the
backup. A provider can only be chosen once its credentials are filled. Leave
both empty during a contest to skip the network entirely.

**Test** — Runs a sample lookup with the credentials typed, without saving
them. **Result** shows the answer.

**Show QRZ profile pictures** — Shows the operator's photo. May noticeably slow
lookups on a busy contest day; turn it off then.

**QRZ.com: use the nickname as the name** — Fills Name with the name the
operator goes by on the air rather than the registered name. QRZ.com only;
HamQTH already does this.

**First name only** — The Name field gets the first name alone (QRZ.com and
HamQTH), as Logger32 does. Calls already in the cache keep their full name until
the cache entry expires.

**TTL (days, 0 = no cache)** — How long a successful lookup is kept before
OpsLog asks the service again. 0 switches the cache off: every callsign is
fetched each time and counts against a QRZ.com quota.

**Clear cache now** — Forgets every cached lookup, for example after a station
has updated its callbook page.

---

## Lists → Bands

The bands the interface offers: the entry strip, the band-slot grid and the
band-map switcher show only what is in the right-hand column. More in
[Bands and modes: your lists, everywhere](Settings-and-Data#bands-and-modes-your-lists-everywhere).

**Available** — The band catalogue. Click a band to add it.

**Custom band (e.g. 4m)** + **+** — Adds a band that is not in the catalogue.

**Selected** — Your bands. The arrows set the display order; the bin removes a
band.

**Rotor** — Tick the bands that are on a rotatable antenna: the beam heading is
drawn on the map only on those bands. Untick a band on a vertical or a dipole,
where a lobe across the map would be misleading. With nothing ticked, every band
draws it.

---

## Lists → Modes

**Available** — The mode catalogue, each with its default RST. Click a mode to
add it.

**Custom mode** + **+** — Adds a mode that is not in the catalogue.

**Selected** — Your modes, which is what every mode picker shows. The arrows
set the order; **Mode** can be renamed; **RST snt** and **RST rcv** are the
reports filled in when you pick that mode in the entry form, unless you have
already typed one; the bin removes a mode. **Add blank row** adds an empty line
to fill in.

**RST report lists** — The choices offered in the entry form's RST dropdowns,
per mode family: **Phone (SSB/AM/FM)**, **CW / RTTY / PSK**,
**Digital (FT8/FT4/JT…) — dB** and **SSTV — RSV**. One value per line; the first
is at the top of the list.

---

## DX Cluster

One or several telnet nodes. The first enabled one is the **master**, used for
sending commands and spots. More in [DX Cluster and Spots](DX-Cluster-and-Spots).

**The node list**:

- **Checkbox (enabled)** — The node is in use. Unticked, it is kept but never
  connected.
- **Auto** — The node is connected at start-up (with *Auto-connect* below). Untick
  it for a node you want to open only by hand.
- **Status** — Connected, connecting, reconnecting (with the retry count),
  error or disconnected.
- **Actions** — Connect / disconnect this node, **Move up** / **Move down** (the
  top enabled one is the master), **Edit**, **Delete**.

**Add cluster** — Opens the node editor:

- **Start from a known cluster** — Fills the address and port of a known node.
  Everything stays editable.
- **Display name** — How the node is named in the lists.
- **Host** / **Port** — The telnet address (7300 is common).
- **Login callsign (optional)** — Empty logs in with the active profile's
  callsign. Fill it to log in as another call, e.g. with an SSID.
- **Password (optional)** — Only for nodes that ask for one.
- **Init commands** — Sent one per line, 0.5 s apart, right after login, e.g.
  `set/needsdxcc` or `sh/dx 30`. Lines starting with `//` are comments.
- **Spot time colour** — The time of every spot from this node is shown in that
  colour. Useful to recognise your own skimmer at a glance. Empty = no colour.
- **Enabled** — Same as the checkbox in the list.

**Connect all** / **Disconnect all** — Act on every enabled node at once.

**Auto-connect all enabled on app start** — Connects the enabled nodes (those
with **Auto** ticked) when OpsLog starts. Off by default.

**Command buttons** — Twelve buttons for the cluster tab, each with a **Button**
label and the **Command** it sends to the master node, for example a filter you
use often.

**Already worked only on the same slot** — A spot shows "worked" only if you
worked that call on the same band and mode, not anywhere. Turn it on if you chase
band-mode slots. Off by default.

**Fade the spots that bring nothing** — Spots you have already worked on that
band and mode, with no marker, are dimmed. On by default; turn it off when you
read the list as a list (contest, net, band watching).

**Spot lifetime** — Minutes before a spot is removed from the cluster list and
every band map: Keep (0, the default), 5, 10, 15, 30, 60, or any value up to 720.
Shorter keeps the band maps current; Keep relies on *Spots kept* alone.

**Spots kept** — How many spots the list holds: 500, 1000 (default), 2500, 5000,
or any value up to 10 000. Whichever of this and the lifetime runs out first
removes a spot. Lower it on an old PC if the cluster list drags.

**Mark the station you tune away from** — If you leave a callsign in the entry
field and move the VFO more than 400 Hz, the station is marked where you heard
it, on the band map and panadapter. Never sent to a cluster. Off by default. See
[Marking a station where you heard it](DX-Cluster-and-Spots#marking-a-station-where-you-heard-it).

**Put the spot's comment in the Comment field** — When you click a spot (list,
band map or panadapter), its comment goes into the QSO's Comment. Off by
default; turn it on if spot comments carry things you want to keep (a park, an
IOTA, a QSL route).

**Watch for band openings** — On 10, 6, 4 and 2 m, OpsLog watches for an
opening; ticking it adds the two RBN nodes and starts the PSK Reporter feed.
When ticked:

- **Band buttons** — The bands watched.
- **Count receivers within … km** — How near a receiver has to be for its report
  to count as evidence about your path (300 km by default; 100 km suits 2 m,
  1000-2000 km where stations are sparse). Shared with Chase new.
- The line below shows whether the PSK Reporter feed is up; it needs your
  station locator.

See [Band openings](DX-Cluster-and-Spots#band-openings).

---

## DXHunter

What you hunt. It decides the badges in the DX Cluster, the FT decodes and
Chase new alike.

**Chase** — **New — never worked** (the default) flags only what you have never
worked; **New and unconfirmed** keeps a category flagged until it is confirmed.

**Confirmed by** — LoTW, QSL card, eQSL, QRZ.com: which confirmations count. The
band/mode matrix colours by it whatever the Chase mode. LoTW, card and eQSL are
ticked by default; untick eQSL if it does not count for the awards you chase.

**Chase POTA** — Off: no NEW POTA badge or filter, and the POTA column stays
empty. On by default.

**Chase SOTA** — Off: the SOTA column stays empty. On by default.

**Chase US counties** — Off: no NEW COUNTY badge or filter in the cluster. On by
default.

**Chase new prefixes** — Off: no NEW PFX badge or filter. On by default.

**Chase US states** — Off: no NEW STATE badge or filter. On by default.

**Chase CQ zones (WAZ)** — Flags new CQ zones per band, from the CQ zone logged
on your QSOs. On by default. **Once on any band is enough** — ticked, a zone
worked on any band is no longer new.

**Chase new grids** — Flags grid squares you still need. Off by default; for
VUCC or grid chasers. Under it:

- **Match a square by** — When a square counts as already worked: this band +
  this exact mode, this band + any FT mode, this band + any digital mode, or any
  band with the same three choices. Narrower means more squares to chase. See
  [When is a square still NEW?](Digital-Modes-and-GridTracker#when-is-a-square-still-new).
- **Save the locators from FTx decodes** — Keeps the squares heard in decodes
  across restarts. Always on while grid chasing is on. The line below counts the
  locators known and those waiting to be written.

**Chase new (PSK Reporter)** — A panel of stations decoded near you that are new
against your log. Digital modes only. Off by default. When ticked:

- **Count receivers within … km** — How far a receiver may be and still count as
  near you. Shared with the band-opening watch.
- **Bands to list** — Which bands the panel lists (**All** ticks every one). This
  does not change what your station can work.

See [Chase New](Digital-Modes-and-GridTracker#chase-new--what-is-on-the-air-near-you).

**Analyse the station being called** — A panel beside the decodes: has he
decoded you, and where his passband is free. Off by default. **Feed to subscribe
to**: **This station only (light)**, the default, or **The whole band (instant,
heavy)** for an operator who changes target constantly on a powerful PC. See
[the PSK Reporter panel](Digital-Modes-and-GridTracker#can-he-hear-me--the-psk-reporter-panel).

**Decodes kept in the panel** — 250, 500 (default), 1000, 2000, 5000, or any
value up to 20 000. Anything older than half an hour is dropped anyway. Lower it
if the decodes list drags.

**Spot lifetime in the watchlist** — Minutes a spot stays in the watch list
view: 0 (shows all), 15, 30, 60, 120, 240, or any value. It can only hide: a spot
already removed by the cluster lifetime does not come back.

**Clean the watch list automatically** + **days without a spot** — A callsign
that has been spotted and then stays quiet that many days is removed. One never
spotted is kept. Off by default.

**Contest** — How a special-event fleet joins the watch list by itself:

- **Auto-add on** — Any spotted callsign *containing* this text joins the watch
  list as a contest entry (WWA catches TM29WWA, HB9WWA, F4WWA/P). Empty switches
  it off.
- **And these callsigns, one per line** — Calls added as contest entries even
  if they do not contain the text.

**Auto-call** — OpsLog answers the best station on the air without you clicking
it. **This keys your transmitter by itself**: leave it off unless you mean it.
Full rules in [Auto-call](Digital-Modes-and-GridTracker#auto-call). When ticked:

- **Chase only** — One or more callsigns (space or comma); nothing else is
  called. Empty calls whatever the log needs.
- **Calls before giving up** (7) and **if watched** (15) — How many times a
  station is called before giving up, normally and for a watched callsign.
- **Missed periods** (3) — Your own transmit periods with no decode of the
  station before it is dropped.
- **Series per station** (3) and **Rest (overs)** (1) — How many series of calls
  a station gets, and how many of its overs to wait between them.
- **Call only what the decodes list is showing** — On by default: the filters of
  the decodes list also steer the transmitter.
- **Answer a station that is working someone else** — MSHV and OpsLog only;
  WSJT-X and JTDX drop that reply unsent. Under it, **other callers before a
  station is left alone** (5): a station already called by that many others is
  in a pile-up and is skipped; 0 turns the brake off.
- **Answer stations calling me, even if the log does not need them** — On by
  default. Off, auto-call works only stations you need, then goes quiet. A
  watched callsign is always answered.
- **Log every decision** — Writes one line per period to the application log.
  Use it when nothing is being called and you want to know why; leave it off
  otherwise.

---

## Connections (UDP integrations)

How OpsLog talks to WSJT-X, JTDX, MSHV, JTAlert, GridTracker, N1MM, PstRotator
and other programs. Each service, the ports and the pitfalls are in
[Connections](Connections) and
[Digital modes: WSJT-X, GridTracker and OpsLog together](Digital-Modes-and-GridTracker).

**Highlight decodes in WSJT-X / JTDX** — Colours the callsigns in the decoder's
own Band Activity window from your log. When ticked:

- **Colours** — One background colour each for Watch list, New DXCC, New band,
  New state and Worked; the text colour follows. **Reset to the defaults**
  restores them.
- **Mark stations already worked** — Also colours stations you have already
  worked, not only the ones you need.

**Switch the decoder's mode from spots** — Clicking an FT4 spot while WSJT-X /
JTDX sits in FT8 switches its mode too. On by default.

**Inbound — OpsLog listens**, **Outbound — OpsLog sends**, **Inbound TCP —
OpsLog listens** — Three lists of connections. Each row has an enable checkbox,
**Edit** and **Delete**; **Add** creates one. Rows you do not need can simply be
left unticked.

**The connection editor**:

- **Name** — Your label for the row.
- **Service type** — Picking one fills sensible defaults. Inbound: WSJT-X /
  JTDX / MSHV (logs FT8/FT4 QSOs and fills the callsign live), ADIF message
  (JTAlert, GridTracker), N1MM Logger+ (contest XML), Remote callsign (DXHunter,
  custom). Inbound TCP: WSJT-X protocol over TCP (YONIQ). Outbound: ADIF Message
  (each logged QSO), WSJT-X logged QSO, Relay the WSJT-X stream, Custom message,
  PstRotator frequency, N1MM RadioInfo (freq + mode), RF2K-S amplifier (band
  follow).
- **Port** — The UDP or TCP port. Must match the other program.
- **Multicast** + **Multicast group** — Listen on a multicast group instead of a
  single address, so several programs can receive the same WSJT-X stream. Use
  the same group as the sending program (WSJT-X / MSHV: 239.255.0.1).
- **Destination IP** — Outbound only: where the packets go. 127.0.0.1 for a
  program on the same PC; for the RF2K-S, the broadcast address of its network
  (e.g. 192.168.1.255).
- **Send to online logbooks** — Inbound rows that log QSOs: **Except contests**
  (default), **Always** or **Never** uploads the QSOs received this way.
- **Enabled** — Same as the row's checkbox.

**Custom message** rows also have:

- **Fires on** — Band change (radio), QSO logged, Rotator command, Callsign
  lookup, Spot alert.
- **Sends as** — **UDP message** or **URL (HTTP GET)**.
- **URL** — For HTTP; credentials may be written as `http://user:pass@host/…`
  and are stored as typed.
- **Destination IP**, **Line end** (None, LF, CRLF) and **Message** — For UDP.
- **Fields for this trigger** — The `{fields}` the chosen trigger can fill;
  anything else comes out empty.

For an antenna switch, Station Control's relays are a better fit than a URL on
band change: they keep the state.

**Reload all** — Restarts every enabled listener, after changing something by
hand or when a port was busy.
