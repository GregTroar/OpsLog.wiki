# QSO récents et filtres

> 🇬🇧 [Recent QSOs and Filters](Recent-QSOs-and-Filters)

## La grille des QSO récents

La table principale du journal. Double-clique une ligne pour l'éditer ;
**clic droit** pour tout le reste (voir [Le menu du clic droit](#le-menu-du-clic-droit)
plus bas). Les colonnes sont configurables — clique **Colonnes** pour choisir
celles qui sont visibles ; largeurs, ordre et colonnes masquées sont enregistrés
(par profil), avec une disposition distincte pour le volet plus étroit de
l'onglet principal.

- Le nombre de lignes sélectionnées est toujours visible en haut, et un bouton
  **Tout sélectionner / Tout désélectionner** prend toutes les lignes affichées.
- Les colonnes de statut QSL et d'envoi sont colorées : **Y** en vert, **N** en
  rouge, **R** en bleu, **V** (vérifié) en vert — un contact LoTW marqué *V*
  compte comme confirmé partout, comme un *Y*.
- Une colonne **Distance (km)** (aussi dans « déjà contacté ») est calculée
  depuis la paire de locators du QSO lui-même.
- Une colonne **Indicatif du propriétaire** affiche l'ADIF `OWNER_CALLSIGN`
  (masquée tant que tu ne la choisis pas dans **Colonnes**).
- **Réglages → Général → Affichage fréquence** montre les fréquences
  journalisées au hertz, **Hz (14.025.350)**, ou au kHz, **kHz (14.025)**, ici et
  dans « déjà contacté ». Seul l'affichage change : le journal garde la fréquence
  au hertz dans les deux cas.
- Il n'y a **pas de filtres par en-tête de colonne** — ils ne cherchaient que
  dans les lignes affichées, ce qui faisait paraître absent un QSO plus ancien
  dans le log. Utilise le filtre avancé, qui interroge tout le journal.

Un QSO enregistré depuis **WSJT-X, MSHV, JTDX ou un net** apparaît ici
immédiatement, pas quand son envoi automatique finit par partir. Ça compte si tu
utilises un envoi *différé* pour te laisser le temps de corriger un contact
avant qu'il ne sorte.

### Colonnes de diplômes

Chaque diplôme défini peut afficher une colonne avec la référence pour laquelle
le QSO compte. Ces colonnes sont **masquées par défaut** et s'activent depuis le
sélecteur de colonnes.

---

## Le menu du clic droit

Sélectionne une ou plusieurs lignes, clic droit, et le menu agit sur **toute la
sélection**. Un clic droit sur une ligne non sélectionnée la sélectionne
d'abord, donc un clic droit unique sur un QSO fait toujours ce qu'il annonce.

| Entrée | Effet |
|---|---|
| **Corriger pays et zones depuis cty.dat** | Recalcule DXCC, continent, zones CQ et ITU depuis la base de préfixes. À utiliser après une mise à jour de cty.dat, ou sur des QSO importés sans zones. |
| **Mettre à jour depuis les bases d'indicatifs** | Réinterroge QRZ.com / HamQTH pour chaque QSO. Un aller-retour réseau chacun — une barre de progression apparaît. |
| **Mettre à jour depuis ClubLog (exceptions)** | Applique la liste d'exceptions de Club Log : les indicatifs dont l'entité réelle n'est pas celle que dit le préfixe. |
| **Mettre à jour le comté US depuis la base ULS** | Recalcule le comté des contacts US et **remplace** la valeur enregistrée. N'apparaît qu'une fois la base des comtés téléchargée — voir [Diplômes](Awards-fr). |
| **Envoyer la QSL OpsLog par e-mail** | Rend la carte du [créateur de cartes QSL](QSL-Card-Designer-fr) pour ce QSO et l'envoie. |
| **Modifier un champ en masse…** | Un champ, une valeur, sur chaque QSO sélectionné. Laisser la valeur **vide efface** le champ. |
| **Exporter la sélection en ADIF / Cabrillo** | Uniquement les lignes que tu as choisies. |
| **Exporter la sélection — choisir les champs…** | Pareil, mais tu choisis les champs ADIF qui vont dans le fichier. |
| **Exporter la vue filtrée en ADIF / Cabrillo** | **Tous les QSO que le filtre courant retient** — pas seulement les lignes à l'écran, et sans limite de lignes. |
| **Envoyer vers QRZ / Club Log / HRDLog / eQSL / LoTW** | Envoie la sélection maintenant, quel que soit le mode d'envoi automatique. |
| **Supprimer…** | Avec une confirmation qui annonce le nombre. |

> **Exporter une recherche filtrée, ce sont deux entrées différentes.**
> *Exporter la sélection* prend les lignes que tu as surlignées. *Exporter la vue
> filtrée* prend tout le résultat du filtre, y compris les QSO sortis du bas de
> l'écran. Quand tu viens de construire un filtre et que tu veux le tout, c'est
> la seconde.

---

## Le constructeur de filtres avancé

Clique le bouton de filtre pour ouvrir le **constructeur de filtres de QSO** (à
la façon de Log4OM).

- Ajoute une ou plusieurs **conditions** : *champ · opérateur · valeur*.
- Opérateurs : égal, différent, contient, commence/finit par, supérieur/inférieur
  (ou égal), est vide, n'est pas vide.
- Les champs incluent chaque **statut et date** de confirmation (envoyé / reçu,
  avant / après) pour la QSL papier, LoTW, eQSL, Club Log, HRDLog et QRZ.com.
  Les noms de champs restent en anglais — ce sont les noms ADIF, un vocabulaire
  normalisé.
- Combine les conditions par **TOUTES (ET)** ou **AU MOINS UNE (OU)**.
- Enregistre des **présélections** nommées (elles voyagent avec le dossier
  `data/`).

Un filtre montre **tous** les résultats — la limite de lignes à l'écran ne
s'applique qu'au journal non filtré (plafond de sécurité à 10 000).

### Exemples travaillés

Chacun de ceux-ci est l'affaire de quelques clics. L'intérêt de la dernière
ligne, c'est ce que tu fais ensuite du résultat.

**1. Tout ce qui est travaillé en 20 m en FT8 et toujours non confirmé sur LoTW**

| Combinaison | Champ | Opérateur | Valeur |
|---|---|---|---|
| TOUTES | `band` | égal | `20m` |
| | `mode` | égal | `FT8` |
| | `lotw_qsl_rcvd` | est vide | |

→ clic droit → **Exporter la vue filtrée en ADIF**, et tu as le fichier à
renvoyer ou à confronter à LoTW.

**2. Cartes papier envoyées mais jamais répondues, de plus d'un an**

| Combinaison | Champ | Opérateur | Valeur |
|---|---|---|---|
| TOUTES | `qsl_sent` | égal | `Y` |
| | `qsl_rcvd` | est vide | |
| | `qso_date` | inférieur à | `20250816` |

→ tout sélectionner → **Modifier un champ en masse** pour les marquer en
relance bureau, ou les exporter pour une liste de suivi.

**3. Tous les contacts avec une entité, toutes bandes, sur une période**

| Combinaison | Champ | Opérateur | Valeur |
|---|---|---|---|
| TOUTES | `dxcc` | égal | `291` |
| | `qso_date` | supérieur ou égal | `20260101` |
| | `qso_date` | inférieur ou égal | `20261231` |

→ c'est la forme d'une demande de diplôme. Enregistre-la en **présélection** :
l'an prochain, ce sera un clic et un changement de date.

**4. Tout ce qui pourrait être un doublon de la soirée**

| Combinaison | Champ | Opérateur | Valeur |
|---|---|---|---|
| TOUTES | `call` | contient | `DL` |
| | `band` | égal | `40m` |
| AU MOINS UNE | `qsl_sent` | égal | `Y` |
| | `lotw_qsl_sent` | égal | `Y` |

Remarque le mélange : le bloc **TOUTES** restreint aux contacts qui
t'intéressent, le bloc **AU MOINS UNE** accepte un QSO confirmé par l'une ou
l'autre voie.

**5. Contacts US sans comté enregistré**

| Combinaison | Champ | Opérateur | Valeur |
|---|---|---|---|
| TOUTES | `dxcc` | égal | `291` |
| | `cnty` | est vide | |

→ tout sélectionner → clic droit → **Mettre à jour le comté US depuis la base
ULS**.

### Astuces

- **Les dates sont des dates ADIF** : `AAAAMMJJ`, sans séparateurs. `20260816`,
  pas `16/08/2026`.
- **`est vide` n'est pas la même chose que `égal N`.** Une QSL jamais envoyée est
  vide ; une explicitement marquée *non envoyée* contient `N`. Les filtres sur
  les confirmations veulent généralement *est vide*.
- Pour trouver le nom d'un champ, affiche sa colonne dans la grille : le
  sélecteur de colonnes et le constructeur de filtres utilisent les mêmes noms
  ADIF.
- Une présélection enregistre les conditions, pas les résultats — elle est
  rejouée sur le log tel qu'il est aujourd'hui.

---

## La matrice « déjà contacté »

Pendant que tu tapes un indicatif, la grille « déjà contacté » montre les
contacts précédents avec cette **entité**, rangés par créneau bande/mode, pour
que tu voies instantanément ce qui est nouveau (nouveau DXCC / nouvelle bande /
nouveau créneau) par rapport à ce qui est déjà travaillé. Son menu contextuel
offre les mêmes modifications en masse et exports que la grille principale.

## Chercher par indicatif

Un mot simple correspond au **début** d'un indicatif : `4S` trouve 4S7AB.

| Motif | Correspond à |
|---|---|
| `4S` | commence par 4S |
| `*4S` | finit par 4S |
| `*4S*` | contient 4S n'importe où |
| `F?BPO` | F4BPO — `?` est exactement un caractère |

`*` remplace n'importe quelle suite de caractères, `?` exactement un.

Le **calendrier** à côté de la case de recherche affiche les QSO d'un jour
(UTC), seul ou avec un indicatif. **Effacer** remet les deux à zéro.
