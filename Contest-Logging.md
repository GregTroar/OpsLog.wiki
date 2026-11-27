# Contest Logging

> 🇫🇷 Cette page en français : **[Contest](Contest-Logging-fr)**

**Contest tab.** Turn it on from **Tools → Contest mode**, pick a contest and an
exchange, and OpsLog handles the rest.

## Setup

- **Contest** — the whole ADIF `CONTEST_ID` list, the common ones on top
  (**Common ones** / **All (ADIF)**), with a **Filter…** box to find one by name
  or code. **DX Marathon** is in the list too: it counts the period and writes no
  `CONTEST_ID`.
- **Exchange** — a **Serial** (auto-incrementing, **Next serial** shows the next
  one) or a **Fixed exchange**. Choosing another contest starts the serial at 1
  again.
- **Window** — **Start (UTC)** / **End (UTC)**. An empty end means open; the
  window decides which contacts belong to the contest log. An end before the
  start is flagged instead of showing an empty log.
- **Cut numbers** — one switch per digit: **0 as T** and **9 as N** (on by
  default), **1 as A** (off by default). They apply to the numbers your CW macros
  send.
- **Slow down for the serial** — the serial is sent a few **WPM slower** than the
  speed in force (you set how many), and the speed comes back straight after.
- **Spot each station as it is logged** — in **S&P** only; the comment is the
  mode, then the contest code (`CW CQ-WPX-CW`).

Press **Start contest**. Once started, the setup card folds away and the
contest's name stays in the header.

## While operating

- OpsLog fills `CONTEST_ID` and the **sent / received** exchanges (`STX` /
  `SRX`) by itself. In the entry strip, QTH is replaced by **Snt** (read-only)
  and **Rcv**; **Tab** goes from the callsign straight to **Rcv**, **Shift+Tab**
  back.
- **Dupe** detection: a call already worked on the same band and mode class
  turns the callsign field red and shows a **DUPE** badge.
- **RUN / S&P** — two badges beside the statistics. **F1** (CW macro or voice
  keyer) sets **RUN**; moving the dial more than 1 kHz away from the run
  frequency puts you back in **S&P**.
- **Worked spots in red** — in the DX cluster, a spot for a station already worked
  in this contest on that band, in the mode you are running, is written in red.
- **Statistics** instead of a score: this hour, the last 60 minutes, the rate over
  the **Last 10** and **Last 100** contacts, **Time on** / **Time off** (a gap
  over 30 minutes counts as off), and the time since the **Last QSO** and the
  last **Band change**.

## The contest log

While a session runs, the tab lists the contest's own contacts — the ones
carrying its contest ID inside its window — newest first, with the exchange sent
and received. A station already worked on the same band and mode class is marked
**dupe**.

**Click a contact to correct it**: the QSO editor opens on its **Contest** tab,
on the exchange.

## Nothing leaves the station during a contest

A contact logged in contest mode is **not uploaded** to the external services and
**not QSLed** as it is logged: a serial may still be wrong, and nobody wants forty
QSL e-mails an hour. Send the log once the contest is over — select the contacts
in Recent QSOs, right-click, **Send to external services**. DX Marathon contacts
carry no contest ID and upload as usual.

## The contest pane and its layout

- The contest panel can be one of the **Main view** panes (**Contest**), so the
  log sits beside the rest of the station instead of on its own tab.
- A **Main view layout** can be bound to **Contest** (with **Follow the radio's
  mode, and contests** ticked): it comes up while contest mode is running and wins
  over the mode's own layout; the mode's layout comes back when the contest stops.

## Export

Export the contest log to **Cabrillo** for submission (Recent QSOs → export), or
to ADIF. See [[Import and Export ADIF]].

## Tip

Use **Bulk edit field** (right-click in Recent QSOs) to fix a contest field
across many QSOs at once — e.g. set `CONTEST_ID` or an exchange string on an
imported batch.

## The band plan during a contest

A contest does not respect the band plan: an RTTY weekend fills the phone
segments. This is why “the mode follows the frequency” is off by default: with it
on, OpsLog would pull you back to SSB at every turn of the VFO. If you have
switched it on, switch it off for the weekend, in **Settings → Band plan**.
See [[CAT Control]].

## Your CW macros change by themselves

Every F-key carries a second message for contests, and the contest one is sent
while the session above is **Active**: "CQ TEST" instead of a leisurely CQ, a
serial number instead of a name and a QTH. Nothing is retyped on Saturday
morning and nothing has to be put back on Sunday night. An empty contest box
keeps the key's normal message, so only the two or three that differ need
filling in. See [[Audio and Keyers]].
