# Local API

A small HTTP API for a companion program running **on the same PC** as OpsLog:
it can read the rig, look up a callsign in the log, and log a contact.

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
- **Read-only** refuses logging: only the version, the state and lookups answer.

## Requests

Send the token in a header, either form:

```
Authorization: Bearer <token>
X-OpsLog-Token: <token>
```

Requests carrying an `Origin` header (a web page) are refused. Answers are JSON;
an error is `{ "error": "…" }`.

| Request | Answer |
|---|---|
| `GET /v1/version` | `{ "app", "version", "api": 1, "read_only", "endpoints" }` |
| `GET /v1/state` | The rig and the station: `connected`, `freq_hz`, `rx_freq_hz` (split only), `split`, `band`, `mode`, `submode`, `transmitting`, `profile`, `station_callsign`, `operator`, `my_grid`. `connected` is false when the radio is not answering, and the rig fields are then left out. |
| `GET /v1/lookup?call=EA1CJ&band=20m&mode=CW` | `worked_count`, `previous` (the most recent contacts: `date`, `band`, `mode`, `submode`, `freq_hz`, `rst_sent`, `rst_rcvd`), `dxcc`, `country`, `dupe` (this band and mode already in the log), `status` (`new`, `new-band-mode`, `new-band`, `new-mode`, `new-slot`, `worked`, or empty when the entity is unknown), `new_entity`, `new_slot`. `band` and `mode` default to the rig's. |
| `POST /v1/qso` | Logs one contact. See below. |

## Logging a contact

The body is a JSON object of **ADIF field names**:

```json
{ "CALL": "EA1CJ", "RST_SENT": "599", "RST_RCVD": "579", "NAME": "Juanjo" }
```

- `CALL` is required.
- `QSO_DATE` / `TIME_ON` default to now (UTC).
- With neither `FREQ` nor `BAND`, the rig's frequency, band and mode are used;
  with no radio connected the request is refused.
- `MODE` defaults to the rig's.

The contact goes through the same path as a contact logged by WSJT-X: duplicate
check (same call, band and mode within two minutes), callbook lookup, awards,
and the uploads you have set up.

| Status | Meaning |
|---|---|
| `201` | Logged: `{ "id": 1234 }` |
| `202` | The logbook could not be reached; the contact is saved in the offline outbox and will be logged when it comes back: `{ "queued": true }` |
| `400` | Missing or invalid field |
| `401` | Missing or wrong token |
| `403` | Read-only, or a request from a web page |
| `409` | Duplicate |
| `422` | Refused by the log |

## Example

```
curl -H "Authorization: Bearer <token>" http://127.0.0.1:8075/v1/state
curl -H "Authorization: Bearer <token>" -d "{\"CALL\":\"EA1CJ\",\"RST_SENT\":\"59\",\"RST_RCVD\":\"59\"}" http://127.0.0.1:8075/v1/qso
```
