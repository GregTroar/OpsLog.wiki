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

## Can OpsLog use several screens?

No. OpsLog is a single window: its panels cannot be detached and moved to
another monitor.
