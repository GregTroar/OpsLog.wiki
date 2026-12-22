# Audio et manipulateurs

> 🇬🇧 [Audio and Keyers](Audio-and-Keyers)

## Le manipulateur CW

Un manipulateur CW avec des **macros** sur les touches de fonction (F1–F9 ; les
emplacements vides sont masqués). Le **moteur** du manipulateur se choisit
(Réglages → Manipulateur CW) :

- **WinKeyer** — K1EL WK1/2/3 sur un port COM. Le journal nomme la génération
  détectée, et une trace octet par octet peut être activée pour les rapports de
  bug.
- **Port série (DTR=CW / RTS=PTT)** — OpsLog manipule la CW en basculant
  lui-même une ligne de contrôle série, la méthode matérielle que N1MM et
  WSJT-X utilisent avec un Yaesu SCU-17 ou une interface de manipulation
  générique. Pas besoin de WinKeyer. Choisis le port COM, la ligne qui porte la
  CW, et *Inverser la manipulation* pour les interfaces qui manipulent à
  l'envers. C'est aussi le moteur d'un **FTDX10** (dont le CAT refuse `KY`), sur
  le second port COM de la radio.
- **Icom** — le keyer interne de la radio en CI-V (commande `0x17`), sans
  matériel supplémentaire, sur le port CAT déjà défini dans Réglages → CAT.
  Fonctionne aussi sur la liaison distante. (Mets le break-in sur SEMI/FULL,
  sinon la radio manipule le sidetone mais reste en réception.)
- **FlexRadio (CWX)** — manipule la CW directement sur la connexion SmartSDR,
  avec frappe anticipée et correction en cours d'envoi. Mets une slice en CW, et
  le **break-in doit être actif** sinon rien n'est émis. Un client graphique
  Flex (SmartSDR, AetherSDR, Maestro) ne fait entendre que la CW qu'il manipule
  lui-même : le CWX d'OpsLog est muet dans ton casque. Coche **Jouer le CW
  envoyé sur ce PC** pour l'entendre, sur la sortie et au volume choisis. Il
  suit la vitesse et la tonalité de la radio ; le panneau du manipulateur a son
  bouton marche/arrêt et son curseur de volume sous la main.
- **Yaesu (keyer radio)** — le keyer interne de la radio en CAT (`KY`), pour la
  famille FTDX101 / FT-991A / FT-710. Voir [Yaesu](Yaesu-fr).
- **Kenwood / Elecraft** — la commande `KY` sur la liaison CAT. C'est celui d'un
  **K3/K4**, dont l'unique port USB *est* le port CAT.
- **TCI** — le keyer à macros de la radio sur la liaison déjà ouverte. La radio
  sait interrompre un message mais pas en effacer la fin, donc **pas de
  correction en frappe anticipée** sur ce moteur.
- **Hamlib rigctld** — avec le backend CAT *Hamlib rigctld* : le texte part vers
  rigctld (`send_morse`), qui manipule la radio avec son propre keyer. Cela
  marche aussi pour une station distante que rigctld relaie par internet. La
  vitesse suit, et Échap arrête le message. Une radio dont le pilote Hamlib n'a
  pas de keyer répond « non disponible », et OpsLog affiche l'erreur.

Chaque moteur qui passe par le keyer de la radio réutilise la connexion CAT :
rien d'autre à câbler — mais le backend CAT doit correspondre : la CW Icom exige
le backend Icom, le CWX exige FlexRadio, et ainsi de suite. OpsLog le dit s'ils
ne sont pas d'accord.

Sur les keyers de radio, **seule la vitesse** se règle depuis OpsLog (le KEY
SPEED de la radio). Poids, ratio, sidetone et mode paddle sont des réglages de
la radio.

La **trace du manipulateur** écrit dans le journal de diagnostic chaque octet
échangé avec un WinKeyer. Les jeux de commandes WK1 / WK2 / WK3 diffèrent, et
c'est la trace qui montre quelle commande ton microprogramme a lue autrement.
Active-la, reproduis le problème, envoie le journal — elle se désactive
d'elle-même au prochain démarrage.

**ÉCHAP** arrête la CW sur le moteur actif, quel qu'il soit ; taper un indicatif
interrompt une macro en cours. `<LOGQSO>` dans une macro enregistre le contact
exactement à cet endroit. L'**appel automatique** répète un CQ avec la pause que
tu règles, mesurée *après* le message.

### Deux jeux de macros : courant et concours

Chaque touche F porte **deux messages**. L'éditeur de macros a trois colonnes :
le libellé, le texte **Normal** et le texte **Concours**.

Pendant une session de concours (l'interrupteur *Actif* de l'onglet Contest),
chaque touche envoie son texte **Concours**. Le reste du temps, elle envoie le
normal. Rien à ressaisir au début du concours, rien à remettre en place après.

**Une case concours vide veut dire « pas de version spéciale pour celle-ci »**,
pas « n'envoie rien ». Remplis les trois qui changent vraiment — le CQ, le
report, le TU — et laisse les neuf autres : elles continuent d'envoyer ce
qu'elles ont toujours envoyé.

Un couple typique :

| | Normal | Concours |
|---|--------|----------|
| **F1** | `CQ CQ DE <MY_CALL> <MY_CALL> K` | `CQ TEST <MY_CALL>` |
| **F2** | `<CALL> UR <STX> <STX> BK` | `<CALL> <STX>` |
| **F3** | `BK 73 TU <LOGQSO>` | `TU <MY_CALL> <LOGQSO>` |

Cela vaut pour tout ce qui déclenche une macro : le panneau du manipulateur, la
carte de station, les touches F1 à F12, l'ESM ci-dessous et la boucle d'appel
automatique. Une case remplie pour le concours seulement apparaît pendant le
concours et reste cachée en dehors.

Deux variables sont faites pour ça : **`<CONT_TX>`**, c'est l'échange que tu
envoies sur ce contact — le numéro de série courant, à trois chiffres comme il
part, ou ton échange fixe — et **`<CONT_RX>`**, ce que tu as saisi dans Rcv.
`<CONT_TX>` est la même chaîne que la case Snt du bandeau de saisie : le Morse et
l'écran ne peuvent pas annoncer deux numéros différents.

### ESM — Entrée envoie le message

À la façon de N1MM, pour la CW (Réglages → Manipulateur CW). Avec le keyer
actif, **Entrée** envoie une macro selon l'étape du QSO au lieu d'enregistrer :
indicatif vide → F1 (CQ) ; indicatif saisi → F2 (report), le focus passe au
RST ; Entrée dans le RST → F3 (TU), qui enregistre si la macro contient
`<LOGQSO>`.

### Vitesse, démarrage et clavier

Réglages → Manipulateur CW contient aussi :

- **Connecter le manipulateur au démarrage d’OpsLog** — le WinKeyer ou le
  keyer série monte avec le programme au lieu d'attendre d'être connecté à la
  main.
- **Suivre la vitesse du correspondant (décodeur CW)** — le manipulateur émet
  à la vitesse que le [décodeur CW](#décodeur-cw) lit chez le correspondant,
  **plus les WPM réglés à côté** (négatif = plus lent) : entendu à 27 avec +3,
  tu émets à 30. Il n'agit qu'en CW, jamais pendant que tu émets, par WPM
  entier et au plus une fois toutes les 3 secondes, pour que la vitesse ne
  tremble pas à chaque lettre. **Contest : seulement en S&P, pas en RUN** garde
  ta propre vitesse pendant que tu lances appel.
- **Alt+K** passe de l'indicatif à la case de texte CW du manipulateur et
  inversement, comme dans N1MM et Win-Test — du texte libre dans un pile-up
  sans la souris. Un WinKeyer encore éteint est d'abord connecté.
- **Clé basée (maintenir)**, sur le moteur port série — maintient la ligne de
  manipulation tant que le bouton est enfoncé. Un keyer série qui se connecte
  et ne manipule rien peut venir de la mauvaise ligne, de la polarité, du menu
  PC KEYING de la radio ou du câble : regarde le voyant TX de la radio en
  changeant un seul de ces points. Elle se relâche quand tu lâches le bouton,
  et le keyer la relâche de lui-même après dix secondes de toute façon.

**Outils → Les manipulateurs suivent le mode (SSB → vocal, CW → CW)** ouvre le
manipulateur vocal et masque le manipulateur CW quand la radio passe en phonie,
et l'inverse en CW. Il n'agit qu'à un changement de famille : tu peux toujours
ouvrir l'un ou l'autre à la main ensuite ; les modes numériques n'y touchent
pas.

### Quand le port COM du manipulateur est refusé

Windows n'ouvre un port COM que pour un programme à la fois. Quand on donne au
WinKeyer ou au keyer série le **port CAT**, ou le **port PTT séparé** du CAT
(Réglages → CAT), OpsLog nomme désormais ce réglage au lieu d'un simple « accès
refusé ». Une radio à deux ports COM manipule la CW sur **l'autre** : sur un
Yaesu, le port **Enhanced** est le CAT et le port **Standard** porte la ligne de
manipulation CW — ne mets donc pas aussi le PTT séparé du CAT sur le port
Standard.

## Décodeur CW

Le bouton oreille de la barre d'outils l'allume et l'éteint. Une ligne sous les
notifications affiche le texte décodé ; la lettre la plus récente reste vers le
milieu de la ligne. Les indicatifs y sont **cliquables** : un clic remplit la
saisie et lance la recherche, rien n'est émis. La vitesse (wpm) s'affiche au
bout de chaque ligne, vide quand le signal est trop faible pour être chronométré.

Il ne tourne qu'en **CW** : dans tout autre mode la ligne se masque et le
décodeur s'arrête, et les deux reviennent au prochain passage en CW. Sans CAT,
il tourne toujours.

Le moteur est **DeepCW**, un réseau de neurones entraîné sur du vrai CW (licence
MIT, github.com/e04/deepcw-engine). Il est téléchargé une fois, au premier usage
(15 Mo), dans le dossier de données. Il copie proprement jusque vers -6 dB dans
2,5 kHz.

**Entrée audio** (Réglages → Décodeur CW) : laisse *Depuis la radio* pour
prendre l'audio du récepteur réglé dans Réglages → Audio, ou choisis le
périphérique, par ex. *DAX RX 1* sur une Flex. Pas *DAX IQ* : c'est de l'IQ, pas
de l'audio, et ce n'est pas proposé. La tonalité doit être **entre 400 et
1200 Hz**.

**Mode** — dans Réglages → Décodeur CW, ou dans la liste au bout de la ligne
du décodeur, pour qu'un contest passe de l'un à l'autre sans ouvrir les
réglages :

- **Une station** — le modèle complet sur la station écoutée. La copie la plus
  profonde ; le bon choix derrière un filtre étroit.
- **Plusieurs stations** — chaque signal CW de la bande passante audio a sa
  ligne, marquée de sa tonalité (jusqu'à quatre), dans le widget **CW —
  plusieurs stations** (bouton à côté de l'oreille) ; la bande garde une ligne,
  la plus récente. Ouvre le filtre pour lui
  donner de quoi séparer.
- **Pile-up (IQ radio : Flex, TCI)** — OpsLog demande l'IQ à la radio (une
  FlexRadio, sans le driver DAX, ou une radio TCI) et décode une fenêtre à côté du DX, par défaut **de +0,5 à +6,5 kHz** ;
  des valeurs négatives regardent en dessous, et **seulement en split**. Chaque
  appelant a sa ligne avec sa fréquence dans le widget, et la bande affiche la
  station écoutée (**DX**) avec, au bout, l'endroit où le DX écoute. Quand une
  station de la fenêtre envoie **5NN / 599 / TU**, c'est celle que le DX vient de
  contacter : la ligne *Le DX écoute ≈ 14027,20 kHz* dit où il écoute. Mets la
  radio en **split**, le DX sur la tranche de réception. Avec le bouton **599**
  du panneau allumé, ta fréquence d'émission suit ces reports, plus son
  offset — voir [FlexRadio](FlexRadio-fr) (*Chasser le pile-up*) ; plus besoin
  de SDC. Si le panadapter n'a pas de canal DAX IQ, OpsLog lui donne le canal 1.
- **Skimmer (tout le panadapter : Flex, TCI)** — un skimmer de contest. L'IQ
  de la radio (48 kHz autour du centre du panadapter) est découpé en huit
  fenêtres de décodage, et chaque station CW copiée en train de donner son
  indicatif devient un **spot** : sur la carte de bande, dans la liste du
  cluster et, quand OpsLog dessine les spots sur la radio, sur le panadapter —
  dans la couleur propre au skimmer, avec la vitesse dans le commentaire
  (*CW 28 WPM skimmer*). Ils sont spotés « de » ton propre indicatif et jamais
  envoyés à un cluster. Pendant un contest, une station déjà contactée sur la
  bande est marquée **DUPE**. Le bouton **CQ** de la ligne du décodeur (ou
  *Seulement les stations qui appellent CQ / TEST* dans les réglages) ne garde
  que les stations qui lancent appel ; éteint, chaque station entendue donnant
  son indicatif est spotée. *skim* sur la ligne compte les stations mises sur
  la carte de bande.

**Enregistrer une minute d'IQ.** En Pile-up et en Skimmer, le bouton rond de la
ligne du décodeur enregistre une minute d'IQ brut de la radio — en split ou
non — pour rejouer un pile-up que le décodeur n'a pas su copier. Le bouton
dossier à côté ouvre l'endroit où le fichier est parti.

## Manipulateur vocal numérique (DVK)

Enregistre des messages vocaux **F1–F6** et émets-les. Règle les périphériques
audio, la méthode de PTT et les gains dans Réglages → Audio.

- Méthode de **PTT** : CAT (quel que soit le backend actif — tous prennent en
  charge le PTT), RTS, DTR, ou aucune (VOX).
- **L'audio du keyer arrive sur l'entrée DATA / USB** fait émettre avec la
  commande *data* de la radio au lieu de la commande ordinaire (Kenwood et
  Yaesu seulement — voir
  [Quel PTT pour les modes numériques](#quel-ptt-pour-les-modes-numériques)).
- L'**Auto CQ** répète un message étiqueté CQ sur un minuteur jusqu'à ce que tu
  l'arrêtes.
- Le DVK refuse d'émettre sur les modes non phonie — pas de parole en FT8.
- Un contrôle de **niveau des messages** (Réglages → Audio) attaque la radio au
  bon niveau même depuis un micro enregistré faiblement. Si la radio n'émet
  presque rien, vérifie son réglage d'entrée arrière (sur un FTDX10 : SSB MOD
  SOURCE = REAR).

## Keyer microHAM (Router)

Un keyer microHAM — microKEYER, MK2R/MK2R+, DigiKeyer… — joue ses **propres
mémoires** : phonie (DVK), CW et FSK. OpsLog les pilote par le **port de
contrôle** que microHAM Router ouvre comme port COM virtuel, le même canal que
N1MM et Win-Test. **Windows uniquement**, parce que Router l'est.

**Réglages → microHAM :**

- **Activer le contrôle microHAM** et le **Port de contrôle Router** (le port
  COM virtuel que Router attribue au canal CONTROL du keyer).
- **Pause boucle CQ (s)** — de 0 à 9 secondes entre deux répétitions d'un
  message en boucle.
- **Boutons de focus MK2R (SO2R)** — ajoute au widget les boutons de focus
  radio.
- **Noms des messages** — les libellés des neuf boutons.

Ces réglages valent pour toute la station, pas par profil : c'est le boîtier
posé sur le bureau. Router peut démarrer après OpsLog ; le port est retrouvé
tout seul.

Une fois activé, un bouton **microHAM** apparaît dans la barre d'outils et ouvre
le widget :

| Commande | Ce qu'elle fait |
|---|---|
| **1 – 9** | Joue cette mémoire. |
| **Stop** | Arrête le message en cours et vide la file. |
| **Boucle**, puis un message | Le répète avec la pause réglée plus haut — la boucle de CQ. Le bouton en boucle est mis en évidence. |
| **REC**, puis un message | Enregistre cette mémoire ; le bouton devient **Fin enreg.** |
| **Fn 1 – 8** | Applique une Function enregistrée dans Router. |
| **TX R1 / R2**, **RX R1 / R2 / ST** | Focus MK2R : quelle radio émet, laquelle tu entends, ou les deux en stéréo (avec la case SO2R cochée). |

**Router suit le mode.** La commande de lecture ne dit pas phonie, CW ou FSK :
Router joue la mémoire de son mode de keyer. Il n'apprend ce mode de la radio
que s'il tient lui-même la liaison CAT ; avec OpsLog sur le CAT, c'est donc
OpsLog qui le lui dit — SSB, AM et FM → phonie, CW → CW, RTTY → FSK, comme le
fait N1MM. Les modes numériques par carte son ne changent rien.

Une commande que Router refuse s'affiche au pied du widget.

## Quel PTT pour les modes numériques

**Réglages → Modes numériques → PTT** fait passer la radio en émission pour le
FT8/FT4, le RTTY, le PSK et le WSPR d'OpsLog. Kenwood et Yaesu ont **deux**
commandes CAT d'émission :

| Radio | Commande ordinaire | Commande data |
|---|---|---|
| Kenwood (TS-590, TS-890…) | `TX0` — micro de façade | `TX1` — ACC2 / USB |
| Yaesu (CAT natif) | `TX1` — celle de WSJT-X | `TX1` aussi depuis la 0.51.55 (c'était `MX1`, le MOX, qui commute le FTX-1 sur son micro) |
| Toutes les autres radios | un seul PTT, le même pour les deux | |

Les quatre choix :

- **Auto** — le PTT du manipulateur vocal s'il est en RTS ou DTR ; s'il est en
  CAT (ou pas réglé), la **commande data**.
- **CAT (entrée data)** — toujours la **commande data**.
- **Comme le manipulateur vocal** — exactement le PTT du manipulateur vocal
  (Réglages → Audio), y compris sa case *L'audio du keyer arrive sur l'entrée
  DATA / USB* : cochée = commande data, décochée = commande ordinaire.
- **Aucun (VOX)** — OpsLog ne commute pas, c'est le VOX de la radio.

**Le test PTT marche mais le FT8 n'émet pas** (ou émet sans puissance) : la
commande data ne convient pas à cette radio. Choisis **Comme le manipulateur
vocal** avec la case DATA / USB **décochée** — la commande ordinaire, comme
WSJT-X. Vu sur un Yaesu FTX-1.

Sur un Kenwood c'est l'inverse : la commande ordinaire ouvre le micro de
façade, garde **CAT (entrée data)** ou **Auto**.

## RTTY : AFSK ou FSK

Le sélecteur **AFSK / FSK** du panneau RTTY choisit comment part une émission.

- **AFSK** — OpsLog joue les deux tonalités vers la radio, réglée en USB-D ou
  en mode data. Le niveau TX se règle avec le curseur.
- **FSK** — la radio est dans son mode **RTTY** et fabrique le signal
  elle-même : son propre shift, son filtre RTTY étroit, aucun niveau audio ni
  ALC à régler. OpsLog ne fait que commuter son entrée FSK sur une ligne série.

En FSK, choisis le **port** et la **ligne** :

- **Port CAT** — la ligne du port que le CAT d'OpsLog tient déjà. C'est le
  choix pour une radio à un seul port USB, comme l'IC-7300.
- **Un port COM** — un port à lui : la sortie FSK d'une interface, ou le
  second port USB de la radio.
- **RTS ou DTR** — celle que le menu de la radio utilise pour le FSK : Icom
  *USB Keying (RTTY)*, Yaesu *RPTT / FSK* sur le port Enhanced ou Standard,
  Kenwood *COM FSK*.
- **Inverser** — à cocher si le correspondant reçoit du charabia.

Le PTT reste celui de **Réglages → Modes numériques → PTT**. Il ne peut pas
être RTS ou DTR sur le même port COM que la ligne FSK : passe le PTT en CAT.
La réception ne change pas — le décodeur lit toujours l'audio.

## Enregistrement audio des QSO

Capture continue en tampon tournant. À l'**enregistrement du QSO**, le contact
est sauvé dans un WAV/MP3 par QSO (`INDICATIF_AAAAMMJJ_HHMMSS`), avec les
secondes qui précèdent. Avec l'enregistrement automatique coupé, un **point
rouge** à côté de l'indicatif enregistre le contact à la main.

Un enregistrement peut être **rejoué à l'antenne** vers la station travaillée,
comme un message du manipulateur vocal — avec son **propre niveau**, distinct de
celui du manipulateur vocal (une sortie ligne de récepteur demande bien moins de
gain qu'un micro). Le bouton de lecture devient un bouton **stop** pendant
l'émission. Masqué en CW.

## Écoute de l'audio reçu

Réglages → Audio → **Écouter la radio** envoie l'audio reçu de la radio dans tes
haut-parleurs — le niveau s'applique en direct pendant que tu le glisses.
**Parler à la radio** met le PTT et envoie ton micro vers l'entrée audio de la
radio.

Le périphérique à nommer dépend de la façon dont la radio est connectée :

- **Radio USB** — son entrée et sa sortie « USB Audio CODEC ».
- **Icom en Ethernet, ou un SunSDR en TCI** — choisis **Radio (audio réseau)**.
  Il n'y a aucune carte son dans le chemin : l'audio voyage sur la liaison de la
  radio elle-même, dans les deux sens, et les deux mêmes boutons le pilotent.
  Voir [Icom distant par internet](Remote-Icom-over-the-Internet-fr) pour la
  configuration complète, y compris ce dont WSJT-X a besoin.

**Écouter** et **Parler** concernent tous les deux *ce* PC : « Depuis la radio »
→ « Écoute » pour entendre le poste à travers cet ordinateur, et ton propre micro
→ « Vers la radio ». Le premier n'émet rien, et ni l'un ni l'autre n'implique de
liaison distante. Parler est aussi le moyen de tester la carte son seule : si la
radio affiche de l'ALC et de la puissance pendant que tu parles, le codec et les
menus de la radio sont bons.

Avec une radio **TCI**, l'écoute ici n'est pas disponible : le flux TCI alimente
l'enregistreur de QSO, pas l'écoute. Écoute sur la radio elle-même.

Sur une **liaison distante**, les deux mêmes paires de périphériques signifient
des choses différentes aux deux bouts — sur le PC qui tient la radio, la liaison
utilise *Depuis la radio* / *Vers la radio*, la carte son du poste ; au poste
d'opération, qui n'a pas de radio, elle utilise *Écoute* et *Micro
d'enregistrement* comme n'importe quel autre programme là-bas. Voir
[Station distante](Remote-Station-fr).

## Les modes numériques quand la radio n'a pas de carte son ici

Si la radio est atteinte par le réseau — un Icom en Ethernet, un SunSDR en TCI,
ou une station distante — il n'y a **aucun périphérique audio Windows** vers
lequel un logiciel numérique puisse écrire. WSJT-X et ses cousins en ont besoin
d'un, donc un **câble audio virtuel** s'intercale :

1. Installe un câble audio virtuel.
2. Mets la **sortie de WSJT-X** sur ce câble.
3. Dans Réglages → Audio, choisis le **côté enregistrement du même câble** comme
   entrée numérique. OpsLog le diffuse vers la radio pendant que WSJT-X tient le
   PTT par la liaison CAT partagée ([Pilotage CAT](CAT-Control-fr)).
4. Pour la réception, pointe l'**entrée de WSJT-X** sur un *second* câble et mets
   **Écoute** dessus.

## Sur Linux et macOS

Tous les moteurs de manipulation et toutes les fonctions audio de cette page
marchent sur les trois plateformes — le WinKeyer, la manipulation par lignes
série DTR/RTS, les manipulateurs internes des radios, le keyer vocal,
l'enregistreur de QSO et l'écoute de la radio. Deux choses se
lisent autrement :

- **La carte son**, c'est WASAPI sur Windows, **CoreAudio** sur macOS et
  **PulseAudio / PipeWire** sur Linux. La liste des périphériques est celle du
  système, et le format fixe 16 kHz mono est le même partout. Sur Linux, sans
  serveur de son en route, les trois fonctions audio disent qu'elles ne le
  joignent pas et tout le reste marche normalement.
- **« Port COM »** veut dire `/dev/ttyUSB0` ou `/dev/ttyACM0` sur Linux et
  `/dev/cu.usbserial-…` sur un Mac. Sur macOS, prends l'entrée **`cu.`**, jamais
  la jumelle `tty.`. Sur Linux, il faut être dans le groupe `dialout` ou chaque
  port répond *permission denied*.

La première fois que quelque chose enregistre sur un **Mac**, macOS demande
l'accès au micro ; réponds oui, ou retrouve l'interrupteur plus tard dans
Réglages Système → Confidentialité et sécurité → Microphone. Voir
[Windows, Linux et macOS](Platforms-fr).

Le keyer microHAM fait exception : il a besoin de microHAM Router, qui n'existe
que sous Windows.
