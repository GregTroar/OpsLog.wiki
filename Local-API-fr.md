# API locale

Une petite API HTTP pour un programme compagnon qui tourne **sur le même PC**
qu'OpsLog : il peut lire la radio, chercher un indicatif dans le journal et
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
- **Lecture seule** refuse l'enregistrement : seuls la version, l'état et les
  recherches répondent.

## Les requêtes

Le jeton va dans un en-tête, au choix :

```
Authorization: Bearer <jeton>
X-OpsLog-Token: <jeton>
```

Les requêtes qui portent un en-tête `Origin` (une page web) sont refusées. Les
réponses sont en JSON ; une erreur est `{ "error": "…" }`.

| Requête | Réponse |
|---|---|
| `GET /v1/version` | `{ "app", "version", "api": 1, "read_only", "endpoints" }` |
| `GET /v1/state` | La radio et la station : `connected`, `freq_hz`, `rx_freq_hz` (en split seulement), `split`, `band`, `mode`, `submode`, `transmitting`, `profile`, `station_callsign`, `operator`, `my_grid`. `connected` vaut false quand la radio ne répond pas, et les champs radio sont alors absents. |
| `GET /v1/lookup?call=EA1CJ&band=20m&mode=CW` | `worked_count`, `previous` (les contacts les plus récents : `date`, `band`, `mode`, `submode`, `freq_hz`, `rst_sent`, `rst_rcvd`), `dxcc`, `country`, `dupe` (cette bande et ce mode déjà au journal), `status` (`new`, `new-band-mode`, `new-band`, `new-mode`, `new-slot`, `worked`, ou vide quand l'entité est inconnue), `new_entity`, `new_slot`. `band` et `mode` prennent ceux de la radio par défaut. |
| `POST /v1/qso` | Enregistre un contact. Voir plus bas. |

## Enregistrer un contact

Le corps est un objet JSON de **noms de champs ADIF** :

```json
{ "CALL": "EA1CJ", "RST_SENT": "599", "RST_RCVD": "579", "NAME": "Juanjo" }
```

- `CALL` est obligatoire.
- `QSO_DATE` / `TIME_ON` valent maintenant (UTC) par défaut.
- Sans `FREQ` ni `BAND`, la fréquence, la bande et le mode de la radio sont
  pris ; sans radio connectée la requête est refusée.
- `MODE` prend celui de la radio par défaut.

Le contact suit le même chemin qu'un contact enregistré par WSJT-X : contrôle
des doublons (même indicatif, bande et mode à deux minutes près), recherche
annuaire, diplômes, et les envois que vous avez réglés.

| Code | Sens |
|---|---|
| `201` | Enregistré : `{ "id": 1234 }` |
| `202` | Le journal est injoignable ; le contact est gardé dans la boîte d'envoi hors ligne et sera enregistré à son retour : `{ "queued": true }` |
| `400` | Champ manquant ou invalide |
| `401` | Jeton absent ou faux |
| `403` | Lecture seule, ou requête d'une page web |
| `409` | Doublon |
| `422` | Refusé par le journal |

## Exemple

```
curl -H "Authorization: Bearer <jeton>" http://127.0.0.1:8075/v1/state
curl -H "Authorization: Bearer <jeton>" -d "{\"CALL\":\"EA1CJ\",\"RST_SENT\":\"59\",\"RST_RCVD\":\"59\"}" http://127.0.0.1:8075/v1/qso
```
