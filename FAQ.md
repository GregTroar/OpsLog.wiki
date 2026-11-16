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
