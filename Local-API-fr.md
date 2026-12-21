# API locale

Une petite API HTTP pour un programme compagnon qui tourne **sur le même PC**
qu'OpsLog : il peut lire et régler la radio, chercher un indicatif dans le journal et
enregistrer un contact.

## L'activer

**Réglages → Configuration logicielle → API.**

- **Coupée** par défaut.
- **Écoute sur** prend une adresse IP. **127.0.0.1** (par défaut) : seuls les
  programmes de ce PC la joignent. **0.0.0.0** ouvre toutes les interfaces (ou
  l'adresse d'une seule carte réseau), une tablette du réseau
  local la joint donc directement à `http://<adresse du PC>:8075`. Le jeton est
  alors le seul verrou et circule en clair en HTTP : à garder sur le réseau de la
  maison, ne jamais ouvrir le port vers internet. Windows peut demander
  d'autoriser OpsLog dans le pare-feu.
- Port 8075 par défaut.
- Un **jeton** est créé la première fois qu'on l'active. Chaque requête doit le
  porter. **Nouveau jeton** le remplace, et l'ancien est refusé aussitôt.
- **Lecture seule** refuse l'enregistrement, le réglage de la radio et le
  changement de profil : seules les requêtes de lecture répondent.

## Les requêtes

Le jeton va dans un en-tête, au choix :

```
Authorization: Bearer <jeton>
X-OpsLog-Token: <jeton>
```

- Les corps de requête sont en JSON. Envoyez `Content-Type: application/json` ;
  le corps est lu comme du JSON quel que soit l'en-tête.
- Les réponses sont en JSON (`application/json; charset=utf-8`). Une erreur est
  `{ "error": "…" }`.
- Les requêtes qui portent un en-tête `Origin` (une page web) sont refusées.

**Unités et formats**

| Quoi | Format |
|---|---|
| `freq_hz`, `rx_freq_hz` | Entier, en hertz : `14074000` |
| `FREQ` ADIF (dans `POST /v1/qso`) | Mégahertz, comme en ADIF : `"14.074"` |
| `band` | Minuscules, nom de bande ADIF : `"20m"`, `"70cm"` |
| `mode`, `submode` | Mode et sous-mode ADIF : `"SSB"` + `"USB"`, `"MFSK"` + `"FT4"`, `"FT8"` |
| `date` (dans `previous`) | RFC 3339, UTC : `"2026-12-17T14:05:00Z"` |
| `QSO_DATE` / `TIME_ON` ADIF | ADIF, UTC : `"20261217"` / `"1405"` ou `"140512"` |
| `dxcc` | Numéro d'entité DXCC ADIF (`281` = Espagne) ; `0` si inconnu |
| `id` | Entier, le numéro du contact dans le journal OpsLog |

## GET /v1/version

```json
{ "app": "OpsLog", "version": "0.51.86", "api": 1, "read_only": false,
  "endpoints": ["GET /v1/version", "GET /v1/state", "GET /v1/lookup", "POST /v1/qso", "POST /v1/rig",
                 "GET /v1/qsos", "GET /v1/qso-ids", "GET /v1/profiles", "POST /v1/profile"] }
```

`endpoints` liste les requêtes auxquelles cette version répond : une appli
compagnon sait ainsi si `POST /v1/rig` existe avant de proposer l'accord au
toucher. `api` ne change que si une réponse existante change de forme ; les
nouvelles requêtes et les nouveaux champs s'ajoutent sans le changer.

## GET /v1/state

```json
{ "connected": true, "rig": "FlexRadio 6600", "freq_hz": 14074000, "split": false,
  "band": "20m", "mode": "FT8", "transmitting": false,
  "profile": "Home", "station_callsign": "F4BPO", "operator": "F4BPO", "my_grid": "JN36" }
```

- `rx_freq_hz` n'apparaît qu'en split. `freq_hz` est alors la fréquence
  d'**émission** : à journaliser en `FREQ`, et `rx_freq_hz` en `FREQ_RX`.
- `connected` vaut false quand la radio ne répond pas, et les champs radio
  (`rig`, `freq_hz`, `band`, `mode`, `submode`) sont alors absents.
- Un champ sans valeur est omis plutôt qu'envoyé vide.

## GET /v1/lookup

`/v1/lookup?call=EA1CJ&band=20m&mode=CW` (`band` et `mode` prennent ceux de la
radio par défaut) :

```json
{ "call": "EA1CJ", "band": "20m", "mode": "CW",
  "worked_count": 2,
  "previous": [ { "date": "2026-11-02T18:41:00Z", "band": "40m", "mode": "CW",
                  "freq_hz": 7012000, "rst_sent": "599", "rst_rcvd": "579" } ],
  "dxcc": 281, "country": "Spain",
  "dupe": false, "status": "new-band", "new_entity": false, "new_slot": true }
```

- `previous` donne les contacts les plus récents en premier.
- `dupe` : cet indicatif est déjà au journal sur cette bande et ce mode.
- `status` : `new`, `new-band-mode`, `new-band`, `new-mode`, `new-slot`,
  `worked`, ou vide quand l'entité n'a pas pu être déterminée.
- `status` décrit l'**entité** sur cette bande et ce mode, pas l'indicatif : un
  indicatif jamais contacté reçoit `worked` quand son pays l'est déjà sur cette
  bande et ce mode. Pour l'indicatif lui-même, lire `worked_count`.
- Sans bande ni mode (ni dans la requête ni par la radio), `dupe`, `status` et
  `new_slot` sont absents et `band` / `mode` reviennent vides. `new_entity` est
  quand même donné : savoir si le pays a déjà été contacté ne dépend ni de la
  bande ni du mode.

## POST /v1/qso

Le corps est un objet JSON de **noms de champs ADIF**. Les valeurs sont des
chaînes ou des nombres ; `true` / `false` deviennent `Y` / `N` ; `null` est
ignoré.

```json
{ "CALL": "EA1CJ", "RST_SENT": "599", "RST_RCVD": "579", "NAME": "Juanjo",
  "CLIENT_ID": "7f3c1e9a-2b4d-4c8e-9a10-5d6e7f8a9b0c" }
```

- `CALL` est obligatoire.
- `QSO_DATE` / `TIME_ON` valent maintenant (UTC) par défaut.
- Sans `FREQ` ni `BAND`, la fréquence, la bande et le mode de la radio sont
  pris ; sans radio connectée la requête est refusée.
- `MODE` prend celui de la radio par défaut. Sans `SUBMODE`, OpsLog le remplit
  quand l'ADIF en a un : `USB` ou `LSB` pour `SSB`, tel que la radio connectée l'indique.
- **Tout champ ADIF 3.1 est accepté** (`NAME`, `QTH`, `GRIDSQUARE`, `STATE`,
  `POTA_REF`, `SOTA_REF`, `IOTA`, `COMMENT`, `NOTES`, `TX_PWR`, `QSL_VIA`,
  `SRX_STRING`…). Les plus courants ont leur propre colonne ; les autres, et
  les champs non standard comme `APP_*`, sont gardés avec le contact et
  ressortent dans les exports ADIF. Un nom de champ ne contient que des
  lettres, des chiffres et `_`.

**`CLIENT_ID`** (ou un en-tête `Idempotency-Key`) nomme la requête, 128
caractères au plus ; un UUID par contact est idéal. Une requête renvoyée avec
le même identifiant n'enregistre pas une seconde fois : elle reçoit la première
réponse, avec `"replayed": true`. Un identifiant est gardé 24 heures ; un
redémarrage d'OpsLog l'oublie, et le contrôle des doublons à deux minutes
arrête alors encore un renvoi. `CLIENT_ID` n'est pas enregistré avec le contact.

Le contact suit le même chemin qu'un contact enregistré par WSJT-X : contrôle
des doublons (même indicatif, bande et mode à deux minutes près), recherche
annuaire, diplômes, et les envois que vous avez réglés.

| Code | Corps |
|---|---|
| `201` | Enregistré : `{ "id": 1234 }` |
| `202` | Le journal est injoignable ; le contact est gardé dans la boîte d'envoi hors ligne et sera enregistré à son retour : `{ "queued": true }` (pas encore d'id) |
| `400` | Champ manquant ou invalide : `{ "error": "CALL is required" }` |
| `401` | `"missing or wrong token"` |
| `403` | `"the API is read-only"`, ou `"requests from a web page are not accepted"` |
| `409` | Doublon : `{ "error": "duplicate (already in log within ±2 min)", "existing_id": 1230 }`. `existing_id` est le contact déjà au journal ; il est absent quand il n'a pas pu être retrouvé |
| `422` | Refusé par le journal : `{ "error": "…" }` |

## POST /v1/rig

Règle la radio, pour l'accord au toucher. Un seul des deux champs suffit :

```json
{ "freq_hz": 14074000, "mode": "FT8" }
```

Comme un clic sur un spot dans OpsLog : la fréquence d'abord, puis le mode, et
une antenne motorisée réglée pour suivre se déplace avec. `mode` est un mode
ADIF (`SSB`, `USB`, `CW`, `FT8`, `RTTY`…) ; OpsLog le traduit pour la radio.

| Code | Corps |
|---|---|
| `200` | Envoyé à la radio : `{ "ok": true, "freq_hz": 14074000, "mode": "FT8" }`. Lisez `GET /v1/state` pour voir le nouvel état de la radio |
| `400` | Aucun des deux champs, ou une fréquence hors limites |
| `403` | Lecture seule |
| `502` | La radio a refusé : `{ "error": "…" }` |
| `503` | Pas de radio connectée |

## GET /v1/qsos

Le journal, du plus récent au plus ancien, une page à la fois :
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

| Paramètre | |
|---|---|
| `limit` | 1 à 1000, 100 par défaut |
| `cursor` | Le `next_cursor` de la page précédente. Pas de `next_cursor` : dernière page |
| `call` | Indicatif exact |
| `band`, `mode` | Comme en ADIF |
| `from`, `to` | Dates `2026-12-17`, UTC, incluses |
| `changed_since` | RFC 3339 : seulement les contacts ajoutés ou modifiés depuis |

**Tenir une copie à jour** : envoyer le `server_time` de la dernière
synchronisation en `changed_since` et parcourir les pages. Un contact supprimé
ne laisse pas de trace : `GET /v1/qso-ids` renvoie `{ "ids": [1, 2, …] }`, tous
les numéros du journal, et un numéro que vous avez et qui n'y est plus a été
supprimé.

## GET /v1/profiles · POST /v1/profile

`GET /v1/profiles` :

```json
{ "profiles": [ { "id": 1, "name": "Home", "station_callsign": "F4BPO",
                  "operator": "F4BPO", "my_grid": "JN36", "active": true },
                { "id": 2, "name": "Portable", "station_callsign": "F4BPO/P", "active": false } ] }
```

`POST /v1/profile` avec `{ "profile": "Portable" }` (le nom, casse libre) ou
`{ "id": 2 }` change de profil, exactement comme dans OpsLog : le journal, le
lien radio et les réglages suivent. La réponse est le profil désormais actif.
`404` pour un profil inconnu, `403` en lecture seule.

## Exemple

```
curl -H "Authorization: Bearer <jeton>" http://127.0.0.1:8075/v1/state
curl -H "Authorization: Bearer <jeton>" -H "Content-Type: application/json" -d "{\"CALL\":\"EA1CJ\",\"RST_SENT\":\"59\",\"RST_RCVD\":\"59\"}" http://127.0.0.1:8075/v1/qso
curl -H "Authorization: Bearer <jeton>" -H "Content-Type: application/json" -d "{\"freq_hz\":14074000,\"mode\":\"FT8\"}" http://127.0.0.1:8075/v1/rig
```
