# Diplômes

> 🇬🇧 [Awards](Awards)

OpsLog a un moteur de diplômes souple. Les **définitions** de diplômes et les
listes de références sont partagées **globalement** entre les profils.

## Diplômes intégrés

DXCC, WAS / WAZ / WAC, WPX, IOTA / POTA / SOTA / WWFF, **DDFM** (départements
français), **DLD** (DOK du DARC), **H26** (les 26 cantons suisses), les comtés
américains (USA-CA), et d'autres — suivis en **contacté / confirmé / validé**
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
