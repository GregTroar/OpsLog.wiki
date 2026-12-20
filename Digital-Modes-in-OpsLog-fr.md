# Modes numériques dans OpsLog

> 🇬🇧 This page in English: **[Digital Modes in OpsLog](Digital-Modes-in-OpsLog)**

OpsLog a ses propres modes numériques : **FT8 / FT4 / FT2**, **RTTY**, **PSK31 /
63 / 125** et **WSPR**, décodés et émis sur l'audio de la radio sans aucun autre
logiciel. Cette page parle de ces modes intégrés. Pour faire tourner WSJT-X,
JTDX ou MSHV à côté d'OpsLog, voir
[Modes numériques et GridTracker](Digital-Modes-and-GridTracker-fr).

---

## L'onglet Digital

Le menu **Digital** ouvre un seul onglet, **Digital**, pour tous les modes. Il
n'en tient qu'un à la fois, choisi dans la liste des modes en haut à gauche :
**FT8, FT4, FT2, WSPR, RTTY, PSK, SSTV**.

**Seul le mode à l'écran tourne.** Ils se partagent la carte son et l'émetteur,
donc :

- choisir WSPR, RTTY ou PSK **met en pause le décodeur FT** et arrête son
  émetteur ; revenir en FT8 le relance, avec une liste vide ;
- WSPR, RTTY et PSK n'écoutent que tant que leur panneau est à l'écran, et
  s'arrêtent quand l'onglet est fermé.

Choisir un mode déplace aussi la radio :

| Choix | La radio va sur |
|---|---|
| FT8 / FT4 / FT2 | la fréquence de ce mode sur la bande où tu es (FT8 sur 80 m passé en FT4 va sur 3,575) |
| WSPR | la fréquence WSPR de la bande, en mode data |
| RTTY | le mode RTTY |
| PSK | la fréquence PSK31 de la bande |

Le menu propose aussi la liste **Decodes FT**, la **FT Map** et les **Carrés
locator**, tous alimentés par les mêmes décodages.

### Dans la vue principale

La vue principale peut accueillir ce même onglet comme volet : **Réglages →
Général → Vue principale**, volet **Digital**. Il bascule d'un mode à l'autre
sur place, comme l'onglet. Il existe aussi des volets **RTTY** et **WSPR**, un
mode chacun.

---

## Réglages → Modes numériques

Une seule page de réglages pour les quatre modes. Le groupe **Carte son**
s'applique à tous :

| Réglage | Ce qu'il fait |
|---|---|
| **Entrée audio** | l'audio du récepteur. Vide, c'est l'entrée *Depuis la radio* de **Réglages → Audio**. Avec une radio TCI ou un Icom en réseau, choisis **Radio (network audio)** |
| **Sortie TX** | où part l'audio d'émission. *Vers radio (réglages Audio)* prend celle de **Réglages → Audio** |
| **Canal TX** | Les deux, Gauche, Droite ou Mono, pour une interface qui ne prend qu'un côté |
| **PTT** | Auto, CAT (entrée data), Comme le manipulateur vocal, Aucun (VOX). Lequel choisir : [Quel PTT pour les modes numériques](Audio-and-Keyers-fr#quel-ptt-pour-les-modes-numériques) |
| **Garde-fou TX** | minutes sans que le QSO avance avant que l'émetteur se coupe. 6 par défaut, comme WSJT-X |

RTTY, PSK et WSPR émettent par la même sortie et le même PTT : une station qui
émet en FT8 depuis OpsLog émet dans les autres modes sans rien régler de plus.

Les deux autres groupes, **FT8 / FT4 / FT2** et **En CQ**, sont ceux du
décodeur FT et sont décrits plus bas.

---

## FT8, FT4 et FT2

Le décodeur et l'émetteur d'OpsLog, appelés **FT8 OpsLog** à l'écran. Il est
arrivé en 0.51.39 marqué **expérimental**. Il reçoit, émet et déroule la
séquence du QSO lui-même, comme WSJT-X.

### L'activer

1. **Réglages → Modes numériques → Décoder avec OpsLog**.
2. Règle l'entrée audio, la sortie TX et le PTT (ci-dessus).
3. Ouvre l'onglet **Digital** en FT8. Le bandeau **FT8 OpsLog** apparaît en
   haut de la liste des décodages FT, et ses décodages arrivent dans la liste
   sous le nom de logiciel **OpsLog**.

Le bandeau n'est pas là tant que le décodeur est éteint. Clique son titre pour
le replier sur sa ligne de commandes.

Aucun créneau n'est décodé quand la radio est en **CW, LSB ou AM**, ou posée
sur une fréquence WSPR. L'USB est décodé : beaucoup de stations font du FT8 en
USB tout simple.

### Le bandeau FT8 OpsLog

**La ligne de commandes :**

- **Mode** — FT8, FT4, FT2 (et WSPR, RTTY, PSK, qui changent l'onglet).
- **Sélecteur de fréquence** — chaque bande avec sa fréquence principale (point
  vert) et ses alternatives, pour les bandes de **Réglages → Listes → Bandes**.
  Un clic accorde la radio et règle le mode.
- **Activer TX** — allumé en rouge quand l'émetteur a le droit d'émettre.
- **CQ** — lance un CQ. La liste à côté ajoute un modificateur : **CQ DX, NA,
  SA, EU, AS, AF, OC, JA, POTA, SOTA, WWFF, TEST**.
- **Hound** — le mode Hound de WSJT-X, plus bas.
- **File d'attente** — les appelants font la queue quand tu lances CQ, plus
  bas.
- **Tune** — une porteuse de 10 s à la fréquence et au niveau TX, pour régler
  l'ampli et le coupleur. Appuie à nouveau, ou sur **Stop**, pour l'arrêter.
- **Niveau TX par bande** — automatique : chaque bande retient le dernier niveau
  réglé dessus et le retrouve quand tu y reviens. Une bande jamais réglée garde le
  curseur tel quel. Réglages → Modes digitaux liste les niveaux retenus, pour les
  modifier ou les retirer.
- **Effacer DX** — vide la case DX et remet la séquence sur le CQ.
- **Pair/1re / Impair/2e** — la période dans laquelle tu émets.
- **TX = RX** — la fréquence audio TX suit la RX. Le même réglage que *La
  fréquence TX suit la RX* dans les Réglages, mis ici parce qu'on l'active et
  le coupe toute la soirée.

**La ligne des niveaux :**

- **Début** et **Largeur** — la bande audio affichée et décodée, jusqu'à
  5000 Hz (le Start et le BW de MSHV).
- **Puissance TX** — en dB, de 0 à -40, par pas de 0,1 dB à la molette. On
  peut la bouger pendant une émission.
- **Niveau RX** et **Gain RX** — le vumètre, et un gain de ×0,1 à ×10.
  **Auto** ajuste le gain pour tenir le niveau vers 59 dB ; désactivé par
  défaut.
- **Horloge** — l'écart de l'horloge du PC avec les stations entendues (voir
  [L'horloge](#lhorloge)).

**La chute d'eau**, avec le spectre en dessous : la barre verte est là où tu
reçois, la rouge là où tu émets. **Clic gauche** déplace la RX, **clic droit**
la TX, **Ctrl+clic** les deux. Fais glisser la poignée dessous pour changer la
hauteur ; un double-clic sur la poignée la remet par défaut.

**Le QSO** : l'indicatif du DX, son locator, le report que tu envoies (et celui
reçu), puis les six messages **TX1 à TX6**, celui qui part ensuite coché.
Chaque message se modifie ; vidé, il est regénéré.

### Répondre et lancer CQ

**Double-clique un décodage** dans la liste pour y répondre. La réponse part
dans l'autre période, et la séquence se déroule toute seule jusqu'au RR73 ou au
73. Le QSO terminé est enregistré comme un contact WSJT-X (voir
[Bases du log](Logging-Basics-fr)).

**Coche TX2 avant le double-clic** pour répondre directement avec le report,
sans TX1 : le DX a déjà ton indicatif, et TX1 rallongerait le QSO d'une
période.

Pour arrêter :

- **Stop** dans le panneau des décodages coupe l'émission tout de suite.
- Le **Garde-fou TX** coupe l'émetteur après ses minutes sans progrès.
- **Abandonner une station muette après N envois** (En CQ) : ne joue que
  quand tu lances CQ. Une station que *tu* appelles n'est pas lâchée par ce
  réglage — une expédition répond à son rythme.

Comme les décodages arrivent sous le nom de logiciel **OpsLog**, tout ce qui
marche sur les décodages de WSJT-X marche dessus aussi : les couleurs, le badge
« pour toi », les spots sur le panadapter et l'**appel automatique** (voir
[L'appel automatique](Digital-Modes-and-GridTracker-fr#lappel-automatique)).

### Split, Hound et file d'attente

**Split** (Réglages → Modes numériques), comme dans WSJT-X :

| Choix | Ce qui bouge |
|---|---|
| **Aucun** | rien : la tonalité part là où tu l'as mise |
| **Radio (Rig)** | le VFO d'émission prend le décalage, avec le split armé sur la radio. Si la radio refuse, c'est Fake It qui est utilisé |
| **Fake It** | le VFO bouge par pas de 500 Hz le temps de l'émission pour que la tonalité reste entre 1500 et 2000 Hz, puis revient. Cela garde toute la puissance pour une barre TX à 200 ou 2800 Hz, sur le flanc du filtre d'émission |

**Hound** sert pour une expédition en Fox/Hound : le Fox est appelé au-dessus de
1000 Hz, ton R+report part là où le Fox t'a appelé, et son RR73 clôt le QSO.
Hound se coupe tout seul une fois le QSO avec le Fox enregistré — la station
suivante est très probablement une station ordinaire.

**File d'attente**, en CQ : chaque station qui appelle pendant un QSO est
gardée et contactée à son tour, premier arrivé premier servi, puis selon
l'**Ordre des appelants** des Réglages entre celles qui ont appelé dans le même
créneau. La liste s'affiche sous la ligne de commandes, dans l'ordre où elle
sera servie.

### Réglages du décodeur

**Réglages → Modes numériques**, groupe **FT8 / FT4 / FT2** :

| Réglage | Par défaut | |
|---|---|---|
| **Décoder avec OpsLog** | désactivé | allume le décodeur et son émetteur |
| **Profondeur de décodage** | Profonde | Rapide, Normale ou Profonde (la profondeur de MSHV) |
| **Décodage AP (mon indicatif, celui du DX)** | désactivé | le décodeur connaît ton indicatif et celui du DX. Les décodages ainsi aidés portent **a1** à **a6**, comme dans WSJT-X |
| **Le mode suit le plan de bandes** | activé | sur un QSY vers un segment qui nomme FT8, FT4 ou FT2, le décodeur suit : 14,074 c'est FT8, 14,080 FT4 |
| **La fréquence TX suit la RX** | désactivé | le même que le TX = RX du bandeau |
| **Split** | Aucun | ci-dessus |

Groupe **En CQ** :

| Réglage | |
|---|---|
| **Ordre des appelants** | quel appelant est pris en premier : Off (dans l'ordre décodé), Meilleur S/N (par défaut), Plus lointain |
| **Message spécial : le RR73 donne aussi son report au suivant** | la ligne d'expédition, comme l'envoie MSHV |
| **Abandonner une station muette après N envois** | 0 = jamais |
| **Ne répondre qu'à ceux qu'on appelle** | CQ NA, SA, EU, AS, AF, OC, AN : seul ce continent est servi. CQ JA : seul le Japon |
| **TX sur le créneau libre que PSK Reporter trouve chez le DX** | quand tu appelles un DX, TX1 part là où sa bande passante est libre. Demande l'analyse PSK Reporter activée (**Réglages → DXHunter**) |
| **Aussi en CQ, pour la station qui nous répond** | pareil pour une station qui répond à ton CQ. Demande PSK Reporter sur toute la bande |
| **Envoyer mes décodages à PSK Reporter** | les stations entendues par le décodeur d'OpsLog, toutes les 5 minutes. WSJT-X et MSHV envoient les leurs |

Le bas de la page montre le dernier créneau : *Dernier créneau 143015 : 23
décodages (850 ms)*.

### ALL.TXT

Chaque décodage et chaque émission sont écrits dans `data/ft/ALL_AAAA_MM.TXT`,
au format ALL.TXT de WSJT-X ligne pour ligne — JTAlert, GridTracker ou tes
propres scripts peuvent donc le lire. Un fichier par mois, pour qu'il ne
devienne jamais le fichier de plusieurs gigaoctets qu'est celui de WSJT-X. Où se
trouve `data/` : [Réglages et données](Settings-and-Data-fr).

### GridTracker avec le décodeur intégré

GridTracker peut suivre le décodeur intégré comme il suit WSJT-X. Dans
**Réglages → Connexions**, ajoute une ligne sortante **Relayer le flux WSJT-X**
qui pointe sur le port de GridTracker : les décodages d'OpsLog y partent comme
des paquets WSJT-X, toute la bande.

Le **clic pour appeler** et le **Halt Tx** de GridTracker pilotent alors le
décodeur intégré. GridTracker répond à l'adresse d'où viennent les paquets, et
OpsLog garde ce socket ouvert et le lit.

Un QSO terminé par le décodeur intégré part sur la même ligne, comme WSJT-X
envoie les siens (QSO Logged et Logged ADIF) : GridTracker marque la station
comme contactée.

### L'horloge

Le FT8 demande une horloge de PC à environ une seconde près de celle des
autres. OpsLog mesure l'écart d'après les décodages (le DT des stations
entendues), le corrige, et fait émettre sur l'heure corrigée. **Horloge** dans le
bandeau affiche la correction. Au-delà de 1 s, remets le PC à l'heure.

### Quand un décodage manque : `data/ftlive-dump`

Un outil de diagnostic, pas un réglage. **Crée** un dossier nommé
`ftlive-dump` dans le dossier `data/` et OpsLog y écrit l'audio de chaque
créneau en WAV, tel que le décodeur l'a reçu (`aammjj_hhmmss_FT8.wav`, le
nommage de WSJT-X). Les 40 derniers sont gardés. Mets-les à côté des
enregistrements de WSJT-X pour les mêmes créneaux pour comparer. Supprime le
dossier pour arrêter.

---

## RTTY

**Onglet Digital → RTTY.** Une chute d'eau pour s'accorder, le texte décodé, et
un émetteur avec macros. Choisir RTTY met la radio dans son mode RTTY.

### Deux décodeurs

| Décodeur | Lit |
|---|---|
| **Décodeur OpsLog** | toutes vitesses et tous shifts : 45,45, 50, 75, 100 bauds ; 170, 200, 425, 850 Hz |
| Décodeur neuronal **DeepRTTY** | **45,45 bauds / 170 Hz seulement** |

À 45,45 bauds / 170 Hz les deux tournent, et les deux boutons choisissent celui
qui remplit le texte. À toute autre vitesse ou shift, DeepRTTY est grisé et
c'est le décodeur d'OpsLog qui sert. DeepRTTY (licence MIT, github.com/e04) est
téléchargé une fois, au premier usage, dans le dossier de données.

La **vitesse** et le **shift** se règlent dans le panneau et valent aussi pour
l'émission.

Les indicatifs dans le texte sont **cliquables** : un clic remplit la saisie.

### S'accorder : mark, Inv et AFC

L'étiquette à côté des commandes affiche *mode radio · tonalité mark · mark
haut / bas*. La paire par défaut est **2125 / 2295 Hz**.

**C'est le mode CAT qui décide quelle tonalité est le mark.** Le mode RTTY d'une
radio est de la LSB en dessous (mark bas) ; son jumeau « -R » et tout mode data
en USB mettent le mark en haut. OpsLog lit le mode, donc **Inv** (inverser mark
et space) ne sert que pour une radio qui fait l'inverse, ou une station qui
émet inversé.

- **Clic ou glisser** sur l'échelle ou la chute d'eau : le curseur mark/space
  se déplace et le décodeur écoute là ; la radio ne bouge pas.
- **Double-clic** sur l'échelle : retour à 2125 / 2295.
- **Maj+clic** sur un signal : c'est la **radio** qui se cale dessus, pour que
  le signal tombe sur la paire RTTY de la radio et dans son filtre. Il faut le
  CAT et un mode qui dit dans quel sens aller ; sinon c'est le curseur qui
  bouge.
- **AFC** : une fois par seconde, le curseur suit les deux tonalités du signal,
  à 100 Hz près. Seulement sur un signal bien au-dessus du bruit, jamais en
  émission ni pendant que tu fais glisser.
- Le bouton de **largeur** bascule la vue entre un zoom sur la paire et
  l'ensemble 0–3 kHz.

### Émettre

- **AFSK / FSK** — OpsLog joue les tonalités, ou la radio en mode RTTY les
  fabrique à partir d'une ligne commutée. Le FSK est décrit dans
  [RTTY : AFSK ou FSK](Audio-and-Keyers-fr#rtty--afsk-ou-fsk).
- **Niveau audio TX** — pour l'AFSK, en dB sous la pleine échelle (-10 dB par
  défaut).
- La case de texte : **Entrée** émet, **Échap** arrête.
- **Macros F1 à F12**, modifiées avec **Modifier les macros**. Elles prennent
  les variables des macros CW (`<MY_CALL>`, `<CALL>`, `<NAME>`, `<STX>`…,
  listées sous l'éditeur), plus `<CR>` pour un retour à la ligne, `<CLEAR>`
  pour vider l'écran de réception et `<LOGQSO>` pour enregistrer le contact.

**Échap** et les **touches F** marchent depuis n'importe où dans la fenêtre tant
que le panneau est à l'écran, pas seulement dans sa case de texte.

---

## PSK31, PSK63, PSK125

**Onglet Digital → PSK.** Choisir PSK amène la radio sur la fréquence PSK31 de
la bande.

- **La chute d'eau** couvre 200–3000 Hz. **Chaque signal y est décodé en même
  temps**, une ligne chacun, dans la liste **Signaux** à côté du texte :
  fréquence, qualité du signal (**Q**), indicatif, dernier texte.
- **Clique un signal** — dans la chute d'eau ou la liste — pour le lire et y
  répondre : le PSK s'émet là où il se reçoit, la fréquence du signal est donc
  ta fréquence d'émission.
- **Vitesse** : PSK31, PSK63 ou PSK125. C'est aussi le mode dans lequel le QSO
  est enregistré.
- **Sélecteur de fréquence** : la fréquence PSK31 de chaque bande ; PSK63 et
  PSK125 sont juste à côté.
- **Niveau audio TX**, la case de texte (Entrée émet, Échap arrête) et les
  **macros F1 à F12**, comme en RTTY. Dans les macros, `<CR>` est un retour à
  la ligne et `<LOG>` enregistre le QSO ; `*` est ton indicatif et `!` le sien.
- **Émission à la frappe** (la case au-dessus du texte) : chaque touche part à
  l'antenne pendant la frappe, et la porteuse reste en l'air entre deux
  touches, en inversions d'attente, pour que le correspondant reste accroché.
  **Entrée** envoie un retour à la ligne, **Envoyer** termine l'émission une
  fois le texte parti, **Échap** coupe tout de suite. Une macro s'ajoute à
  l'émission et la termine, sauf si elle contient `<HOLD>`. Le retour arrière
  efface aussi chez le correspondant.

---

## SSTV (réception)

**SSTV**, dans le menu Digital ou la liste des modes, reçoit les images en télévision à balayage lent. Le choisir met la radio sur la fréquence d'appel SSTV de la bande, dans sa bande latérale (LSB sur 80/40 m, USB au-dessus, 145.800 FM pour l'ISS) ; le bouton de fréquence du panneau les liste toutes. Le son vient de la même carte que les autres modes.

- **Modes :** Martin M1/M2, Scottie S1/S2/DX, Robot 36/72, PD50/90/120/160/180/240/290, Wraase SC2-180.
- **Auto (VIS) :** l'en-tête envoyé avant chaque image donne le mode et démarre la réception. Décoché, un VIS démarre toujours l'image, mais dans le mode choisi dans la liste.
- **Forcer :** pour une image dont l'en-tête a été manqué. En Auto, le mode est reconnu à l'espacement des tops de synchro et l'image est relue depuis sa première ligne encore en mémoire (environ une minute) ; sinon le mode choisi est utilisé.
- En Auto, une image dont l'en-tête s'est perdu dans le QRM démarre aussi d'elle-même après une douzaine de tops de synchro réguliers.
- **Pente auto :** redresse une image penchée parce que l'horloge de la carte son de l'émetteur (ou la vôtre) est légèrement fausse. Le panneau affiche la correction en ppm.
- **Réduction du bruit :** lisse un peu chaque ligne ; utile sur les images faibles.
- **Correction fréquence :** lit l'image par rapport au ton de synchro mesuré, si bien qu'un signal décalé de quelques dizaines de Hz garde ses couleurs.
- La cascade marque 1200 Hz (synchro), 1500 Hz (noir), 1900 Hz et 2300 Hz (blanc) : un signal bien calé tient entre les repères.

Chaque image reçue est enregistrée en PNG dans `data/sstv`, avec un journal (date, mode, fréquence).

## SSTV (émission) — très expérimental

La section **Émission** du panneau SSTV compose l'image et l'envoie. L'aperçu est dessiné à la taille exacte du mode choisi : ce qu'on voit est ce qui part.

- **Modèles :** autant qu'on veut (deux pour commencer, *CQ* et *Reply*), choisis dans la liste, renommés dans la case à côté, dupliqués ou supprimés par les boutons.
- **Fond :** une image du disque, la dernière image reçue, ou une couleur unie.
- **Textes :** *Texte* en ajoute un ; un clic dessus pour le modifier (taille, couleur, contour, gras), puis on le fait glisser à sa place. Le contour garde un texte lisible sur une photo une fois passé par la bande.
- **Variables :** celles des macros de la saisie — `<CALL>`, `<MY_CALL>`, `<STX>` (report envoyé), `<NAME>`, `<GRID>` — plus `<DATE>`, `<UTC>` et `<MODE>`. Elles sont remplies au moment d'émettre, avec le QSO en cours.
- **Son image :** cochée, la dernière image reçue est incrustée dans la vôtre, la réponse classique. On la fait glisser à sa place ; le curseur règle sa taille.
- **Mode :** les six modes courants d'abord (Martin M1, Scottie S1, Scottie DX, Robot 36, PD90, PD120), tous les autres sous *Autres modes*.
- **Niveau** règle le son envoyé à la radio. **ID** (Aucun par défaut) envoie votre indicatif après l'image : **CW** en morse à la vitesse réglée à côté (20 mots/min au départ), lisible à l'oreille ou par n'importe quel décodeur CW ; **FSK**, que MMSSTV et QSSTV affichent sous l'image.
- **Émettre** passe la radio en émission comme les autres modes numériques (même sortie, même PTT), avec une barre de progression ; **Arrêter** coupe.

## WSPR

**Onglet Digital → WSPR.** Un récepteur, une balise et les stations entendues.
Choisir WSPR, ou une bande dans le sélecteur de fréquence du panneau, met la
radio sur la fréquence WSPR de la bande (les valeurs par défaut de WSJT-X) dans
son mode data.

Le récepteur ne tourne que tant que le panneau est à l'écran. La chute d'eau
garde trois minutes, un créneau entier de deux minutes et plus.

### La balise

| Commande | |
|---|---|
| **Activer TX** | la balise émet sur une partie des créneaux |
| **TX suivant** | le prochain créneau est une émission (allume Activer TX) |
| **Tune** | une porteuse à la fréquence TX pendant 30 s au plus ; à nouveau pour arrêter |
| **Stop** | termine une émission tout de suite |
| **TX %** | la part des créneaux émis, 20 % par défaut. Jamais deux de suite sauf au-dessus de 50 % |
| **Puissance** | la puissance annoncée par le message, en dBm (37 dBm par défaut), avec sa valeur en watts |
| **TX Hz** | le centre audio de l'émission, de 1410 à 1590 Hz |
| **Niveau** | le niveau audio TX, en dB sous la pleine échelle |
| **Locator 6 car. (2 messages)** | par défaut le locator à 4 caractères part en un message ; ceci en ajoute un second qui porte le locator à 6 caractères |
| **Ampli en Operate** | permet à la balise de sortir l'ampli du standby. Désactivé par défaut : une balise tourne sans ampli, et un ampli en standby y reste |

Une émission démarre une seconde après le début de son créneau. Quand le
panneau s'ouvre au milieu d'un créneau, ce créneau-là est écouté.

### Saut de bande

Coche **Saut de bande**, puis **Planning** : des plages **De (UTC)** → **À
(UTC)** avec une **Bande** chacune (**Ajouter une plage**). Une fin avant le
début passe par minuit. À chaque créneau, la radio va sur la bande que nomme le
planning. Le planning suit des plages horaires UTC, pas les périodes de
greyline de WSJT-X.

### Envoi, Entendus et M'entendent

**Envoyer les spots à wsprnet** transmet les décodages de chaque créneau à
wsprnet.org. Un créneau où rien n'est entendu envoie un statut à la place, pour
que la carte te montre quand même à l'écoute.

Deux listes, chaque colonne se trie d'un clic sur son en-tête :

- **Entendus** — les stations que tu décodes : fréquence, dérive, indicatif,
  pays, locator, dBm.
- **M'entendent** — les stations qui ont décodé **ta** balise ces six dernières
  heures (depuis wspr.live, rafraîchi au plus toutes les 90 s) : récepteur,
  pays, locator, distance, dBm, avec ton meilleur DX.

---

## Apparenté

- [Modes numériques et GridTracker](Digital-Modes-and-GridTracker-fr) —
  WSJT-X, JTDX, MSHV et GridTracker à côté d'OpsLog, l'appel automatique, le
  tableau des décodages FT
- [Audio et manipulateurs](Audio-and-Keyers-fr) — le PTT des modes numériques,
  le RTTY en FSK, les radios sans carte son ici
- [Connexions](Connections-fr) — la ligne de relais pour GridTracker
- [Bases du log](Logging-Basics-fr) — comment un QSO décodé est enregistré
