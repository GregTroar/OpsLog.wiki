# Local API

A small HTTP API for a companion program running **on the same PC** as OpsLog:
it can read and tune the rig, look up a callsign in the log, and log a contact.

## Switching it on

**Settings → Software Configuration → API.**

- **Off** by default.
- **Listen on** takes an IP address. **127.0.0.1** (default): only programs on
  this PC can reach it. **0.0.0.0** opens every network interface (or type the
  address of one network card), so a tablet on the LAN can reach it
  directly at `http://<PC address>:8075`. The token is then the only lock and
  travels in clear over plain HTTP: keep it to your home LAN, never forward the
  port to the internet. Windows may ask to allow OpsLog through the firewall.
- Port 8075 by default.
- A **token** is generated the first time you switch it on. Every request must
  carry it. **New token** replaces it, and the old one is refused at once.
- **Read-only** refuses logging, tuning and switching profile: only the
  reading requests answer.

## Requests

Send the token in a header, either form:

```
Authorization: Bearer <token>
X-OpsLog-Token: <token>
```

- Request bodies are JSON. Send `Content-Type: application/json`; the body
  is read as JSON whatever the header says.
- Answers are JSON (`application/json; charset=utf-8`). An error is
  `{ "error": "…" }`.
- Requests carrying an `Origin` header (a web page) are refused.

**Units and formats**

| What | Format |
|---|---|
| `freq_hz`, `rx_freq_hz` | Integer, hertz: `14074000` |
| ADIF `FREQ` (in `POST /v1/qso`) | Megahertz, as in ADIF: `"14.074"` |
| `band` | Lower case, ADIF band name: `"20m"`, `"70cm"` |
| `mode`, `submode` | ADIF mode and submode: `"SSB"` + `"USB"`, `"MFSK"` + `"FT4"`, `"FT8"` |
| `date` (in `previous`) | RFC 3339, UTC: `"2026-12-17T14:05:00Z"` |
| ADIF `QSO_DATE` / `TIME_ON` | ADIF, UTC: `"20261217"` / `"1405"` or `"140512"` |
| `dxcc` | ADIF DXCC entity number (`281` = Spain); `0` when unknown |
| `id` | Integer, the contact's number in the OpsLog logbook |

## GET /v1/version

```json
{ "app": "OpsLog", "version": "0.51.86", "api": 1, "read_only": false,
  "endpoints": ["GET /v1/version", "GET /v1/state", "GET /v1/lookup", "POST /v1/qso", "POST /v1/rig",
                 "GET /v1/qsos", "GET /v1/qso-ids", "GET /v1/profiles", "POST /v1/profile"] }
```

`endpoints` lists the requests this version answers, so a companion can tell
whether `POST /v1/rig` is there before offering tap-to-tune. `api` changes only
when an existing answer changes shape; new requests and new fields are added
without changing it.

## GET /v1/state

```json
{ "connected": true, "rig": "FlexRadio 6600", "freq_hz": 14074000, "split": false,
  "band": "20m", "mode": "FT8", "transmitting": false,
  "profile": "Home", "station_callsign": "F4BPO", "operator": "F4BPO", "my_grid": "JN36" }
```

- `rx_freq_hz` only appears in split. `freq_hz` is then the **transmit**
  frequency: log it as `FREQ`, and `rx_freq_hz` as `FREQ_RX`.
- `connected` is false when the radio is not answering, and the rig fields
  (`rig`, `freq_hz`, `band`, `mode`, `submode`) are then left out.
- Fields with no value are left out rather than sent empty.

## GET /v1/lookup

`/v1/lookup?call=EA1CJ&band=20m&mode=CW` (`band` and `mode` default to the rig's):

```json
{ "call": "EA1CJ", "band": "20m", "mode": "CW",
  "worked_count": 2,
  "previous": [ { "date": "2026-11-02T18:41:00Z", "band": "40m", "mode": "CW",
                  "freq_hz": 7012000, "rst_sent": "599", "rst_rcvd": "579" } ],
  "dxcc": 281, "country": "Spain",
  "dupe": false, "status": "new-band", "new_entity": false, "new_slot": true }
```

- `previous` is the most recent contacts first.
- `dupe`: this call is already in the log on this band and mode.
- `status`: `new`, `new-band-mode`, `new-band`, `new-mode`, `new-slot`,
  `worked`, or empty when the entity could not be resolved.
- `status` describes the **entity** on that band and mode, not the call: a
  call never logged gets `worked` when its country already is on that band and
  mode. For the call itself, read `worked_count`.
- Without a band and a mode (neither in the request nor from the rig), `dupe`,
  `status` and `new_slot` are left out and `band` / `mode` come back empty.
  `new_entity` is still given: whether the country was ever worked does not
  depend on band or mode.

## POST /v1/qso

The body is a JSON object of **ADIF field names**. Values are strings or
numbers; `true` / `false` become `Y` / `N`; `null` is ignored.

```json
{ "CALL": "EA1CJ", "RST_SENT": "599", "RST_RCVD": "579", "NAME": "Juanjo",
  "CLIENT_ID": "7f3c1e9a-2b4d-4c8e-9a10-5d6e7f8a9b0c" }
```

- `CALL` is required.
- `QSO_DATE` / `TIME_ON` default to now (UTC).
- With neither `FREQ` nor `BAND`, the rig's frequency, band and mode are used;
  with no radio connected the request is refused.
- `MODE` defaults to the rig's. Without `SUBMODE`, OpsLog fills it in where
  ADIF has one: `USB` or `LSB` for `SSB`, as the connected radio reports it.
- **Any ADIF 3.1 field is accepted** (`NAME`, `QTH`, `GRIDSQUARE`, `STATE`,
  `POTA_REF`, `SOTA_REF`, `IOTA`, `COMMENT`, `NOTES`, `TX_PWR`, `QSL_VIA`,
  `SRX_STRING`…). The common ones are stored in their own columns; the others,
  and non-standard tags such as `APP_*`, are kept with the contact and come
  back in ADIF exports. Field names hold only letters, digits and `_`.

**`CLIENT_ID`** (or an `Idempotency-Key` header) names the request, up to 128
characters; a UUID per contact is ideal. A request sent again with the same ID
does not log a second time: it gets the first answer back, with
`"replayed": true`. An ID is remembered for 24 hours; a restart of OpsLog
forgets it, and the two-minute duplicate check then still stops a resend.
`CLIENT_ID` is not stored with the contact.

The contact goes through the same path as a contact logged by WSJT-X: duplicate
check (same call, band and mode within two minutes), callbook lookup, awards,
and the uploads you have set up.

| Status | Body |
|---|---|
| `201` | Logged: `{ "id": 1234 }` |
| `202` | The logbook could not be reached; the contact is saved in the offline outbox and will be logged when it comes back: `{ "queued": true }` (no id yet) |
| `400` | Missing or invalid field: `{ "error": "CALL is required" }` |
| `401` | `"missing or wrong token"` |
| `403` | `"the API is read-only"`, or `"requests from a web page are not accepted"` |
| `409` | Duplicate: `{ "error": "duplicate (already in log within ±2 min)", "existing_id": 1230 }`. `existing_id` is the contact already in the log; it is left out when it cannot be found |
| `422` | Refused by the log: `{ "error": "…" }` |

## POST /v1/rig

Tunes the radio, for tap-to-tune. Either field alone is fine:

```json
{ "freq_hz": 14074000, "mode": "FT8" }
```

The same as clicking a spot in OpsLog: the frequency is set first, then the
mode, and a motorised antenna set to follow moves with it. `mode` is an ADIF
mode (`SSB`, `USB`, `CW`, `FT8`, `RTTY`…); OpsLog translates it for the radio.

| Status | Body |
|---|---|
| `200` | Sent to the radio: `{ "ok": true, "freq_hz": 14074000, "mode": "FT8" }`. Read `GET /v1/state` to see the radio's new state |
| `400` | Neither field, or a frequency out of range |
| `403` | Read-only |
| `502` | The radio refused it: `{ "error": "…" }` |
| `503` | No radio connected |

## GET /v1/qsos

The logbook, newest first, a page at a time:
`/v1/qsos?limit=100&band=20m&from=2026-12-01&to=2026-12-31`

```json
{ "qsos": [ { "id": 1234, "call": "EA1CJ", "date": "2026-12-17T14:05:00Z",
              "band": "20m", "mode": "SSB", "submode": "USB", "freq_hz": 14200000,
              "rst_sent": "59", "rst_rcvd": "57", "name": "Juanjo", "grid": "IN73",
              "country": "Spain", "dxcc": 281, "station_callsign": "F4BPO",
              "qsl_sent": "N", "qsl_rcvd": "N", "lotw_sent": "Y", "lotw_rcvd": "Y",
              "updated_at": "2026-12-17T14:05:02Z" } ],
  "next_cursor": "2026-12-17T14:05:00_1234",
  "server_time": "2026-12-17T15:00:00Z" }
```

| Parameter | |
|---|---|
| `limit` | 1 to 1000, 100 by default |
| `cursor` | The `next_cursor` of the previous page. No `next_cursor`: last page |
| `call` | Exact callsign |
| `band`, `mode` | As in ADIF |
| `from`, `to` | Dates `2026-12-17`, UTC, inclusive |
| `changed_since` | RFC 3339: only contacts added or edited since then |

**Keeping a copy up to date**: send the `server_time` of your last sync as
`changed_since` and page through what comes back. Deleted contacts leave no
trace: `GET /v1/qso-ids` returns `{ "ids": [1, 2, …] }`, every id in the log,
and an id you hold that is not in it was deleted.

## GET /v1/profiles · POST /v1/profile

`GET /v1/profiles`:

```json
{ "profiles": [ { "id": 1, "name": "Home", "station_callsign": "F4BPO",
                  "operator": "F4BPO", "my_grid": "JN36", "active": true },
                { "id": 2, "name": "Portable", "station_callsign": "F4BPO/P", "active": false } ] }
```

`POST /v1/profile` with `{ "profile": "Portable" }` (the name, any case) or
`{ "id": 2 }` switches profile, exactly as in OpsLog: the logbook, the radio
link and the settings follow. The answer is the profile now active.
`404` for an unknown profile, `403` in read-only.

## Example

```
curl -H "Authorization: Bearer <token>" http://127.0.0.1:8075/v1/state
curl -H "Authorization: Bearer <token>" -H "Content-Type: application/json" -d "{\"CALL\":\"EA1CJ\",\"RST_SENT\":\"59\",\"RST_RCVD\":\"59\"}" http://127.0.0.1:8075/v1/qso
curl -H "Authorization: Bearer <token>" -H "Content-Type: application/json" -d "{\"freq_hz\":14074000,\"mode\":\"FT8\"}" http://127.0.0.1:8075/v1/rig
```
