# Pilotage CAT

> 🇬🇧 [CAT Control](CAT-Control)

OpsLog a **douze backends CAT** (Réglages → CAT). Chacun se reconnecte tout seul
et se connecte *sans bloquer*, donc une radio éteinte ne fige jamais
l'application. Les backends sont nommés d'après **la façon dont on atteint la
radio** :

| Backend | Pour quoi |
|---------|-----------|
| **OmniRig** | Toute radio gérée par OmniRig (Rig 1 / Rig 2, échange à chaud). **Windows seulement** → [Windows, Linux et macOS](Platforms-fr) |
| **Hamlib rigctld (toute radio)** | Le démon NET rigctl auquel tout le reste de la station parle déjà — toute radio que Hamlib connaît, et une radio qu'un autre logiciel tient déjà. |
| **FLRig (toute radio)** | Le programme de pilotage de W1HKJ en XML-RPC — le recours pour une radio sans backend natif, et le bon choix sur une station qui le fait déjà tourner pour fldigi. |
| **FlexRadio (API)** | FlexRadio 6000/8000 par l'API TCP, sur le LAN ou via **SmartLink**. → [FlexRadio](FlexRadio-fr) |
| **Yaesu (USB)** | Les jeux ASCII modernes : FTDX10 / FTDX101 / FT-991 / FT-710 et apparentées, série direct — sans OmniRig. → [Yaesu](Yaesu-fr) |
| **Yaesu FT-817/857/897** | Le CAT binaire cinq octets, FT-100 et les deux FT-847 compris. Un autre protocole, donc un autre backend. → [Yaesu](Yaesu-fr) |
| **Yaesu famille FT-1000** | FT-1000, FT-1000D, FT-1000MP et Mark-V — les mêmes trames de cinq octets, encore un autre jeu de commandes. Choisis le bon modèle : le MP lit son VFO par pas de 1,6 Hz et le D par pas de 10 Hz. → [Yaesu](Yaesu-fr) |
| **Kenwood (USB, réseau)** | TS-590 / TS-890 / TS-990 / TS-2000, en série ou par un pont série `hôte:port`. → [Kenwood et Xiegu](Kenwood-and-Xiegu-fr) |
| **Elecraft (K3 / K4)** | Le même transport que Kenwood avec les spécificités Elecraft activées (DATA A, les mètres propres au K4 et son second réducteur de bruit). → [Kenwood et Xiegu](Kenwood-and-Xiegu-fr) |
| **Xiegu (USB)** | G90 / X6100 / X6200 / X5105 — du CI-V avec leur jeu de commandes réduit. → [Kenwood et Xiegu](Kenwood-and-Xiegu-fr) |
| **Icom (CI-V USB)** | N'importe quel Icom en USB. → [Icom](Icom-fr) |
| **Icom (CI-V réseau)** | Le serveur LAN/internet intégré d'un Icom, en remplacement de RS-BA1. → [Icom distant par internet](Remote-Icom-over-the-Internet-fr) |
| **TCI** | SunSDR / ExpertSDR2 et tout serveur TCI (WebSocket). |
| **Station distante (OpsLog)** | La radio est sur un autre OpsLog, n'importe où sur internet — CAT et audio par une seule liaison chiffrée. → [Station distante](Remote-Station-fr) |

Tous fonctionnent sur Windows, Linux et macOS **sauf OmniRig**, qui est de
l'automation COM Windows. Les ports série s'appellent `COM3` sur Windows,
`/dev/ttyUSB0` sur Linux et `/dev/cu.usbserial-…` sur un Mac ; OpsLog liste ce
qu'il trouve.

Une fois connecté, fréquence / bande / mode suivent la radio, cliquer un spot du
cluster accorde la radio, et (sur Flex) les spots du cluster peuvent être
poussés sur le panadapter.

### Le port peut être SAISI autant que choisi

La case du port propose ce qui a été détecté et accepte tout ce que tu y écris.

**C'est ce qu'il faut sous Linux.** `/dev/ttyUSB0` est attribué dans l'ordre
d'apparition des appareils : il bouge dès qu'un autre adaptateur est branché ou
que la machine redémarre. Le nom qui ne bouge pas, c'est le chemin by-id :

```
/dev/serial/by-id/usb-Silicon_Labs_CP2105_Dual_USB_to_UART_Bridge_Controller_01AE28BA-if00-port0
```

`ls -l /dev/serial/by-id/` les liste. Colle-en un et la radio est trouvée quel
que soit le numéro que le noyau lui a donné cette fois-ci. Sous Windows, la même
case accepte un numéro COM qui n'est jamais apparu dans la liste.

## Plusieurs radios

Réglages → CAT contient une **configuration distincte par radio**, et tout ce
qui se trouve dans le panneau sous le sélecteur appartient à la radio
sélectionnée là. On passe de l'une à l'autre par le **bouton CAT de la barre
d'état** : le journal, l'indicatif et le reste de la station ne bougent pas —
seule la radio change.

Chaque radio peut porter son propre **MY_RIG**, inscrit sur chaque QSO fait avec
elle. C'est une autre question que la station par bande des *Conditions de
trafic* : celle-là dit ce que tu prévoyais d'utiliser, celle-ci dit quelle radio
émet. Laisser vide conserve l'ancien comportement.

Si la case maîtresse **CAT activé** est décochée, rien de ce qui est en dessous
ne se connecte — la radio, l'adresse et un détecteur qui a trouvé le poste par
son nom peuvent tous être justes, ça ne montera pas pour autant. OpsLog le dit
en haut du panneau.

## Partager la radio avec WSJT-X / JTDX / MSHV (rigctld)

Un backend natif tient le port série de la radio de façon **exclusive** —
OpsLog peut donc servir sa liaison radio aux autres logiciels à la place :
**Réglages → CAT → Partager le CAT**. Dans WSJT-X / JTDX / MSHV / Log4OM,
choisis le modèle **Hamlib NET rigctl** sur `127.0.0.1:4532`. Fonctionne avec
tous les backends et les deux dialectes de commandes Hamlib.

OpsLog peut aussi servir du **TCI** sur `127.0.0.1:40001` pour les logiciels qui
le parlent — et cela inclut WSJT-X Improved et JTDX, qui ont leur propre client
TCI, ainsi que tout ce qui passe par le backend TCI de Hamlib.

**à essayer quand le « Fake It » se bat avec ta radio.** Le TCI transporte le
split nativement : un client qui l’utilise demande un vrai split au lieu de
décaler le VFO vers le haut pour émettre puis de le redescendre. Or une radio
refuse un changement de fréquence pendant un dixième de seconde en fin
d’émission, le temps que le PA retombe — soit précisément le moment où le Fake
It remet le VFO en place. Un IC-7760 partagé en Hamlib répondait « command
rejected by the rig while setting frequency » toutes les quelques émissions
pour cette raison. OpsLog réessaie désormais une écriture refusée, sur les deux
serveurs, mais ne pas la demander du tout vaut encore mieux.

Une mise en garde : si ton propre backend CAT *est* en TCI,
ExpertSDR écoute probablement déjà sur 40001 sur ce PC — donne un autre port au
serveur, ou partage en Hamlib. OpsLog signale le conflit.

### Kenwood TS-2000 (TCP)

Pour un logiciel qui sait parler à une radio mais pas à rigctld, le troisième
**Protocole** est **Kenwood TS-2000 (TCP)**, sur `127.0.0.1:4533` par défaut.
Le TS-2000 est le profil que presque tous les carnets et logiciels de modes
numériques proposent. Dans le client, choisis un Kenwood TS-2000 sur un port
réseau (TCP).

Il répond à ce que ces logiciels demandent : les VFO A et B (`FA`, `FB`), la
trame d'état (`IF`), le mode (`MD`), les VFO de réception et d'émission —
`FT1`, c'est le split — le PTT (`TX` / `RX`), et `ID`, `AI`, `PS`. Tout le reste
reçoit `?;`, la réponse de la radio elle-même, pour que le client n'attende pas
la fin d'un délai.

Le TS-2000 n'a pas de mode data, donc **un mode numérique se lit USB**. Un
client qui réécrit ensuite le mode qu'on vient de lui donner — WSJT-X le fait à
chaque émission — **n'est pas transmis à la radio** : un USB simple la ferait
sortir de l'USB-D.

### L'état d'émission est publié

Un client rigctl qui demande `t` reçoit **1 pendant que la radio émet**, et le
datagramme N1MM **RadioInfo** qu'envoie OpsLog ([Connexions](Connections-fr))
porte **IsTransmitting** — un logiciel qui surveille la radio voit l'émission,
pas seulement la fréquence.

> Ne fais jamais pointer deux logiciels sur le même port COM. Si un autre
> carnet ou WSJT-X ouvre directement le port de la radio pendant qu'OpsLog le
> tient, tu récoltes des erreurs « port occupé », des trames CI-V corrompues et
> un comportement erratique. Un seul maître — OpsLog — et tous les autres par le
> port rigctl partagé.

## Émettre depuis le clavier

Une **touche PTT** peut être attribuée : quand OpsLog a le focus, cette touche
met l'émetteur en l'air — maintenue par défaut (relâcher pour arrêter), ou
verrouillée si tu choisis le mode bascule. Elle utilise la méthode PTT de
**Audio → PTT** (CAT / RTS / DTR), avec repli sur la manipulation par CAT.

Prends une touche que tu ne tapes jamais en journalisant — *Pause*, *Arrêt
défil.*, ou une pédale mappée dessus. OpsLog l'intercepte, donc elle n'atterrit
jamais dans un champ.

## Macros radio

Des boutons qui envoient **tes propres commandes CAT** — un filtre, une
antenne, un réglage de menu, ce que dit le manuel de ta radio — par la liaison
CAT qu'OpsLog tient déjà. OpsLog ne les interprète pas : c'est toi qui connais
ta radio, lui ne fait que transporter les octets.

Le bouton **Macros radio** de la barre d'outils (affiché quand le CAT est
activé) ouvre le widget. **+** crée un bouton ; clic droit sur un bouton pour le
modifier, le déplacer ou le supprimer, ou active le **crayon** et clique-le.
Dans l'éditeur :

- **Libellé**, et une couleur.
- **Commande** — une par ligne, dans la syntaxe de la radio : `FA00014074000;`
  puis `MD3;` sur un Kenwood ou un Yaesu ; de l'hexa sur un Icom ou un Xiegu,
  soit la commande nue (`1A 05 00 71 01`, encadrée pour toi), soit une trame
  `FE FE … FD` complète. `{wait 500}` seul sur une ligne fait une pause de
  500 ms.
- **Tester** l'envoie et affiche ce que la radio a répondu (*Envoyé, pas de
  réponse* quand elle ne répond rien, ce que font la plupart des commandes de
  réglage).

Les boutons sont gardés **par backend CAT**, dans chaque profil : une chaîne
hexa Icom envoyée à une Flex, c'est du bruit ; changer de radio dans
Réglages → CAT affiche donc les boutons de cette radio, et revenir retrouve les
anciens intacts. Les deux liaisons Icom (USB et réseau) partagent un même jeu.

Ils fonctionnent sur les backends Kenwood, Elecraft, Yaesu, Icom, Xiegu,
FlexRadio et TCI ; sur les autres, le widget dit que le backend n'accepte pas de
commandes brutes. Un Kenwood éteint reçoit quand même une macro, donc `PS1;`
peut l'allumer.

## Le plan de bande, et le mode qui suit la fréquence

**Réglages → Plan de bande** contient la table qui décide à quel mode appartient
une fréquence : le fond des cartes de bande, le mode affiché pour un spot du
cluster, et le mode dans lequel la radio est mise quand tu cliques dessus. À
corriger pour ton pays ou ta classe de licence.

La table va du 160 m au 1 mm. Au-dessus du 70 cm, chaque bande ne porte que son
coin bande étroite — la CW depuis le bas du segment sur lequel tous les plans
IARU s'accordent, la phonie 100 kHz plus haut — et ne dit rien du reste de la
bande plutôt que de le deviner. **QO-100** y est : le transpondeur étroit tel
qu'AMSAT-DL le publie, balises comprises, dans le 3 cm, et sa montée dans le
13 cm. Le 1,25 m et le 33 cm sont des allocations de la région 2 et
n'apparaissent que dans ce plan.

Une bande est une **liste de limites** : chaque ligne porte un mode et la
fréquence à laquelle il *commence*, et court jusqu'au début de la suivante. La
colonne « jusqu'à » est donc normalement le « de » de la ligne d'après, affichée
parce que c'est ainsi qu'on lit un plan de bande — déplacer une limite n'en
déplace qu'une, et une ligne ne peut pas en masquer une autre.

La **dernière ligne fait exception** : sa fin est le bord supérieur de la bande,
un vrai nombre sans ligne suivante d'où le tirer, donc c'est un champ qui se
tape — ici ou dans la case *Bords de bande*, qui écrit la même valeur.

### Le mode suit la fréquence

**Cette option est désactivée sauf si tu l'actives.** Activée, arriver dans un
segment change le mode — dans OpsLog **et sur la radio**. Un segment qui nomme
un mode est suivi (arriver sur un segment SSTV passe en SSTV, même depuis un
autre mode numérique) ; les libellés de famille **DATA** et **SSB** laissent ton
propre choix tranquille, donc du RTTY dans un segment DATA et de l'AM dans un
segment phonie ne sont pas touchés.

La même option couvre aussi les **fréquences d'appel** numériques — 14.074 FT8,
14.080 FT4 et les autres.

**Un mode choisi à la main gagne.** Prends FT8 dans un segment SSB et le plan
n'a plus d'avis jusqu'à ce que le VFO atteigne une portion qui dit autre chose —
le mode reste donc en place, et la puissance TX par bande suit le mode dans
lequel tu es réellement plutôt que le segment où tu te trouves.

> **Pourquoi elle est désactivée par défaut.** Le plan a un avis sur TOUTE la
> bande, pas seulement sur les fréquences d'appel : l'activer change ce que fait
> le VFO, et un segment que le plan appelle DATA met la radio en DATA — sous
> 7.100, c'est tout le segment. C'est aussi la mauvaise chose en contest, qui
> déborde largement de ses segments. L'option est la première chose du panneau
> Plan de bande.

## Modes numériques en USB

Sur certaines radios, la couche CAT traduit « numérique » par RTTY/FSK, ce qui
n'est pas là où vit le FT8. **Envoyer les modes numériques en USB** place le
transceiver en USB au lieu de demander le mode par son nom. Le QSO reste logué
en FT8 (ou FT4, PSK…) — seule la radio entend USB.

## OmniRig

Choisis **Rig 1** ou **Rig 2** (les deux emplacements d'OmniRig). Configure le
vrai port COM et le débit dans les réglages d'OmniRig lui-même.

- **VFO à lire** — certains fichiers de radio OmniRig déclarent le mauvais VFO
  actif (un fichier IC-7610 déclarait le VFO B). Si la fréquence paraît figée ou
  suit le mauvais VFO, force **A** ou **B** ici.
- **La CW est en CW-R** — OmniRig a deux modes CW, et rien ne dit lequel un
  fichier de radio appelle CW tout court : certains fichiers Icom associent
  `PM_CW_U` à CW, d'autres à CW-R. Coche ceci et OpsLog demande l'autre. Appliqué
  aussitôt ; la radio n'a pas besoin de se reconnecter.
- **Délai CAT** — monte-le au-dessus de 0 si ta radio perd des commandes
  envoyées coup sur coup (certains anciens Kenwood et Yaesu le font).
- **Mode numérique par défaut** — OmniRig ne rapporte jamais qu'un `DIG`
  générique. Voici le mode précis qu'OpsLog affichera, et loguera, quand il en
  verra un.
- OpsLog et OmniRig doivent tourner au **même niveau de privilège** — l'un
  élevé (« en administrateur ») et l'autre non ne se voient pas ; OpsLog détecte
  et nomme ce cas.

## FLRig

FLRig est le programme de pilotage de W1HKJ : il tient le port série, connaît
une centaine de radios, et publie une interface XML-RPC que d'autres programmes
interrogent. Choisis **FLRig (any rig)** et OpsLog devient l'un d'eux.

**FLRig s'installe, se configure et se lance hors d'OpsLog.** OpsLog ne le
lance pas, n'écrit pas ses fichiers et n'a pas d'avis sur la radio posée sur le
bureau : règle la radio, le port COM et la vitesse dans FLRig, vérifie que FLRig
bouge bien le VFO, et seulement ensuite pointe OpsLog dessus. Si FLRig ne tourne
pas, le lien s'affiche simplement comme coupé.

- **Adresse FLRig** — `127.0.0.1`, sauf si FLRig tourne sur une autre machine.
- **Port** — `12345`, la valeur par défaut de FLRig. À changer seulement si tu
  l'as changée dans FLRig.
- **Mode numérique par défaut** — le mode sous lequel un QSO numérique est
  logué, comme ailleurs.

Ce qu'OpsLog demande à FLRig : la fréquence, le mode, le PTT et le split ; il
règle les trois premiers. Les modes sont les **noms de la radio elle-même**, lus
dans FLRig à la connexion (`USB-D` sur un IC-7300, `DATA-USB` sur un FT-991,
`DIG` sur un FT-817) et mis en correspondance avec ce que tu demandes — rien
n'est traduit par une table qui serait fausse pour la radio suivante. Une radio
sans position data reçoit USB ou LSB pour le FT8, ce que tu ferais à la main.

Pourquoi plutôt qu'un backend natif : pour une radio dont OpsLog n'a pas le
backend, et pour une station qui fait déjà tourner FLRig pour fldigi — le
fichier radio, le PTT et la vitesse sont déjà bons, et configurer un second
chemin de pilotage pour la même radio, c'est l'occasion de se tromper deux fois.
Quand OpsLog a un backend natif pour ta radio, préfère-le : il parle à la radio
directement, sans second programme sur le chemin.

## rigctld (Hamlib)

`rigctld` est le démon de pilotage de Hamlib : il tient le port série, parle à
toutes les radios que Hamlib connaît, et sert le protocole NET rigctl sur une
socket — celle que WSJT-X, fldigi et Log4OM utilisent déjà. Choisis **Hamlib
rigctld (toute radio)** et OpsLog devient un de ses clients.

**rigctld s'installe, se configure et se lance hors d'OpsLog**, exactement
comme FLRig. Tu le démarres avec ton modèle et ton port, par exemple :

```
rigctld -m 1035 -r COM5 -s 38400 -t 4532
```

- **Adresse rigctld** — `127.0.0.1`, sauf s'il tourne sur une autre machine.
  Et c'est le cas intéressant : c'est ainsi qu'OpsLog suit une radio tenue par
  le PC de la station, ou par un autre logiciel, sans toucher au port série.
- **Port** — `4532`, le défaut de Hamlib.

Ce qu'OpsLog demande : la fréquence, le mode avec sa bande passante, et le
split ; il pose la fréquence, le mode, le PTT et le split. La bande passante est
**lue, jamais écrite** : un changement de mode demande la largeur par défaut de
la radio pour ce mode, parce que le filtre que tu avais en CW n'est pas celui
que tu veux en BLU, et ce n'est pas au carnet de trafic d'en décider.

### Pas sur le port qu'OpsLog partage

OpsLog *sert* ce même protocole — voir **Partager le CAT** — et les deux ont
**4532** par défaut. Pointer le client sur le serveur d'OpsLog fait une boucle :
OpsLog s'interroge lui-même, rien ne marche et rien ne dit pourquoi. OpsLog
refuse la connexion et nomme le port, mais la réponse la plus simple est qu'on
a rarement besoin des deux : si un rigctld tourne déjà sur la machine, la radio
est déjà partagée et le partage d'OpsLog n'a plus rien à faire.

## Icom CI-V (USB)

- **Modèle de radio** — choisis ton modèle dans la liste ; il règle la bonne
  **adresse CI-V** automatiquement (ou choisis *Autre* et tape l'adresse en
  hexadécimal).
- Le **port COM** et le **débit** doivent correspondre à la radio (mets *CI-V USB
  Echo Back* sur **OFF** sur le poste).
- Le choix du modèle adapte aussi la console (par exemple les pas
  d'atténuateur : 20 dB sur un IC-7300, 6/12/18 dB sur un IC-7610/7800).

Détails complets de la console : **[Icom](Icom-fr)**.

## TCI

Saisis l'hôte et le port TCI (40001 par défaut). Donne fréquence / mode / PTT /
split et, en option, les spots du panorama.

L'onglet **console SunSDR** (et le volet de la vue principale) porte les chaînes
d'émission et de réception :

- Drive, tune drive, gain micro, et **MONITOR** avec son niveau dans les dB de
  la radio (-60 est le silence, 0 le maximum).
- Volume, squelch en dBm, AGC avec son **seuil** en dB, et les bords du filtre.
- **NB** avec son **seuil et sa durée d'impulsion**, **NR**, **ANF**, **NF** (le
  module de notch), **ANC** (réduction de bruit adaptative, qui fait ressortir
  une voix du bruit), **BIN** (pseudo-stéréo), et en CW **APF** et **DSE** — ce
  dernier place chaque signal entre les deux oreilles selon sa tonalité, de
  sorte que plusieurs stations dans un même filtre se distinguent.
- **RX MUTE** coupe ce récepteur seul ; MUTE coupe toute la sortie.
- En mode numérique, les **décalages de porteuse DIGL/DIGU** (0-4000 Hz). Ils
  décident où se place la bande passante, ce qui explique qu'une station puisse
  être accordée sur la bonne fréquence et ne rien décoder.

Tout ici est un état que la radio pousse sans qu'on demande, donc contrairement
à une console série, la laisser ouverte ne coûte rien.

## Lignes série (DTR / RTS)

Windows lève les lignes DTR et RTS à l'ouverture d'un port série, et certaines
interfaces lisent l'une d'elles comme le **PTT** — la radio passe en émission
dès qu'OpsLog se connecte. D'autres ont besoin que ces lignes soient **hautes**
pour fonctionner du tout. Donc :

- **Xiegu** baisse toujours les deux à la connexion (un G90 derrière un DE-19
  passait en émission à l'ouverture), et a un réglage pour la ligne qui manipule
  la radio.
- **Yaesu et Kenwood** ont une option (désactivée par défaut) pour baisser les
  deux lignes à la connexion — à n'activer que si ton interface émet dès
  qu'OpsLog ouvre le port.
- **Icom CI-V** les a toujours baissées.

### Un port PTT séparé

**Réglages → CAT → Port PTT séparé** passe en émission par **RTS ou DTR d'un
port COM dédié** au lieu de la commande CAT — le port PTT d'une interface à
côté du câble CAT, comme le « PTT method RTS/DTR » de WSJT-X. Il est
enregistré avec la radio : chacune de **Plusieurs radios** garde le sien.

Une fois réglé, il sert à tout ce qui passe en émission par le CAT : FT8 et
RTTY, le voice keyer en PTT CAT, le partage CAT et le raccourci PTT. Ce ne peut
pas être le port CAT lui-même, déjà ouvert : pour lui, utilise le réglage de
ligne PTT propre à la radio (Icom, Xiegu).

## Trace du protocole

Réglages → CAT peut journaliser le **protocole brut** (chaque trame CI-V, ou
chaque commande Kenwood, en hexadécimal ou en texte) dans le journal de
diagnostic — inestimable pour signaler une radio qui répond de travers. La case
indique si la trace tourne réellement.

## Notes

- Le **sous-mode numérique** (FT4 ou FT8) est déduit de la fréquence.
- Une radio qui annonce LSB ou USB sélectionne **SSB** dans le formulaire.
- Les **antennes RX/TX Flex par bande** peuvent être configurées et sont
  appliquées automatiquement au changement de bande (Réglages → CAT →
  FlexRadio).
- Split, RIT/XIT et les autres fonctions propres à une radio sont exposées sur
  l'onglet de contrôle de chaque backend, là où c'est pris en charge.
