# Diplômes

> 🇬🇧 [Awards](Awards)

OpsLog a un moteur de diplômes souple. Les **définitions** de diplômes et les
listes de références sont partagées **globalement** entre les profils.

## Diplômes intégrés

DXCC, WAS / WAZ / WAC, WPX, IOTA / POTA / SOTA / WWFF, **DDFM** (départements
français), **DLD** (DOK du DARC), **H26** (les 26 cantons suisses), les comtés
américains (USA-CA), l'**EADX100** et le **TPEA** (URE, Espagne) avec leurs
versions 5 bandes, satellite et VHF-UHF (réalisés par EA1CJ, merci à lui), et d'autres — suivis en **contacté / confirmé / validé**
par bande et par mode.

Le panneau des diplômes a un **filtre de mode** (Tous / CW / Phonie /
Numérique) qui s'applique à tout le diplôme — bandes, décomptes, confirmations
et les contacts derrière une case — et se cumule avec le filtre
contacté/confirmé, si bien que « contacté en CW mais pas confirmé en CW » est un
seul clic. Les listes de références se trient par référence ou par description.

## La matrice des états US

Le WAS se travaille état par état **et bande par bande**, et un total n'aide pas
dans les secondes où tu décides d'appeler ou non. Saisis un indicatif américain
et un sixième onglet apparaît à côté de *Stats / Info / Awards*, **portant le
nom de l'état** (NJ, KS…). Il affiche la même matrice bande × mode que celle des
entités — pour l'état de cette station.

Les couleurs parlent de l'état : contacté, confirmé. La pastille parle toujours
de l'indicatif : tu vois d'un coup si le créneau comble un trou WAS et si cette
station-là y serait un doublon.

L'Alaska et Hawaï sont inclus : ce sont des entités DXCC distinctes, et les deux
comptent pour le WAS.

L'onglet n'est proposé que si la station a un état, et il est placé **en
dernier** : son apparition ne déplace jamais les cinq onglets que ton œil et tes
touches de fonction connaissent déjà. **F6** y va tant qu'il est là.

*Réglages → Général → Ouvrir l'onglet États US sur un indicatif américain* le
sélectionne tout seul. **Désactivé** par défaut, et il suit l'ÉTAT, pas
les frappes : un annuaire qui renvoie le même état ne ramènera pas l'onglet
pendant que tu lis autre chose.

## Variantes — DXCC, 5BDXCC, DXCC CW…

Le DXCC n'est pas un diplôme, mais une famille. L'ARRL délivre un DXCC Mixte,
un DXCC CW, un DXCC Phonie, un DXCC Numérique, le 5-Band DXCC et un DXCC par
bande — et une carte créditée à l'un d'eux ne compte que pour celui-là.

Le panneau garde donc **un seul DXCC**, avec une liste de **variantes** à côté.
Choisis *CW* et toute la page — bandes, décomptes, matrice, contacts derrière
une case — est recalculée sur les seuls contacts CW. Choisis **5-Band DXCC** et
seules les bandes 80, 40, 20, 15 et 10 m s'affichent, celles dont le diplôme
est fait.

Les boutons de mode disparaissent tant qu'une variante est choisie : la
variante dit déjà quels modes comptent, et un *DXCC CW* filtré sur Phonie n'a
aucun sens.

Une variante fait partie du JSON du diplôme : un diplôme à toi peut en avoir
aussi — une liste `variants`, chacune nommant les bandes, modes ou émission
qu'elle retient.

### Les variantes dans le JSON

Chaque entrée de `variants` est une vue. Toutes les clés sont facultatives sauf `code`.

| Clé | Ce qu'elle fait |
|---|---|
| `code` | L'identifiant de la vue, affiché dans le sélecteur (`CW`, `20M`, `5BEADX100`…). Comparé sans tenir compte de la casse. |
| `name` | Le libellé affiché à la place du code. |
| `bands` | Seules ces bandes comptent (`["40m","20m"]`). |
| `emission` | Seules ces classes de mode comptent : `CW`, `PHONE`, `DIGITAL`. |
| `modes` | Seuls ces modes ADIF comptent (`["FT8","RTTY"]`). |
| `prop_mode` | Seuls ces modes de propagation ADIF comptent (`SAT`, `EME`, `MS`…), comparés au PROP_MODE du QSO sans tenir compte de la casse. Un QSO sans PROP_MODE mais avec un nom de satellite compte comme `SAT`. |
| `confirm` | Remplace les sources de confirmation du diplôme pour cette vue : `lotw`, `qsl`, `eqsl`, `qrzcom`, `hamlog`, `custom`. |
| `count_band_slots` | Compte référence × bande au lieu des références : la même référence sur 20 et 40 m compte deux fois. |
| `count_mode_slots` | La même chose sur les trois classes de mode (CW, Phone, Digital). |
| `threshold` | Utilisé seulement avec un comptage par cases : le nombre de références voulues sur CHAQUE bande (ou classe de mode). |
| `threshold_bands` | Les bandes auxquelles `threshold` s'applique. Vide = les bandes de la vue. |
| `grant_code` | Le ou les codes de crédit ADIF qui marquent un QSO soumis (S) ou accordé (G) pour cette vue, séparés par des virgules (`DXCC_BAND,DXCC_20M`). |
| `count_by` | L'unité de compte : `["band"]`, `["mode"]` ou les deux. Absente, la vue hérite de celle du diplôme. Remplace les deux clés `count_*_slots`, qui restent lues. |
| `where` | Des conditions AJOUTÉES à celles du diplôme (voir plus bas). |
| `scope_rules` | Des exceptions de dates AJOUTÉES après celles du diplôme. |
| `goal` | Remplace l'objectif du diplôme pour cette vue. |
| `station` | Remplace la règle de station du diplôme pour cette vue. |
| `valid_from` / `valid_to` | Restreignent la fenêtre du diplôme : le début le plus tardif et la fin la plus précoce gagnent. |

Une variante ne peut que **restreindre** le diplôme : `bands`, `emission`, `modes`
et `prop_mode` sont croisés avec les listes du diplôme, jamais ajoutés.

**`threshold`** fixe la barre d'une vue comptée en cases : le 5BDXCC, c'est
`count_band_slots: true`, `threshold: 100` et les cinq bandes dans
`threshold_bands` : cent sur CHAQUE bande, pas cinq cents au total. Les niveaux
comme « 35 sur 52 » s'écrivent dans un `goal` (plus bas).

**Les dates.** `valid_from` / `valid_to` existent sur le diplôme (les QSO hors de
la fenêtre ne comptent pas), sur chaque référence (elle n'existait pas avant ou
après cette date : une entité DXCC supprimée, c'est son `valid_to`), sur une
variante (qui restreint celle du diplôme) et dans `scope_rules` (une fenêtre
pour certains contacts ou certaines références seulement). Toujours écrites
`AAAA-MM-JJ`.

### Les règles dans le JSON

Tout ce qu'écrivent les onglets Règles, Objectif et Vues est du JSON ordinaire
sur le diplôme, donc un fichier de diplôme peut le porter. Un export est écrit
en `"version": 2`.

```json
"where": [
  { "field": "prop_mode", "op": "ne", "value": "RPT" },
  { "any_of": [
      { "field": "my_state", "op": "eq", "value": "NY" },
      { "field": "my_state", "op": "eq", "value": "NJ" } ] }
],
"scope_rules": [
  { "when": [{ "field": "band", "op": "eq", "value": "6m" }], "valid_from": "1992-07-10" },
  { "when": [{ "field": "band", "op": "eq", "value": "6m" }], "refs": ["AV","SO"], "valid_from": "2007-11-24" }
],
"station": { "same": "my_dxcc" },
"count_by": ["band"],
"goal": {
  "basis": "confirmed",
  "levels": [ { "name": "Medalla", "threshold": 35 }, { "name": "Placa", "threshold": 0 } ],
  "steps":  [ { "from": 100, "every": 25, "to": 300 } ],
  "require": [
    { "label": "EA, EA6, EA8, EA9", "refs": ["EA","EA6","EA8","EA9"] },
    { "min": 100, "each_band": ["80m","40m","20m","15m","10m"] }
  ]
}
```

| Clé | Valeurs |
|---|---|
| `op` | `eq`, `ne`, `in`, `not_in`, `empty`, `not_empty`, `matches`, `not_matches`. `value` est une chaîne ou une liste. `any_of` contient des conditions dont une seule doit être vraie. |
| `station.same` | `my_dxcc`, `my_state`, `my_cnty`, `station_callsign`. `station.radius_mi` est la règle de distance. |
| `goal.basis` | Ce qui compte pour l'objectif : `worked`, `confirmed` (par défaut), `validated`, `granted`. Absent de l'éditeur : JSON seulement. |
| `require[]` | `refs`, `min`, `group`, `min_modes`, `min_bands`, `each_band`, `each_mode`, `each_group`, `label` — voir *Onglet 5 — Objectif*. |
| `goal.min_bands` | Une référence ne compte dans l'en-tête, le badge et les niveaux qu'une fois tenue sur ce nombre de bandes. 5BEADX100 : `"min_bands": 5` avec des niveaux à 100, 125… Diplômes comptés par référence seulement. |

Sur une **référence**, trois clés s'ajoutent au code et au nom : `matchers`
(une liste de `{ "field", "match_by": "pattern" | "callparts" | "list",
"pattern", "list" }`), `replaces` (une liste de codes) et `required` (`true`).

### Toutes les clés, en une table

Un fichier d'export est `{ "version": 2, "awards": [ { "def": {…}, "references": [ … ] } ] }`.

**`def` — le diplôme**

| Clé | Type | Sens |
|---|---|---|
| `code`, `name`, `description`, `url`, `ref_url` | texte | Identité. `code` est unique. |
| `valid` | booléen | Le diplôme est en service. |
| `valid_from`, `valid_to` | `AAAA-MM-JJ` | Les contacts hors de la fenêtre ne comptent pas. |
| `annual_reset` | booléen | Le diplôme repart chaque année (choix de la période). |
| `type` | `QSOFIELDS` (défaut), `DXCC`, `REFERENCE`, `GRID` | D'où vient la référence. |
| `field` | champ du QSO | Le champ lu : `dxcc`, `state`, `cnty`, `region`, `iota`, `pota_ref`, `sig_info`, `qth`, `note`, `callsign`, `grid`, `cqz`, `ituz`, `cont`, `prefix`… tout champ ADIF, promu ou non. |
| `match_by` | `code` (défaut), `description`, `pattern`, `refpattern`, `callparts` | Comment le champ est comparé à la liste : le code, le nom de la référence, le `pattern` du diplôme, le `pattern` propre à chaque référence seulement, ou un morceau de l'indicatif. |
| `exact_match` | booléen | Le champ entier doit valoir le code ; sinon le code peut se trouver dedans. |
| `pattern` | regex | Expression régulière du diplôme ; le groupe 1 est la référence. |
| `leading_str`, `trailing_str`, `prefix` | texte | Retirés avant la comparaison / ajouté devant ce qui a été trouvé. |
| `or_rules` | liste | Règles de repli essayées dans l'ordre quand la principale ne trouve rien : `{ field, match_by, pattern, exact_match, prefix }`. |
| `dynamic` | booléen | Pas de liste fixe : toute valeur trouvée compte (POTA, SOTA…). |
| `dxcc_filter` | liste de numéros | Seulement les contacts de ces entités. |
| `valid_bands` | liste | Seulement ces bandes : `"160m"`, `"20m"`, `"2m"`, `"70cm"`… |
| `emission` | liste | `CW`, `PHONE`, `DIGITAL`. |
| `prop_mode` | liste | Modes de propagation ADIF (`SAT`, `EME`…). |
| `confirm` | liste | Ce qui rend un contact Confirmé : `lotw`, `qsl`, `eqsl`, `qrzcom`, `hamlog`, `custom`. |
| `validate` | liste | Ce qui le rend Validé : les mêmes sources plus `credit` (CREDIT_GRANTED porte un des `grant_codes`). Une seule suffit : `["credit","lotw"]` veut dire l'un ou l'autre. |
| `grant_codes` | texte | Codes de crédit ADIF, séparés par des virgules, lus pour Soumis et Accordé. |
| `include_deleted` | booléen | Diplômes d'entités : compter les entités supprimées. |
| `count_by` | `["band"]`, `["mode"]`, les deux | Unité de compte ; absent = une par référence. |
| `where` | conditions | Toutes doivent être vraies (voir `op` plus haut). |
| `scope_rules` | liste | Exceptions de dates, voir plus bas. |
| `station` | `{ same, radius_mi }` | D'où les contacts ont été faits, voir plus bas. |
| `goal` | objet | Ce qui fait gagner le diplôme, voir plus haut. |
| `variants` | liste | Vues, voir *Les variantes dans le JSON*. |
| `ref_display` | `ref`, `name`, `both` | Ce qu'affiche la colonne du diplôme dans la grille des QSO. |

**`references[]` — la liste**

| Clé | Type | Sens |
|---|---|---|
| `code`, `name` | texte | La référence et sa description. |
| `dxcc` / `dxcc_list` | numéro / liste | L'entité (ou les entités) de la référence ; un contact d'une autre entité ne la prend pas. Donne aussi la colonne Préfixe. |
| `group`, `subgrp` | texte | Regroupement libre, lu par `require.group` et `each_group`. |
| `pattern` | regex | L'expression régulière propre à la référence. `^(OU\|OR)$` accepte deux graphies d'une province. |
| `valid` | booléen | `false` retire la référence de la liste. |
| `valid_from`, `valid_to` | `AAAA-MM-JJ` | La référence n'a existé qu'alors (le `valid_to` d'une entité supprimée). |
| `matchers`, `replaces`, `required` | | Voir plus haut. |

**Points fins**

- `matches` / `not_matches` prennent une **expression régulière**, pas une sous-chaîne. Elle est insensible à la casse et non ancrée : `"/MM"` trouve le suffixe n'importe où dans l'indicatif ; écrire `"/MM$"` pour la fin seulement.
- `scope_rules` : pour chaque contact, la règle **la plus précise** qui s'applique **remplace** les dates du diplôme, dans les deux sens. Ce n'est pas une restriction en plus. Une règle qui nomme des `refs` l'emporte sur une qui n'en nomme pas, puis celle qui a le plus de conditions, puis la dernière. `"exclude": true` fait que les contacts qu'elle nomme ne comptent jamais. La fenêtre propre à la référence s'applique toujours par-dessus.
- `station.same` découpe le journal selon ce champ (`my_dxcc`, `my_state`, `my_cnty`, `station_callsign`) et calcule le diplôme pour **une** valeur. Par défaut c'est celle que portent le plus de contacts, et on peut la changer au-dessus de la table. Les contacts où le champ est **vide** sont rattachés à la valeur en vigueur, et le panneau dit combien. Ceux qui ont **une autre** valeur sont écartés, et comptés aussi.
- `station.radius_mi` est une distance depuis votre locator, appliquée en plus de `same` : les deux doivent être vraies.

**Les boutons de mode** (Tous / CW / Phone / Digital) disparaissent quand une
variante est choisie, volontairement : la variante dit déjà quels modes comptent.

Au lieu d'écrire les vues habituelles à la main, un diplôme peut les déclarer en
un seul bloc `endorsements`, et OpsLog les construit :

```json
"endorsements": {
  "prefix": "DXCC",
  "modes": true,
  "bands": ["160m","80m","40m","30m","20m","17m","15m","12m","10m","6m"],
  "band_slot_codes": true,
  "five_band": { "bands": ["80m","40m","20m","15m","10m"], "threshold": 100 },
  "satellite": true
}
```

`prefix` donne les codes de crédit (`DXCC_MODE`, `DXCC_BAND`…), `modes` les vues
CW, Phone et Digital, `bands` une vue par bande, `five_band` la vue 5 bandes,
`triple_play` les trois modes comptés en cases, `satellite` la vue SAT.

## W, C, V — et S, G

Chaque case de la matrice porte une lettre :

| | |
|---|---|
| **W** | contacté |
| **C** | confirmé (une QSL, eQSL, une carte) |
| **V** | validé — LoTW, ou ce que le diplôme reconnaît comme preuve |
| **S** | soumis pour crédit |
| **G** | crédit accordé |

**S** et **G** viennent des champs ADIF `CREDIT_SUBMITTED` et `CREDIT_GRANTED`
du QSO, comparés aux codes que la variante déclare (`DXCC_BAND`,
`DXCC_MODE`…). La lecture accepte toutes les orthographes en circulation — un
émetteur écrit `DXCC_CW` là où la norme dit `DXCC_MODE` — mais ce qu'OpsLog
ÉCRIT est le code de l'énumération ADIF, puisque ce champ est relu par les
émetteurs eux-mêmes. Ils sont le bout du chemin et passent devant le reste : un
créneau envoyé à l'ARRL est plus avancé qu'une concordance LoTW — c'est la
vraie question posée à cette matrice, *qu'est-ce qui est encore en vol*.

**Mettre à jour les crédits**, dans le QSL Manager avec LoTW sélectionné,
demande à LoTW quelles confirmations il a appliquées à un diplôme et les
reporte sur tes contacts. Tu peux aussi poser les champs à la main, sur un QSO
ou sur une sélection, depuis la grille des QSO récents.

Les deux sont **fusionnés, jamais remplacés** : un crédit que tu as saisi pour
une carte papier envoyée à l'ARRL survit à tous les téléchargements, et ceux de
LoTW viennent s'ajouter à côté.

Une case affiche **G** grâce à UN des contacts qu'elle contient. Clique dessus :
la colonne **Crédit** dit lequel — **G** crédité, **S** soumis, **M** apparié par
l'émetteur mais pas encore demandé.

### Déclarer une demande

Une demande est faite de contacts, elle part donc d'où sont les contacts :
sélectionne-les dans le journal, clic droit, **Déclarer n soumis pour un
diplôme**, choisis le diplôme. Les cases passent à **S** ; quand le crédit est
accordé, le téléchargement suivant fait passer les mêmes contacts à **G** sans
rien avoir à lui dire.

**Toutes les vues que le contact alimente partent avec lui.** Un contact 20 m CW
déclaré pour le DXCC gagne le crédit mixte, celui du CW et celui du 20 m —
l'émetteur le crédite à chaque catégorie où il est recevable, et celui qui a
choisi « DXCC » n'a pas décidé d'abandonner ses crédits de bande et de mode. La
réponse est calculée contact par contact, puisqu'une même demande contient une
carte 20 m CW et une carte 40 m SSB.

**La liste est bâtie depuis ta sélection**, pas depuis le catalogue : un diplôme
n'apparaît que s'il compterait vraiment un de ces contacts, et dit combien. Ceux
qui ne délivrent aucun crédit ADIF n'apparaissent jamais — POTA, SOTA et la
plupart des diplômes nationaux n'en délivrent pas — et si tu suis une liste de
diplômes, c'est elle qui est proposée.

### Le panneau Règles

Chaque page de diplôme porte une ligne **Règles**, repliée. Elle dit ce que
CETTE vue a lu : ce qui vaut C et ce qui vaut V, le champ qu'une confirmation
personnalisée lit, les codes de crédit, les bandes, les modes, et la règle de
station unique quand il y en a une — *50 miles autour de JN36 — 0 contact
écarté*, le zéro compris.

C'est la réponse à « pourquoi ce chiffre » : la règle est dite qu'elle ait changé
quelque chose ou non, parce qu'une règle qu'on ne mentionne que lorsqu'elle mord
est une règle qu'on découvre le jour où un compteur baisse.

### Importer les crédits — un diplôme qui répond ailleurs

LoTW répond pour les diplômes de l'ARRL et pour rien d'autre. La réponse de
l'IOTA est sur le site du RSGB, dans *My IOTA*, et elle revient en CSV : une
ligne par île, qui nomme le contact qui l'a gagnée.

**Importer les crédits**, sur la page du diplôme, lit ce fichier. Chaque ligne
est appariée à son contact par indicatif, heure, bande et mode, et le contact
reçoit ce que l'émetteur en a dit :

| Le fichier dit | OpsLog écrit | La matrice montre |
|---|---|---|
| Accepted / Credited | `CREDIT_GRANTED` | **G** |
| Active / Pending | `APP_OPSLOG_IOTA_MATCHED` | **C** — l'émetteur l'a apparié, tu ne l'as pas encore demandé |

La référence elle-même est remplie quand le contact n'en a pas — le fichier la
donne — et jamais remplacée quand il en a une.

**Une ligne dont le contact n'est pas dans ton journal est listée, jamais
créée.** Cette liste vaut la lecture : c'est là que ton journal et l'émetteur
ne sont pas d'accord sur un indicatif, une heure ou une bande.

Les en-têtes sont lus souplement (*Ref. No.*, *Reference*, *IOTA* ; *Callsign*,
*Call* ; *UTC*, *Date*), donc l'export d'un autre programme passe pareil.

### La carte

Un diplôme dont les références sont les subdivisions d'un pays se lit aussi en
carte : les cinquante États américains (WAS), les quatre-vingt-seize
départements français (DDFM). Elle répond à la question que le tableau ne
traite pas — OÙ sont les trous. Trois départements qui manquent en Bretagne et
trois dispersés dans les Alpes font le même chiffre dans un tableau et deux
soirées de trafic complètement différentes.

Elle est proposée d'après les références, pas d'après le nom du diplôme : ton
propre diplôme sur le même ensemble y a droit aussi. Le sélecteur de bande ou
de mode qui la surmonte est celui de la grille, les deux ne peuvent donc pas
compter deux choses différentes, et un clic sur une forme ouvre les contacts
qu'elle contient.

Géométrie française : IGN ADMIN EXPRESS via france-geojson, Licence Ouverte
(Etalab).

## Une période : cette année, l'année dernière, ou deux dates

À côté du filtre de mode, il y a une **période** : **Tout**, **Cette année**,
**Année dernière**, ou **Période** avec deux dates à toi. Elle répond à la
question qu'un total à vie ne peut pas traiter — *combien d'entités ai-je
contactées, et confirmées, dans cette fenêtre* — et pour n'importe quel
diplôme, pas seulement les annuels.

Ce n'est pas un filtre sur les lignes. Le diplôme est **recalculé sur cette
période** : les compteurs, la matrice des bandes, la liste des références, les
pastilles par bande et les contacts derrière chaque case décrivent tous le même
ensemble de contacts. Un compteur 2026 au-dessus d'une matrice couvrant vingt
ans serait pire que pas de filtre du tout.

Les dates sont **incluses aux deux bouts** et en **UTC** — le jour dont le QSO
porte la date. Un contact à 23 h 30 locales le 31 décembre peut très bien être
un contact du 1er janvier, et il est compté comme tel.

Chaque case d'une période personnalisée peut rester vide : un *du* sans *au*,
c'est « tout depuis la création du club ». Saisies à l'envers, elles sont
échangées plutôt que de te rendre un diplôme vide.

## Le CQ DX Marathon

Le [CQ DX Marathon](https://dxmarathon.com/) court du **1er janvier 00:00 UTC
au 31 décembre 23:59 UTC** et redémarre chaque année. Un point par **entité
DXCC** contactée plus un point par **zone CQ**, chacune comptant une seule fois
quelle que soit la bande et quel que soit le mode, et **aucune QSL n'est
exigée**.

**Ce n'est pas un diplôme à part ici, c'est une période.** Lis DXCC sur
*Cette année* et c'est ton score d'entités ; lis WAZ sur *Cette année* et c'est
ton score de zones ; le total est la somme des deux. Le diplôme porte une
pastille **DX MARATHON** tant que la période est sur l'année en cours, pour
qu'on voie à quelle question on répond.

OpsLog a bien livré deux diplômes pour ça, DXMAR et DXMARZ. C'étaient DXCC et
WAZ avec un drapeau, rien de plus ; ils ont disparu, et leurs lignes dans ta
liste avec eux.

### L'interrupteur

**Réglages → Diplômes → DX Marathon.** Activé, c'est **toute l'application**
qui juge « nouveau » sur l'année en cours :

- la pastille d'entité et la matrice bande/mode dans la saisie — un pays au
  journal depuis 2019 et plus contacté depuis apparaît comme un **nouveau** ;
- les couleurs du cluster, selon la même règle ;
- une pastille **MARATHON** dit pourquoi le verdict a changé.

Désactivé par défaut, parce que pour tous les autres le DXCC est un compte à
vie et l'a toujours été. Les décomptes par indicatif ne sont jamais fenêtrés :
*je l'ai déjà travaillé* reste vrai quoi que tu chasses.

> Les quatre classes du Marathon — Unlimited, Limited, Formula 100W, Formula
> Unlimited — diffèrent par la puissance et les antennes, pas par ce qui
> compte. OpsLog compte ; la classe dans laquelle tu t'inscris est ta
> déclaration.

### Un diplôme à toi qui redémarre chaque année

N'importe quel diplôme que tu écris peut porter **Redémarre chaque 1er
janvier**, dans l'éditeur, à côté de *Valide du* / *Valide au*. Un challenge de
club compté sur l'année est le cas courant : le panneau l'ouvre alors sur
l'année en cours plutôt que sur un total à vie qui ne veut rien dire pour lui.

Ce n'est **pas** une troisième date. *Valide du* et *Valide au* bornent le
diplôme lui-même et le moteur les applique partout ; cet indicateur dit que le
diplôme n'a pas de fin, seulement une année — il pose donc la période
d'ouverture et laisse le sélecteur libre de revenir en arrière, seule façon de
pouvoir répondre à « qu'est-ce que j'ai fait l'an dernier ».

## Créer un diplôme — la fenêtre, écran par écran

### Où elle se trouve

**Menu Diplômes → Gestion des diplômes**, ou le crayon en haut du panneau
Diplômes. C'est la même fenêtre.

À gauche, la liste de tes diplômes, triée par code, avec une pastille verte
quand le diplôme est valide. Un badge **local** signale un diplôme qui est à toi
et qu'OpsLog ne livre pas. En bas de la liste, **Nouveau diplôme**, et à côté
**Modèle…**, qui fait partir le nouveau diplôme d'un modèle plutôt que d'une
page blanche :

| Modèle | Ce qu'il te donne |
|---|---|
| **Diplôme à liste** | Une liste de références lue par code dans un champ du QSO — la forme de la plupart des diplômes régionaux. |
| **Diplôme sur un champ** | Pas de liste : toute valeur trouvée dans le champ compte (références dynamiques). |
| **Par bande** | Un diplôme à liste compté une fois par bande (référence × bande). |
| **Un seul pays** | Un diplôme à liste compté pour une seule origine : les contacts faits depuis une entité DXCC, les autres mis de côté. |

À droite, huit onglets. Chacun répond à une question différente et ils sont dans
l'ordre où on en a besoin. Une ligne sous les onglets rappelle à tout moment ce
que l'onglet courant décide.

| Onglet | La question qu'il règle |
|---|---|
| 1 Infos diplôme | Ce qu'est le diplôme, et quels contacts sont seulement regardés |
| 2 Type de diplôme | D'où vient la référence dans un contact |
| 3 Confirmation | Ce qui vaut preuve |
| 4 Règles | Quels contacts comptent, à quelles dates, depuis quelle station |
| 5 Objectif | Ce qui fait le diplôme : unité, niveaux, paliers, exigences |
| 6 Vues | Les vues proposées dans le panneau : par bande, par mode, satellite |
| 7 Références | La liste à collectionner |
| 8 Test | Pourquoi un contact compte ou pas — un indicatif, ou tout le journal |

Les onglets 1 à 3 et 7 suffisent pour la plupart des diplômes. Les onglets 4 à 6
servent aux diplômes dont le règlement dit plus que « contacter chaque
référence de la liste ».

---

### Onglet 1 — Infos diplôme : ce que le diplôme EST

Rien ici ne décide de ce qu'un contact vaut. Tout décide **quels contacts sont
seulement regardés**.

| Champ | Ce qu'il fait |
|---|---|
| **Code** | Le nom court, en majuscules. Tout le reste d'OpsLog s'y réfère : la colonne de la grille, le filtre, les crédits ADIF. |
| **Nom du diplôme** | Le nom complet, celui que l'opérateur lit. |
| **Valide** | Décoché, le diplôme reste là mais n'est plus calculé ni affiché. |
| **Description** | Une ligne libre. |
| **URL du diplôme** / **URL de référence** | La page de l'organisateur, et celle de sa liste officielle. Deux liens cliquables depuis le panneau. |
| **La colonne affiche** | Ce que montre la colonne du tableau des QSO : la référence (`D74`), sa description (`Haute-Savoie`), ou les deux. |
| **Valide du / au** | La fenêtre du diplôme. Un QSO antérieur ne compte pas — le DXCC commence au 15 novembre 1945. |
| **Redémarre chaque 1er janvier** | Compté sur l'année civile, comme le CQ DX Marathon. Le panneau s'ouvre alors sur l'année en cours. |
| **Compter les entités supprimées** | Pour les diplômes dont les références SONT les entités DXCC : 340 qui existent, ou 401 de tous les temps. |
| **Filtre DXCC** | Les entités où ce diplôme s'applique. Un QSO fait ailleurs n'atteint jamais le matcher — c'est ce qui rend inutile la moitié de beaucoup de regex. |
| **Bandes valides** / **Modes valides** / **Émission** | Vide = toutes. |
| **Compter chaque bande séparément** | Décoché : un contact sur l'une des bandes suffit. Coché : la référence compte **une fois par bande** — c'est exactement ce qu'est le DXCC Challenge, et le total devient références × bandes. |

---

### Onglet 2 — Type de diplôme : d'où vient la référence

C'est l'onglet qui travaille.

**Type de diplôme** — `QSOFIELDS` lit un champ du QSO, `CALLSIGN` travaille sur
l'indicatif lui-même (c'est le WPX).

**Références dynamiques** — coché, toute valeur trouvée compte, sans liste
préétablie. C'est POTA : personne ne connaît la liste complète des parcs, et un
parc inconnu est une référence valable. Décoché, seules les références de
l'onglet Références comptent.

**Chercher dans le champ** — n'importe quel champ ADIF. Les champs promus
(`dxcc`, `state`, `county`, `iota`, `darc_dok`, `region`…) et tous les autres,
qui vivent dans les extras. Un choix spécial : **aucun champ**, pour un diplôme
dont tu attribues chaque référence à la main.

**Correspondance par** — cinq façons de reconnaître la référence :

| Mode | Ce qu'il fait |
|---|---|
| **code** | Le champ contient la référence telle quelle (`D74`, `EU-001`). |
| **description** | Le **nom** de la référence est quelque part dans un champ libre — la préfecture dans le QTH, le département dans l'adresse. Voir plus bas : un nom doit être un mot entier. |
| **pattern** | Une regex du diplôme ; le groupe 1 est la référence. C'est ainsi qu'un code postal devient un département. |
| **ref regex** | Le diplôme ne cherche rien ; **chaque référence** porte sa propre regex. |
| **call parts** | Idem, mais en langage lisible : `suffix1=D,E`. Voir le chapitre dédié. |

Dans les deux derniers modes, le champ **Motif (regex)** du diplôme est grisé :
il n'est pas lu du tout.

**Correspondance exacte** — le champ *est* la référence, au lieu de la contenir.

**Une seule référence par QSO** — quand plusieurs correspondent, n'en retenir
aucune et lister le contact dans les **manquantes**. C'est un refus délibéré :
mieux vaut que tu tranches qu'un crédit tiré au sort.

**Chaîne de début / de fin** — retirées du champ avant la recherche.
**Préfixe** — ajouté devant chaque référence trouvée : un opérateur écrit `74`
dans STATE alors que les codes sont `D74`.

**Recherches de repli (OU)** — essayées dans l'ordre, **seulement si rien n'a
encore été trouvé**, et la première qui marche gagne. Chacune a son propre
champ, son mode et sa regex : c'est ainsi qu'un diplôme lit l'adresse, et à
défaut le QTH.

---

### Onglet 3 — Confirmation : ce que tu acceptes comme preuve

Deux réponses séparées, et c'est voulu :

- **Confirmation** (contacté → confirmé) : carte papier, LoTW, eQSL, Club Log,
  QRZ.com, HAMLOG — coche ce qui vaut preuve pour **ce** diplôme.
- **Validation** (confirmé → validé) : en général plus strict. C'est la colonne
  V du panneau.

**Source personnalisée** — un champ ADIF que tu nommes, pour un diplôme qui
répond ailleurs. Valeur vide = tout contenu non vide confirme.

---

### Onglet 4 — Règles : quels contacts, quelles dates, quelle station

Infos diplôme donne au diplôme UNE fenêtre et un jeu de bandes et de modes. Les
vrais règlements sont souvent plus fins, et cet onglet les dit.

**Conditions** — des tests sur le contact, qui doivent tous être vrais. Chaque
ligne est un champ, un opérateur et une ou plusieurs valeurs :

| Opérateur | Le contact compte quand le champ… |
|---|---|
| `=` eq / `∈` in | vaut l'une des valeurs |
| `≠` ne / `∉` not_in | ne vaut aucune des valeurs |
| `∅` empty | est vide |
| `≠ ∅` not_empty | contient quelque chose |
| `~` matches / `!~` not_matches | correspond (ou non) à l'une des regex |

Le champ peut être n'importe quel champ ADIF, y compris ceux qu'OpsLog range
dans les extras, et les champs de ta propre station : `my_dxcc`, `my_state`,
`my_cnty`, `my_grid`, `station_callsign`. Les valeurs sont comparées sans tenir
compte de la casse. Exemples : pas de contacts via relais (`prop_mode` ≠ `RPT`),
seulement les contacts qui portent les deux locators (`gridsquare` non vide),
seulement les contacts faits depuis un État (`my_state` = `NY`). Un contact
refusé par une condition est hors périmètre, et l'éditeur de QSO dit quelle
condition l'a refusé.

**Exceptions de dates** — quand les dates du diplôme ne sont pas les mêmes pour
tout. Le TPEA compte à partir du 1ᵉʳ mars 1979, mais sur 6 m seulement à partir
du 10 juillet 1992, et pour sept provinces sur 6 m seulement à partir du
24 novembre 2007. Chaque ligne nomme :

- les **références** concernées (vide = toutes),
- les **conditions** des contacts concernés (`band` = `6m`),
- ses propres dates **du** / **au** — ou **exclues** : ces contacts ne comptent
  jamais pour ces références.

Quand plusieurs lignes s'appliquent, la **plus précise** gagne : une ligne qui
nomme des références l'emporte sur une qui n'en nomme pas, puis celle qui a le
plus de conditions. Deux lignes qui visent les mêmes contacts et les mêmes
références avec des dates différentes sont refusées à l'enregistrement : l'une
des deux est une erreur. Les dates propres d'une référence s'appliquent en plus.

**Station** — d'où les contacts ont été faits.

- **rayon (mi)** — chaque contact doit être fait à moins de cette distance d'un
  même lieu : la règle des 50 miles du WAS et du WAZ, 200 km pour le VUCC. Le lieu est le
  locator depuis lequel la plupart de tes contacts ont été faits
  (MY_GRIDSQUARE) ; un contact fait plus loin est mis de côté. Un journal qui
  n'enregistre jamais MY_GRIDSQUARE n'a aucune règle appliquée.
- **même** — le diplôme compte pour UNE origine : une entité DXCC (`my_dxcc`),
  un État, un comté ou un indicatif de station. Le DXCC et l'EADX100 veulent des contacts
  faits depuis une seule entité (l'Espagne pour l'EADX100) ; un journal qui contient des années dans deux pays,
  c'est deux demandes. Le panneau Diplômes affiche alors un sélecteur
  d'**origine**, réglé par défaut sur l'origine que portent la plupart de tes
  contacts ; les contacts des autres origines sont comptés et mis de côté, et
  le panneau dit combien. Quand un contact n'a pas de MY_DXCC, OpsLog le déduit
  de l'indicatif de station.

---

### Onglet 5 — Objectif : ce qui fait le diplôme

Sans objectif, un diplôme, c'est « toutes les références de la liste ». Un
objectif dit ce que l'organisateur demande vraiment.

**Unité de compte** — ce que vaut un « point » : une **référence** (par
défaut), une **référence × bande** (la même référence sur 20 et 40 m compte
deux fois), une **référence × mode** (CW, Phone et Digital comptés à part), ou
les deux.

**Niveaux** — les grades du diplôme, chacun avec un nom et un seuil : Medalla à
35, Placa à 52. Un seuil de **0** veut dire toute la liste, et un seuil négatif
la liste moins autant (le DXCC Honor Roll, c'est « tous sauf neuf »). Le panneau
montre chaque niveau atteint ou non.

**Paliers** — les endossements : *de* 100, *tous les* 25, *à* 300 (vide = sans
fin). Le panneau montre le prochain à atteindre.

**Exigences** — des conditions d'obtention en plus du total. Chaque ligne peut
dire :

| Champ | Sens |
|---|---|
| **réf.** | Ces références doivent toutes faire partie de celles comptées (EA, EA6, EA8, EA9). |
| **min** | Au moins ce nombre de références (0 = toutes, ou tout le groupe)… |
| **Groupe** | …dans ce groupe de la liste… |
| **min modes** / **min bandes** | …chacune tenue dans au moins ce nombre de classes de mode, ou sur ce nombre de bandes. |
| **chaque bande** / **chaque mode** | …et ce minimum atteint sur chacune de ces bandes, ou dans chacune de ces classes (5-Band DXCC : 100 sur chacune des cinq bandes). |
| **par groupe** | …dans chaque groupe de la liste (un par zone d'indicatif, un par région). |
| **libellé** | La ligne que le panneau affiche pour elle. |

Le panneau liste chaque exigence remplie ou non, et ce qui manque encore. Une
référence cochée **Obligatoire** dans l'onglet Références est aussi une
exigence, sans avoir à l'écrire ici. Le diplôme est **complet** quand chaque
niveau demandé et chaque exigence sont remplis.

---

### Onglet 6 — Vues : par bande, par mode, satellite

Les vues sont ce que le sélecteur à côté du diplôme propose dans le panneau —
*Mixed*, *CW*, *20M*, *SAT*… —, chacune recalculant toute la page sur les
contacts qu'elle retient. Une vue ne peut que **restreindre** le diplôme : moins
de bandes, moins de modes, une fenêtre plus courte, jamais plus.

Le tableau a une ligne par vue : son **code**, les **bandes**, **classes** de
mode (CW, PHONE, DIGITAL), **modes** et **PROP_MODE** qu'elle retient, et une
**barre** — le nombre voulu sur chaque bande ou classe, pour une vue 5 bandes.
Trois boutons écrivent les lignes habituelles à ta place et ne touchent jamais à
une vue déjà là :

- **par bande** — une vue par bande que compte le diplôme (les bandes HF s'il ne
  les restreint pas),
- **par mode** — CW, Phone et Digital,
- **satellite** — les contacts avec PROP_MODE SAT (ou un nom de satellite).

Une vue *Mixed* est ajoutée avec la première générée. L'enregistrement refuse
une vue sur une bande ou un mode que le diplôme lui-même ne compte pas.

---

### Onglet 7 — Références : la liste à collectionner

En haut : le **nombre de références**, puis quatre outils.

- **Appliquer un préréglage** — une liste toute faite (entités DXCC, îles IOTA,
  départements, comtés américains…).
- **Charger l'intégrée** — remplace la liste par celle qu'OpsLog livre pour ce
  diplôme.
- **Mettre à jour en ligne** — pour les diplômes dont la définition porte une
  adresse de téléchargement.
- **Coller / CSV** — une référence par ligne, séparateur virgule, point-virgule
  ou tabulation. **Remplace toute la liste.**

```
CODE,Description,Groupe,Sous-groupe,DXCC,Début,Fin
D74,Haute-Savoie,Rhône-Alpes,,227,,
01012,Utasutsu,Hokkaido,,339,,1955-01-14
```

Les deux dernières colonnes sont la fenêtre de **cette référence**, en
**AAAA-MM-JJ** (la forme ADIF `AAAAMMJJ` est acceptée aussi). Une date écrite
jour en premier est **refusée** : `12/06/1991` n'a pas le même sens des deux
côtés de l'Atlantique, et une fenêtre à six mois près compte des contacts que
personne n'a faits.

À gauche, la liste des références avec une recherche. Une référence dont la date
de fin est passée porte un badge **supprimée** — elle reste dans la liste, et
c'est le but : un QSO fait pendant qu'elle existait compte toujours. C'est la
raison d'être d'une date de fin plutôt que d'une suppression.

À droite, la référence sélectionnée :

| Champ | Ce qu'il fait |
|---|---|
| **Code** | Son numéro. Le modifier la renumérote. |
| **Valide** | Décochée, elle n'est plus comptée. |
| **Description** | Son nom — c'est lui que cherche le mode *description*. |
| **Groupe / Sous-groupe** | Pour regrouper l'affichage (la préfecture, la région). |
| **DXCC** | L'entité où elle se trouve, quand ça la qualifie. |
| **Motif (regex)** | Sa regex à elle, en mode *ref regex*. En mode *call parts*, le champ s'appelle **Morceaux d'indicatif** et attend `suffix1=D,E`. |
| **Locator** | Son carré, quand le diplôme travaille sur une position. |
| **Valide du / au** | Sa propre fenêtre. Vide = celle du diplôme. |
| **Obligatoire** | Le diplôme n'est pas complet sans cette référence (voir Objectif). |
| **remplace** | Les codes auxquels cette référence prend un contact quand elle le revendique : la Sicile remplace l'Italie, donc un contact sicilien compte pour la Sicile et pas deux fois. Un code absent de la liste est refusé à l'enregistrement. |
| **Revendique** | Des lignes qui permettent à la référence de revendiquer des contacts **elle-même**, quoi qu'ait trouvé la règle du diplôme : un champ, puis *pattern* (une regex — `^IT9` sur `call` pour la Sicile), *callparts* (`digit=9`, `suffix1=D,E`, voir son chapitre) ou *list* (des valeurs à trouver dans ce champ — une liste d'indicatifs, par exemple). Les revendications passent après la règle du diplôme et ses replis, et une référence attribuée à la main l'emporte toujours sur tout. |

---

### Onglet 8 — Test : pourquoi ça ne compte pas

**Un indicatif.** Tu tapes un indicatif, il rejoue **toute la chaîne** sur tes
QSO avec lui et dit où elle s'est arrêtée : hors périmètre (et quelle condition
ou exception de dates l'a refusé), champ vide, aucun candidat, ambigu,
revendiqué par une référence, référence forcée à la main. Chaque règle apparaît
dans l'ordre, avec la valeur qu'elle a lue et la référence qu'elle a retenue —
**avec son nom**, pas seulement son code. Celui-ci teste le diplôme
**enregistré** : enregistre avant de tester.

**Tout le journal.** Le bouton de droite applique le diplôme **tel qu'il est
dans l'éditeur, non enregistré**, à tout ton journal, et range les contacts en
quatre comptes : hors champ, avec référence, sans référence, ambigus — plus le
nombre de références différentes atteintes. Clique un compte pour voir quelques
contacts, et clique un contact pour qu'il soit expliqué comme ci-dessus. C'est
la façon de voir ce que fait une nouvelle condition ou une nouvelle exception de
dates **avant** de la garder. La règle de station ne fait partie d'aucun des
deux tests : elle s'applique dans le panneau Diplômes, qui montre les contacts
qu'elle a mis de côté.

---

### Le bas de la fenêtre

**Ce diplôme** : *Restaurer* remet ce diplôme tel qu'OpsLog le livre sans
toucher aux autres ; *Partager* exporte ce diplôme seul, définition et
références, pour l'envoyer à quelqu'un ; *Publier au catalogue* écrit le fichier
destiné au dépôt d'OpsLog.

**Tous les diplômes** : *Tout exporter* et *Importer* déplacent le lot entier.
Rien n'est remplacé sans ton accord — un import qui trouve un code déjà présent
te propose de garder le tien, de le remplacer, ou de mettre le sien **en
copie** à côté du tien. Avant que tu choisisses, il montre ce que le
remplacement changerait : les réglages qui diffèrent, les références ajoutées,
retirées et modifiées, ou *identique au vôtre*. Il prévient quand le tien porte
tes propres modifications, qu'un remplacement perd.

**L'enregistrement vérifie le diplôme** et refuse, en disant pourquoi :

- une date qui n'est pas écrite AAAA-MM-JJ,
- une condition avec un opérateur inconnu ou une regex cassée,
- un niveau plus haut que ce que la liste peut jamais donner,
- un code obligatoire ou remplacé qui n'est pas dans la liste,
- une vue sur une bande ou un mode que le diplôme ne compte pas,
- deux exceptions de dates sur les mêmes contacts avec des dates différentes.

Un **import** est vérifié de la même façon, et plus strictement encore : une clé
qu'OpsLog ne connaît pas est refusée avec sa place exacte dans le fichier
(`awards[0].def.variants[1].treshold: unknown field`) au lieu d'être ignorée en
silence — une clé mal orthographiée, c'est un diplôme qui compte autre chose que
ce que son auteur a écrit.

**Dossier awards** ouvre l'endroit où chaque diplôme que tu crées est enregistré
en JSON.

---

### Pas à pas : un diplôme de zéro

Prenons un diplôme régional dont la liste tient dans un fichier et dont la
référence est écrite dans le QTH.

1. **Nouveau diplôme**, donne-lui un code court et un nom.
2. **Infos diplôme** : coche *Valide*, mets l'URL de l'organisateur, la date de
   départ, et le **filtre DXCC** du pays concerné. Laisse bandes et modes vides
   si tout compte.
3. **Type de diplôme** : `QSOFIELDS`, *Chercher dans le champ* = `qth`,
   *Correspondance par* = **description**. Ajoute une **recherche de repli** sur
   `address`, en description aussi — beaucoup d'annuaires remplissent l'un ou
   l'autre.
4. **Confirmation** : coche ce que l'organisateur accepte.
5. **Références** : *Coller / CSV*, une ligne par référence. Si une référence a
   disparu, mets sa date de fin en 7ᵉ colonne au lieu de l'omettre.
6. **Test → Tout le journal** avant d'enregistrer : les quatre comptes disent
   tout de suite si la règle trouve ce que tu attends. Beaucoup de contacts
   *sans référence*, c'est en général le mauvais champ ; des *ambigus*, deux
   noms qui se recouvrent.
7. **Enregistrer**, puis **Test** sur un indicatif dont tu connais la réponse.
8. Le panneau Diplômes affiche le nouveau. S'il reste des contacts non
   attribués, le bouton **Références manquantes** les liste.

Deux pièges qui valent la lecture du chapitre suivant : un nom cherché dans un
champ libre doit être un **mot entier** (sinon *Asago* se trouve à l'intérieur
de *Takaasago*), et quand deux références correspondent, c'est la plus longue
qui gagne.

### Exemple travaillé — un diplôme avec niveaux, exception de dates et règle de station

Le genre de règlement pour lequel existent les onglets Règles et Objectif — un
diplôme à l'espagnole : *« Contacter les provinces espagnoles depuis l'Espagne.
Medalla à 35, Placa à 52. Les contacts sur 6 m ne comptent qu'à partir du
10 juillet 1992. Les contacts via relais ne comptent pas. »*

1. **Modèle… → Un seul pays** : un diplôme à liste, *même* = `my_dxcc` déjà
   réglé.
2. **Type de diplôme** et **Références** comme d'habitude : le code de province
   lu dans STATE, les 52 provinces collées.
3. **Règles → Conditions** : `prop_mode` `≠` `RPT`.
4. **Règles → Exceptions de dates** : réf. vide, condition `band` `=` `6m`,
   du `1992-07-10`.
5. **Objectif → Niveaux** : *Medalla* 35, *Placa* 0 (0 = toute la liste).
6. **Test → Tout le journal** : les contacts via relais et ceux sur 6 m avant
   1992 tombent *hors champ*, chacun expliqué d'un clic. (La règle de station
   ne fait pas partie du test : elle s'applique dans le panneau.)
7. Enregistrer. Le panneau montre Medalla et Placa atteints ou non, et un
   sélecteur d'origine si ton journal contient des contacts depuis plus d'un
   pays, avec le nombre de contacts mis de côté parce qu'ils ont été faits
   d'ailleurs.

## Comment fonctionne la reconnaissance

Un diplôme parcourt un **champ de QSO** (état, QTH, adresse, notes…) à la
recherche d'une référence, avec un mode **Reconnaître par** :

- **code** — la valeur du champ *est* la référence (état = `NY`, par exemple).
- **description** — le **nom** de la référence apparaît dans le champ
  (sous-chaîne, sensible aux espaces — « Hongkong » ne correspondra pas à « Hong
  Kong »).
- **motif** — le champ est testé contre une expression régulière.
- **ref regex** — *seules* les références qui portent un **motif** à elles sont
  testées. Les noms ne sont pas cherchés, et le motif du diplôme non plus. C'est
  le mode pour une liste dont les noms sont des mots courants : il n'y a pas
  d'autre façon d'arrêter la recherche automatique par nom, puisqu'une règle ne
  peut pas rester vide.
- **call parts** — comme *ref regex*, mais chaque référence nomme un **morceau de
  l'indicatif** au lieu de porter un regex. La case de règle prend alors des
  termes et non un motif :

  | Règle | Se lit |
  |---|---|
  | `suffix1=D,E` | la première lettre après les chiffres est D ou E |
  | `suffix1=G suffix2=A-O` | …et la deuxième est entre A et O |
  | `suffix1=X suffix2=P-Z \| suffix1=Z` | l'une ou l'autre forme compte |
  | `digit=1` | le chiffre de zone de l'indicatif est 1 |

  Des termes écrits ensemble doivent tous être vrais ; les alternatives se
  séparent par `|`. Un ensemble est une liste de lettres et d'intervalles
  séparés par des virgules. C'est le mode d'un diplôme de districts nationaux
  — les vingt-quatre provinces argentines de **WAA** l'utilisent — et le
  **filtre DXCC** du diplôme se charge de nommer le pays, si bien que la règle
  ne répète jamais le préfixe. Un indicatif portant un désignateur de préfixe
  (`LU/F4BPO`, `W1ABC/LU2`) ne correspond à rien : le district d'où il a été
  travaillé est inconnu. Les modificateurs (`/P`, `/M`, une lettre seule en
  fin) sont ignorés.

Plus un retrait de **début/fin**, un **préfixe** ajouté devant les références
trouvées, un mode **dynamique** (toute valeur compte, comme POTA), et les
**recherches de repli** décrites plus bas.

**Un QSO peut compter pour plusieurs références.** Un contact rend *toutes* les
références que son champ contient — la valeur est découpée aux virgules et aux
points-virgules, donc une activation POTA n-fer enregistrée en
`US-6544,US-0680` crédite les deux parcs, et un contact VUCC sur une ligne de
carrés crédite chaque carré. Il n'y a pas d'interrupteur « une référence par
QSO » — il n'a jamais servi.

**Reconnaître par `code`** cherche chaque jeton du champ dans la liste de
références (donc un champ partiel ou à plusieurs valeurs se résout quand même),
tandis que la **correspondance exacte** exige que tout le champ soit égal à la
référence. Utilise la correspondance exacte quand une sous-chaîne provoquerait
de faux positifs.

### Call parts — un district lu dans l'indicatif, sans regex

Certains diplômes nationaux ne reposent sur aucun champ : le district est une
**lettre ou un chiffre dans l'indicatif lui-même**. `LU1DAB` est Buenos Aires
parce que la première lettre du suffixe est D ; `LU8EFG` aussi, parce que c'est
un E.

Écrites en expressions régulières, les vingt-quatre provinces argentines
étaient vingt-quatre copies de

```
^(?:L[O-W]|A[YZ]|L[2-9])\d+[DE][A-Z]*(?:\/[A-Z0-9]+)?$
```

dont la première moitié était déjà garantie par le filtre DXCC du diplôme et
dont la fin ne garantissait rien — vingt-quatre occasions de se tromper dans un
préambule, devant un opérateur qui n'a jamais demandé à apprendre les regex.
Tucumán est sorti sans aucun motif et n'avait donc jamais apparié un seul QSO.

**Où ça s'écrit.** Mets *Apparier par* sur **call parts** dans l'onglet Type de
diplôme ; cet onglet n'a alors plus rien à remplir. Chaque revendication
s'écrit sur **sa référence**, dans l'onglet Références, dans le champ qui porte
normalement une regex.

**La langue.** Trois termes, pas un de plus :

| Terme | Signifie |
|---|---|
| `suffix1=D,E` | la PREMIÈRE lettre après le chiffre de zone est D ou E |
| `suffix2=A-O` | la deuxième lettre est dans l'intervalle A…O |
| `digit=1` | le chiffre de zone vaut 1 |

Des termes côte à côte sont combinés par ET ; les alternatives se séparent par
`|` et il suffit que l'une tienne. Un ensemble est une liste séparée par des
virgules, de caractères seuls et d'intervalles :

```
suffix1=D,E                  Buenos Aires
suffix1=G suffix2=A-O        Santa Fe
suffix1=X suffix2=P-Z | suffix1=Z    deux formes, l'une ou l'autre
```

**Il n'y a pas de terme « prefix ».** Le préfixe dit dans quel PAYS est la
station, et le diplôme l'a déjà tranché avec son filtre DXCC — un QSO hors de
l'entité n'atteint jamais le matcher. Ce qui reste à identifier est le district,
et il est toujours dans le suffixe ou le chiffre.

Une revendication illisible est refusée, et non traitée comme une regex qui
n'apparierait rien : une faute de frappe laisse la référence sans motif, et
l'éditeur le dit.

### Les cinq règles à retenir

1. **Toute expression régulière est insensible à la casse.** Les motifs de
   diplôme et de référence correspondent quelle que soit la casse (les champs du
   journal sont tapés comme l'opérateur l'a senti) — donc `\bTok[iy]o\b` attrape
   `TOKYO`, `Tokyo` et même `TOKIO`. Mets ton propre groupe de drapeaux
   (`(?s)`, par exemple) pour passer outre.

2. **Le `Motif` propre à une référence est une reconnaissance supplémentaire
   optionnelle.** Dans l'onglet *Références*, chaque référence a un champ
   **Motif (regex)**. Remplis-le pour reconnaître une référence par autre chose
   que son nom — variantes d'orthographe, ou les **villes ou termes** qui
   l'impliquent. Laisse-le vide et la référence n'est reconnue que par son nom.
   Exemple : le Jiangsu (Chine) porte ses villes dans son propre motif,
   `\b(Jiangyin|Wuxi|Suzhou|Nanjing|Changzhou)\b`.

3. **`description` exécute aussi les motifs des références** (sur le même
   champ). Une recherche par description cherche le *nom* de la référence **OU**
   déclenche le motif propre à chaque référence — donc un diplôme par description
   sur le QTH ou l'adresse reconnaîtra automatiquement tes motifs de villes, sans
   règle supplémentaire. (Une référence dont le motif est vide reste reconnue par
   son nom seul.)

   **Les deux sont en OU — un motif ne remplace jamais le nom.** Il ne peut
   qu'*élargir* ce qu'une référence reconnaît, jamais le restreindre : si le nom
   correspond aussi, la référence sort deux fois, et si le nom fait sortir la
   *mauvaise* référence, tu en as maintenant deux. C'est voulu — le WABP livré
   reconnaît les provinces belges par motif de CODE POSTAL pendant que le nom
   porte « Antwerpen », et le H26 reconnaît les cantons suisses par motif de
   VILLE pendant que le nom porte « Aargau ». Les deux diplômes se videraient si
   un motif remplaçait son nom.

   **Quand c'est la recherche par nom qui gêne, passe Reconnaître par à
   `ref regex`.** Les noms ne sont alors jamais cherchés et chaque référence est
   reconnue par son seul motif — ce qui veut dire que chaque référence que tu
   veux voir reconnue doit en avoir un. Pour forcer une référence unique sur un
   contact précis, utilise plutôt la référence manuelle (règle 6).

4. **Les règles OU sont des replis ordonnés (le premier qui trouve gagne).** La
   section **Recherches de repli** ajoute des recherches supplémentaires
   essayées **dans l'ordre, et seulement tant que rien n'a encore
   correspondu** — la première qui trouve une référence gagne et les suivantes
   sont sautées (court-circuit, comme une chaîne de *sinon-si*). Ainsi une
   province déjà résolue par son nom n'est pas re-étiquetée, peut-être
   différemment, par un motif de ville plus loin.

5. **Le périmètre est vérifié d'abord — une référence manuelle ne le contourne
   pas.** Le filtre DXCC, les bandes / modes / émissions valides et les dates de
   validité filtrent chaque QSO avant qu'aucune référence ne soit regardée. Un
   QSO en 17 m ne peut pas compter pour un diplôme dont les bandes valides sont
   80/40/20/15/10 m, même si tu attribues la référence à la main. Élargis les
   bandes du diplôme s'il *devrait* compter.

> **Astuce — les décalages du genre Hong Kong / Macao :** si le journal dit
> « Hong Kong » mais que le nom de la référence est « Hongkong », soit tu
> corriges le nom, soit tu donnes à cette référence un **Motif** comme
> `\bHong ?Kong\b`. Grâce à la règle 3, le motif fonctionne maintenant même pour
> un diplôme par *description* — pas besoin de règle séparée.

### Exemple travaillé — Worked All Provinces of China (WAPC)

Un diplôme de provinces personnalisé où le journal écrit rarement la province
(il nomme une *ville*). La configuration propre :

- **Principale :** *Chercher dans* **QTH**, *Reconnaître par* **description**.
- **Recherche de repli :** *Chercher dans* **adresse**, *Reconnaître par*
  **description**.
- Dans l'onglet *Références*, donne à chaque province un motif listant ses
  villes.

Un QSO est alors résolu par le **nom** de la province s'il est présent, sinon
par un motif de **ville** — d'abord dans le QTH, puis dans l'adresse. Le premier
qui trouve gagne.

## Pourquoi un QSO ne compte-t-il pas ? — Test et références manquantes

Un diplôme qui ne reconnaît rien est la chose la plus difficile à déboguer : la
colonne est simplement vide, et on ne peut pas savoir si le QSO était hors
périmètre, si le champ était vide, si la règle a regardé au mauvais endroit, ou
si la référence n'est pas sur la liste. Deux outils y répondent.

### Tester un indicatif (éditeur de diplôme)

Dans l'**éditeur de diplôme** il y a une case **Test** : tape un indicatif et
OpsLog rejoue les règles de ce diplôme contre chaque QSO que tu as avec cette
station et montre ce qui s'est passé, étape par étape — exactement le même
chemin de code que le vrai moteur, donc ce que tu vois est ce qui tourne
réellement. Pour chaque contact il indique :

- si le QSO est **dans le périmètre** (et, sinon, *pourquoi* — mauvais DXCC,
  bande, mode, émission, ou hors des dates de validité) ;
- chaque règle à son tour (**principale**, puis **repli 1, 2, …**), la **valeur
  du champ** qu'elle a parcourue, les **candidates** qu'elle a produites,
  lesquelles ont été **retenues**, et lesquelles ont été **rejetées** (avec la
  raison — « absente de la liste de références », par exemple) ;
- les règles **sautées** parce qu'une précédente avait déjà trouvé ;
- toute référence **manuelle** que tu as attribuée à la main ;
- le **résultat** final — pour quoi le QSO compte.

C'est le moyen le plus rapide de corriger une règle : si la principale a
parcouru le mauvais champ, ou si une candidate a été rejetée comme non listée, la
trace le dit directement.

### Références manquantes (panneau des diplômes)

Pour un diplôme limité à une entité DXCC (DDFM, WAS, RAC, WAJA…), la vue
**Références manquantes** liste les contacts qui SONT dans le périmètre (bon
DXCC / bande / mode / dates) **mais pour lesquels aucune référence n'a été
trouvée** — ils ne comptent donc pas encore. Trie par colonne, coche les
contacts concernés, et **attribue la référence** à tous d'un coup (ou clique une
ligne pour ouvrir le QSO et corriger le champ). Recalcule et les contacts
corrigés quittent la liste. C'est ainsi qu'on comble les trous qu'un moteur ne
peut pas combler seul (un QSO français enregistré sans son département, par
exemple).

## Détection en direct et références manuelles

- Les références sont détectées **en direct** à la saisie d'un indicatif —
  depuis l'adresse trouvée par la recherche *et* depuis le QTH, le nom, le pays,
  le commentaire, la note ou le locator que tu as tapés.
- Un diplôme peut être marqué **une référence par QSO** (utilisé par DLD). Quand
  plusieurs références correspondent alors au même contact, aucune n'est
  attribuée silencieusement — les candidates sont proposées au moment de
  l'enregistrement et tu choisis. Désactivé par défaut, pour qu'une activation
  POTA n-fer compte toujours chaque parc.
- Tu peux **attribuer une référence à la main** à un QSO (l'onglet *Réf.
  diplômes* de l'éditeur de QSO). Elle est stockée dans un champ ADIF
  supplémentaire (`APP_OPSLOG_AWARDREFS`), donc elle survit à un export/import —
  voir [Import et export ADIF](Import-and-Export-ADIF-fr) — et elle est honorée
  partout (panneau des diplômes, colonnes de la grille, totaux). Pour un diplôme
  adossé à une liste, la référence attribuée doit malgré tout être une référence
  **valide et listée**, et le QSO doit être **dans le périmètre** (règle 5) pour
  compter. Une référence attribuée à la main **remplace** ce que le moteur a
  trouvé, donc une correction survit au recalcul suivant.

## Les diplômes sans champ ADIF propre

Certains diplômes n'ont aucun champ dans l'ADIF sur lequel s'appuyer —
**WWBOTA** est l'exemple habituel. Mets le champ de reconnaissance sur
*aucun* : rien n'est alors détecté automatiquement, et le diplôme ne compte que
les références que **tu** attribues toi-même à un contact, depuis l'éditeur de
références du QSO.

## Quand deux références conviennent au même contact

Une liste de références peut contenir deux entrées qui partagent une
description — deux DOK appelés tous les deux *Gießen*. En choisir une au hasard
inscrirait la mauvaise dans le journal, donc une option permet de **n'en
attribuer aucune** dans ce cas et de lister le contact sous les *références
manquantes*, pour que tu règles la question à la main.

## Une référence qui n'a pas toujours existé

Chaque référence peut porter une fenêtre **Valide du / au** : un QSO ne compte
pour elle que si le contact a été fait dans cette fenêtre. Laisse les deux vides
pour une référence qui a toujours existé, ou pour retomber sur les dates du
diplôme lui-même.

Changer le **code** d'une référence la renumérote — tout le reste est conservé,
et le journal est rafraîchi contre le nouveau numéro.

## Les confirmations dont OpsLog n'a pas de colonne

Une **source de confirmation personnalisée** permet à un diplôme de compter
quelque chose qu'OpsLog ne stocke pas dans une colonne dédiée. Indique n'importe
quel champ de QSO ou balise ADIF :

- `APP_OPSLOG_QSL_RCVD` — une carte reçue via OpsLog.
- une balise que la liste d'un club a apposée sur tes QSO à l'import.

Laisse la **valeur** vide et *tout* contenu non vide confirme — ce qui est
exactement ce qu'il faut pour le marqueur OpsLog, parce qu'il stocke une date
plutôt qu'un `Y`/`N`. Mets une liste séparée par des virgules pour exiger l'une
de ces valeurs. Une source personnalisée qui ne nomme aucun champ ne confirme
rien.

## Partager un diplôme

Chaque diplôme que tu crées est enregistré en **JSON dans le dossier awards**,
automatiquement.

- **Pour en partager un** : envoie ce fichier. L'éditeur montre le dossier, et
  signale un diplôme comme étant le tien plutôt que livré.
- **Pour en recevoir un** : *Importer*. Rien de ce qui est à toi n'est remplacé
  sans ton accord — **Importer en copie** installe le sien à côté du tien, pour
  que tu compares les deux avant d'en supprimer un.

### En livrer un dans OpsLog lui-même

Pour le mainteneur : *Exporter en fichier catalogue* écrit le diplôme avec sa
version à côté, à coller par-dessus `internal/award/catalog/<code>.json`. Une
nouvelle release le porte alors à tout le monde — les copies que personne n'a
modifiées se mettent à jour seules, celles qui l'ont été se voient proposer la
mise à jour.

> Coche **intégré** avant de livrer un diplôme dans le catalogue. Sans cela, un
> *Réinitialiser par défaut* sur la machine de l'utilisateur le **supprime** —
> alors même que tu l'as livré.

## DXCC Challenge

Un point par entité et par bande, confirmée, sur **dix** bandes. Le 60 m n'en
fait pas partie, d'où un total du Challenge plus bas que la ligne au-dessus.

## DXCC Honor Roll

Le seuil de l’ARRL lui-même : **les neuf entités sous le total actuel** — 331 sur
340 aujourd’hui, 332 le jour où une entité est ajoutée — compté sur les entités
**confirmées**, ce que compte le diplôme.

Une fois atteint, une pastille dorée s’installe dans la barre d’état et y reste. Il
n’y a volontairement pas de barre de progression vers lui : ce serait un rappel
quotidien de ce qui manque, pendant vingt ans, et la progression a sa place
ici. **#1 Honor Roll** — la liste entière — le dit au lieu de compter plus haut.

Le nombre bouge quand des confirmations arrivent : il est donc recalculé après
un téléchargement de QSL, pas sur une minuterie.
## Listes de références et affichage

- **Importe des listes de références** pour les totaux et les noms.
- Par diplôme, choisis ce que la colonne des QSO récents affiche : **référence**,
  **nom**, ou **les deux**. Les colonnes de diplômes s'activent depuis le
  sélecteur de colonnes
  ([QSO récents et filtres](Recent-QSOs-and-Filters-fr)).

## Mises à jour intégrées et tes modifications

Les diplômes intégrés sont livrés avec l'application, définition **et** liste de
références. Quand une version plus récente corrige un diplôme livré (une
meilleure chaîne de replis, une liste de références corrigée), OpsLog propose
d'appliquer cette mise à jour — **sauf si tu as modifié ce diplôme toi-même**,
auquel cas ta version est laissée tranquille (ton travail passe avant le nôtre).
Les diplômes que tu as créés ne sont jamais touchés par les mises à jour. Tu peux
donc ajuster librement un diplôme intégré sans craindre qu'une future release
l'écrase.

## Rescan

**Rescan** relit le journal et recalcule — il reprend les confirmations LoTW /
QRZ / eQSL fraîches (voir [Gestion des QSL](QSL-Management-fr)).

---

## RDA — les districts russes

Une base d'indicatifs russes est **intégrée à OpsLog**, sans rien à
télécharger : chaque indicatif avec le district d'où il émet et, pour ceux qui
ont déménagé, les **périodes datées** passées dans chacun.

Le **remplissage** parcourt chaque contact avec une entité russe et attribue sa
référence RDA, en utilisant le district où se trouvait la station **le jour du
contact**.

Pour un indicatif dont la base n'a pas d'historique, OpsLog peut supposer le
district actuel. C'est vrai pour la grande majorité — la base enregistre un
historique justement pour les indicatifs qui ont bougé — mais c'est une
**supposition, pas un fait daté**, donc c'est un choix que tu fais plutôt que le
comportement par défaut.

Là où deux sources divergent, la liste de comparaison te laisse régler chaque
cas. Le district que tu choisis est écrit dans le contact — dans `CNTY` **et**
comme référence de diplôme — donc le contact compte alors pour ce district, et la
ligne quitte la liste.

## Les comtés américains (CQ USA-CA)

Un diplôme de comtés a besoin d'un comté sur chaque QSO américain, et la plupart
des journaux n'en ont pas : ni l'indicatif ni le préfixe ne le portent, et peu
d'opérateurs l'annoncent.

**Réglages → Comtés US** télécharge la base **ULS** de la FCC — chaque licence
amateur américaine avec son adresse — et construit un index local indicatif →
comté + locator. Cela fait quelques centaines de mégaoctets à récupérer et prend
quelques minutes ; une fois construit, cela fonctionne hors ligne et ne demande
aucune clé.

Une fois téléchargée :

- Un **nouveau QSO américain** reçoit son comté (et son locator, si tu n'en as
  pas) automatiquement — **seulement là où le champ est vide**. Une valeur que
  toi ou QRZ avez fournie n'est jamais écrasée : le comté déduit du code postal
  est juste à environ 98 %, et celui que tu as enregistré est généralement
  meilleur.
- **Clic droit → Mettre à jour le comté US depuis la base ULS** recalcule le
  comté des contacts sélectionnés et **remplace** la valeur enregistrée. C'est
  l'exact opposé, volontaire, de la passe automatique, et c'est la façon de
  corriger des comtés déjà dans le journal — voir la note sur le Connecticut
  ci-dessous. Les contacts hors États-Unis, et les indicatifs que la base ne
  contient pas, ne sont pas touchés. L'entrée n'apparaît qu'une fois la base
  téléchargée.
- Une passe de **remplissage** renseigne comté et locator pour les QSO
  américains déjà dans le journal qui n'en ont pas. Les valeurs existantes sont
  conservées — seuls les vides sont remplis, ce qui rend la passe sûre à lancer
  sur tout le journal.

### Le Connecticut

Le Connecticut a **supprimé ses huit comtés** à des fins statistiques en 2022 ;
le Bureau du recensement les a remplacés par neuf **régions de planification**.
CQ USA-CA utilise toujours les anciens noms de comtés, donc OpsLog ramène une
adresse du Connecticut à son comté légal.

Si ta base a été construite par un OpsLog plus ancien, le panneau des réglages le
dit et propose un rafraîchissement — une date de téléchargement seule ne peut pas
le montrer, parce qu'une base récupérée hier par une version plus ancienne
contient toujours les mauvais comtés du Connecticut. Après le rafraîchissement,
utilise la mise à jour par clic droit sur tes contacts du Connecticut.
