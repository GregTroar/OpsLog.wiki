# Contest Logging

> 🇫🇷 Cette page en français : **[Contest](Contest-Logging-fr)**

**Contest tab.** Pick a contest and an exchange, and OpsLog handles the rest.

## Setup

- **Contest** — from the built-in ADIF `CONTEST_ID` list.
- **Exchange** — a **running serial** (auto-incrementing) or a **fixed exchange**.
- **Window** — start / end times; QSOs outside are flagged.

## While operating

- OpsLog auto-fills `CONTEST_ID` and the **sent / received serials** (`STX` /
  `SRX`).
- **Dupe** detection flags a call already worked in the contest.
- A live **scoreboard** tracks your progress.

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
