# Cartes et antennes

> 🇬🇧 [Maps and Antennas](Maps-and-Antennas)

## La vue principale

La vue principale est une **grille de volets configurable** — jusqu'à
**2 lignes sur 5 colonnes** — réglée par profil dans Réglages → Général →
*Vue principale*. Les séparateurs se **glissent** (double-clic sur l'un pour
égaliser sa ligne ou sa colonne), et chaque case prend son propre volet :

la carte grand-cercle, la carte de locator (rues), la carte des décodages FT, le
**globe**, la carte de propagation (MUF), la roue de propagation, la grille du
cluster, la grille « déjà contacté »,
les QSO récents, la watchlist, la liste des décodages FT, les contrôles
**FlexRadio**, la console **Icom**, **Yaesu**, **Elecraft/Kenwood**,
**SunSDR (TCI)** ou **distante**, ou le panneau **Net Control**.

Les cases vides se resserrent : demande 2 × 3 et remplis quatre volets, tu
obtiens 2 × 2 plutôt que deux quarts d'écran morts.

### Dispositions nommées

Un arrangement peut être **nommé et choisi depuis la barre d'état** — un « FT8 »
qui remplit l'écran de décodages et du cluster, un « SSB » avec la carte et la
grille « déjà contacté ». Une disposition contient quel volet est dans quelle
case, la grille, et la position des séparateurs ; rien d'autre, donc la station,
le journal et les réglages ne sont pas touchés par un changement.

Un point sur la pastille signale que la vue a changé depuis l'enregistrement de
cette disposition, et la flèche à côté d'une disposition la remplace par ce qui
est à l'écran.

Une disposition peut aussi être **attachée** à ce que tu fais, et la vue suit
alors toute seule : CW, phonie, numérique — et **Contest**, qui prime sur les
trois tant que le mode contest tourne, si bien que l'écran de contest vient
quel que soit le mode de la radio et que la disposition du mode revient à la fin
du contest. Une attache appartient à une seule disposition : la donner à une
autre la retire à la première. Coche *Suivre le mode de la radio, et les
contests* pour l'armer — les attaches se règlent avant.

## Carte grand-cercle

- **Distance et azimut** courte et longue distance vers la station travaillée.
- Fonds de carte sélectionnables et **sans clé d'API** : Light / Voyager /
  Street / Satellite.
- Le ou les **lobes de l'antenne** sont tracés d'après l'azimut du rotor.
- **Terminateur jour/nuit** et bande de crépuscule (bouton en haut à droite).

## Carte de locator (rues)

Une carte de rues OSM centrée sur le carré du correspondant — pratique pour les
contacts locaux ou portables. Pas de clé d'API.

## Carte des décodages FT

Les carrés décodés en FT8/FT4, dessinés sur une carte. **Grey line**, un bouton
à côté des fonds de carte, ajoute le terminateur jour/nuit et la bande
crépusculaire — sur cette carte, il dit d'où viendront les prochaines stations.

## Globe

**Globe — spots en direct** est un volet de la vue principale, et aussi un
onglet à part entière (**Outils → Globe**) quand la Terre doit avoir toute la
fenêtre. Chaque spot du cluster en direct est un point sur une Terre en 3D,
**coloré par bande** : un point par indicatif et par bande, donc une station
entendue sur 20 m et sur 40 m fait deux points, disposés en éventail autour de
son pays. Il montre les mêmes spots que la liste du cluster : les filtres de
bande, de mode et de continent que tu y as réglés s'appliquent ici aussi.

- **Glisse** pour tourner le globe, la **molette** pour zoomer. Survole un
  point pour voir ses spots ; **double-clique** dessus pour mettre la radio sur
  ce spot.
- **Faire tourner** fait tourner la Terre doucement ; c'est éteint tant que tu
  n'appuies pas.
- **Imagerie satellite** habille le globe d'une Terre photographiée. Quand elle
  ne se charge pas (*Imagerie indisponible*), la Terre vectorielle dessinée
  prend le relais, et elle n'a besoin de rien sur le réseau.
- **Centrer sur ma station** ramène ton côté de la planète — le globe s'ouvre
  aussi dessus.
- **Ancienneté des spots affichés** passe par 15, 30 et 60 minutes et **∞**
  (tout ce que contient la liste du cluster). Les points anciens pâlissent
  avant de partir.

Le côté nuit suit le Soleil, avec un crépuscule dégradé, et les trajets sont
tracés depuis ton QTH.

## Les rotors

Une boussole azimutale équidistante où l'on **clique pour tourner** ; le cap
courant et la cible sont affichés. L'aiguille suit une antenne en rotation en
douceur — OpsLog interroge plus vite pendant que la position change et se calme
une fois l'antenne à l'arrêt.

**Deux rotors** de n'importe quel type peuvent être configurés — deux pylônes,
un ARCO et un Rotator Genius côte à côte, ou un Rotator Genius qui en pilote
deux. Un sélecteur Rotor 1 / 2 apparaît sur la boussole ; OpsLog tourne et
affiche celui que tu choisis. Ne règle chacun sur *Motorisée* que s'il porte
l'Ultrabeam/SteppIR, pour que le boom et les tracés de diagramme n'apparaissent
que pour celui-là.

**Au clavier.** `Ctrl+F10` tourne l'antenne en trajet court vers la station qui
est dans le formulaire de saisie, `Alt+F10` en trajet long — les touches de
DXLog. Les deux fonctionnent pendant que tu tapes encore l'indicatif, c'est-à-dire
au moment où tu en as besoin, et pendant que le manipulateur CW occupe les autres
touches de fonction. Rien ne se passe s'il n'y a rien à tourner : pas de rotor
configuré, ou pas encore de cap parce que ni carré ni pays ne sont connus pour ce
qui a été tapé.

**L'élévation à la main.** Un mât qui a l'axe d'élévation reçoit une deuxième
case, `0 – 90` avec son GO, sous celle de l'azimut — dans le widget rotor comme
dans Contrôle station. Lever l'antenne conserve le cap où elle est déjà : on donne
à un contrôleur un azimut et une élévation ensemble, et il n'existe pas de « ne
touche pas à l'azimut » dans ce couple — OpsLog réaffirme donc le cap plutôt que
d'envoyer l'antenne au nord. Pendant un passage satellite, c'est le suivi qui
pilote l'axe — voir [Satellites](Satellites-fr).

### AUTO : l'antenne suit la station

La pastille **AUTO** de la boussole tourne l'antenne quand tu **quittes le champ
indicatif** : le cap vers cette station est connu à ce moment-là, et quitter le
champ, c'est le moment où tu t'es décidé pour elle, quand tu passes à une autre
case de la saisie ; partir vers VOACAP, la carte ou un autre onglet ne tourne
rien. Clique sur la pastille pour
l'allumer ou l'éteindre ; **clic droit** pour ses réglages :

- **De combien de degrés** l'antenne doit être décalée avant de tourner — 15
  par défaut, à peu près l'ouverture d'une yagi monobande. En dessous, elle
  vise déjà la station, et un rotor qui part pour trois degrés ne fait qu'user
  sa mécanique.
- **Seulement sur les bandes qui ont un rotor** — pas de rotation sur une bande
  dont l'antenne ne tourne pas. Une bande compte quand elle est cochée dans la
  colonne **Rotor** de **Réglages → Bandes** (rien de coché = toutes les
  bandes) ou quand elle fait partie des bandes du rotor actif (ci-dessous).

Chaque rotor garde son propre interrupteur AUTO : un four square peut suivre
chaque station pendant que la yagi de l'autre mât ne le fait pas. Si tu quittes
le champ avant que la recherche ait trouvé un cap, la rotation part dès qu'il
arrive. Quand AUTO ne tourne pas, le journal de diagnostic dit pourquoi.

### Bandes et décalages par mât

Dans **Réglages → Rotors**, chaque rotor a une rangée de **Bandes** : coche
les bandes que couvrent ses antennes. Une bande n'appartient qu'à un rotor à la
fois — celle d'un autre rotor affiche son nom, et un clic la déplace ici. À un
**changement de bande**, la boussole passe au rotor qui porte la nouvelle
bande ; deux mâts sur la même bande, c'est toujours toi qui choisis sur la
boussole.

Deux corrections, en degrés :

- **Décalage °**, par rotor — l'écart entre ce que dit le contrôleur et là où
  l'antenne pointe vraiment (un capteur monté de travers de quelques degrés, ou
  PstRotator qui affiche un cap corrigé que le protocole ne transporte pas). Il
  est ajouté à chaque lecture et retiré de chaque ordre.
- **Un offset par bande**, dans la case sous chaque bande cochée, ajouté à
  celui du rotor — pour un dipôle 40 m fixé à 90° de la tribande sur le même
  mât, viser avec le dipôle veut dire tourner le mât vers là où le dipôle
  regarde.

### Présélections de rotor et widget compact

Les **boutons de rotation rapide** du widget de rotor sont affichés à côté du
cadran (Réglages → Rotors). Leurs azimuts sont au départ calculés depuis ton
propre carré : ils visent donc ces régions **depuis ici** — modifie l'un ou
l'autre champ, ou vide un nom pour retirer le bouton ; **Recalculer depuis mon
carré** les remet à zéro.

Le **mode compact** n'affiche que le cadran et les azimuts courte et longue
distance ; les boutons de rotation rapide, la case d'azimut et Stop sont masqués,
et tu tournes l'antenne depuis la pastille de cap du bandeau de saisie.

### Les types (Réglages → Rotator)

Chaque interface de rotor se configure ici, une seule fois — y compris les
azimut/élévation qu'un passage satellite demande. La page satellite ne configure
pas de rotor ; elle en choisit un parmi ceux-là.

| Type | Axes | Connexion | Notes |
|---|---|---|---|
| **PstRotator** | Az, ou Az + Él | UDP | Active l'écouteur UDP de PstRotator (Setup → Communication → UDP). Coche *Ce rotor a un axe d'élévation* si le pylône derrière PstRotator en a un — PstRotator lui-même transmettra l'élévation à un rotor incapable de s'en servir. |
| **Hamlib rotctld** | Az, ou Az + Él | TCP, port 4533 | OpsLog est client d'un rotctld déjà lancé et relié au contrôleur (sur ce PC, un Raspberry Pi au pied du pylône…). Coche *Ce rotor a un axe d'élévation* si le pylône en a un. |
| **Rotator Genius** (4O3A) | Az | TCP, port 9006 | Natif. *Rotator n°* choisit lequel des deux le boîtier pilote ; *Deux rotors* ajoute le second comme rotor à part entière. |
| **GS-232 azimut** (microHAM ARCO, ERC) | Az | LAN ou USB | Règle le CONTROL PROTOCOL du contrôleur sur *Yaesu GS-232A*. Un **ERC** doit être en émulation GS-232, **pas** en Hy-Gain DCU-1. |
| **ERC-M de DF9GR** | Az + Él | COM USB ou LAN | L'interface azimut/élévation pour un **Yaesu G-5500** et ses cousins. Émulation GS-232, 19200 bauds d'origine. Choisis celle-ci plutôt que l'entrée GS-232 azimut : c'est elle qui indique à OpsLog que le pylône a un moteur d'élévation. |
| **Green Heron RT-21 / Hy-Gain DCU-1** | Az | Port COM, ou TCP | Aussi Idiom Press Rotor-EZ et RotorCard DXA. Règle le RT-21 sur DCU-1 / Rotor-EZ — en GS-232, utilise plutôt la ligne GS-232. Avec l'option Ethernet, le TCP l'atteint directement, sans pont série-IP. Un DCU-1 est à 4800 bauds ; d'autres peuvent différer — reprends la vitesse du contrôleur. |
| **SPID / AlfaSpid** | Az + Él (Rot2Prog) | Port COM | Natif, donc PstRotator n'est pas nécessaire entre les deux. Voir plus bas. |
| **EasyComm II** | Az + Él | Port COM ou TCP | Ce que parlent SatPC32, Gpredict, Hamlib et le firmware K3NG — le choix habituel pour un contrôleur azimut/élévation fait maison. |
| **Prosistel** (série D, Combi-Track) | Az, ou Az + Él | Port COM ou TCP | Choisis le **modèle** à côté : *série D azimut*, *série D élévation*, *Combi-Track* (az + él) ou *élévation D avec azimut CBOX*. Ce n'est pas une étiquette — voir plus bas. |

Chaque interface porte un badge **Az** ou **Az + Él** à côté de son nom, pour
que tu voies d'un coup d'œil lesquels de tes rotors peuvent suivre un satellite.

L'**amplitude du rotor (360° / 450°)** apparaît pour les interfaces qu'OpsLog
pilote lui-même. Un pylône à 450° suit un passage droit à travers le nord au
lieu de se dévider. Elle est volontairement absente pour PstRotator :
PstRotator sait quel contrôleur est au bout et gère son propre recouvrement, et
deux logiciels décidant chacun de passer par le long chemin, c'est exactement
comme une antenne se dévide en pleine course.

### Prosistel

Les quatre modèles partagent un seul protocole et diffèrent sur deux points
qui ne se devinent pas — d'où le modèle à côté du type :

- **La lettre d'axe.** Un D azimut répond sur `A` ; la moitié élévation d'un
  Combi-Track est sur `B`.
- **L'échelle.** Un **D parle en degrés entiers**, un **Combi-Track en
  dixièmes**. Mauvais choix et l'antenne tourne dix fois trop loin, ou dix fois
  trop peu — la première commande le montre.

En série c'est 9600 bauds d'origine ; par le réseau, le port TCP brut du
contrôleur (4001 sur les passerelles série-Ethernet habituelles).

### SPID / AlfaSpid

Choisis le dialecte qui correspond au contrôleur — ils ne sont pas
interchangeables :

- **Rot2Prog** — RAS, BIG-RAS/HR, MD-01, MD-02. Azimut **et** élévation.
  600 bauds.
- **Rot1Prog** — les anciens contrôleurs azimut seul (RAK, RAU). 1200 bauds.

Les deux utilisent des longueurs de trame différentes, donc un mauvais choix se
voit tout de suite : le bouton **Test** signale une réponse de mauvaise longueur
plutôt que de te laisser le découvrir quand l'antenne tourne de travers.

Deux pylônes, cela veut dire deux contrôleurs, chacun sur son propre port COM et
chacun un rotor distinct dans OpsLog.

> **Le bouton Test sur un SPID, un ARCO ou un DCU-1 ne fait que LIRE le cap** —
> il confirme le port, la vitesse et le dialecte sans rien déplacer, et le dit.
> (À un PstRotator et à un Rotator Genius, on envoie au contraire un
> déplacement vers 0°.)

## Antennes motorisées (Ultrabeam / SteppIR)

Les deux suivent la **fréquence de la radio** (changement de bande → réaccord)
et se réaccordent immédiatement quand tu cliques un spot, avec trois modes —
**Normal**, **inverse 180°**, **bidirectionnel** :

- La **direction de rayonnement** est montrée en vert et le **boom mécanique**
  en gris, à la fois sur la boussole et sur la carte.
- Sur un FlexRadio, l'émission est **inhibée pendant que les éléments bougent**,
  et rendue dès que l'antenne est accordée.
- **SteppIR — plage accordable** (Réglages → Matériel → Antenne, 13-54 MHz par
  défaut) : hors de cette plage, OpsLog laisse complètement tranquilles
  l'antenne et le verrouillage d'émission, donc accorder sur 30 m avec une
  SteppIR 20 m-6 m ne fait rien. Abaisse la borne basse (à 6, par exemple) pour
  une SteppIR équipée de l'option 40 m.

### Rotation intelligente

Réglages → Rotator, sur le rotor qui porte l’antenne motorisée :
**Rotation intelligente**. L’antenne inverse son diagramme en une seconde, donc
OpsLog compare la rotation jusqu’au cap avec la rotation jusqu’au cap opposé,
et prend la plus courte. Exemple : mât à 70°, DX à 250° — le rotor reste vers
70° et l’antenne passe en **180°**.

- La rotation est comptée comme le rotor la fait, sans traverser sa butée.
- Le cap n’est inversé que s’il fait gagner plus de 20° de course.
- Le bidirectionnel n’est pas touché, et rien ne change tant que la position du
  rotor est inconnue.

### Comment le contrôleur est câblé

Un **contrôleur SteppIR est en RS-232 série**, sur le port DB9 **DATA OUT**.

- **Série** — un adaptateur USB↔RS-232 (FTDI), qui apparaît comme un port COM.
- **Réseau** — un pont série-Ethernet, exactement comme pour l'Ultrabeam.

### Le suivi : chaque changement, ou pas à pas

**Suivre chaque changement de fréquence** donne la meilleure résonance, mais les
moteurs tournent en permanence — et sur une SteppIR chaque déplacement bloque
l'émission le temps du trajet des éléments. Les modes à pas ne se réaccordent
que quand la fréquence a bougé de plus que le pas choisi (25 / 50 / 100 kHz), ou
seulement au changement de bande.

### Longueurs d’éléments (Ultrabeam)

Chaque ligne est nommée d’après sa **longueur**, et non d’après l’ordre dans
lequel le contrôleur les envoie : dans une Yagi le réflecteur est l’élément le
plus long et le directeur le plus court, le radiateur entre les deux. Chaque
appui sur + ou − déplace cet élément de 2 mm, et cliquer le chiffre permet d’en
taper un exact. Quand les longueurs ne se distinguent pas — éléments rentrés,
calibration en cours — les lignes sont simplement numérotées plutôt que de se
voir attribuer un rôle incertain.

### Rentrer et calibrer

- **Rentrer** ramène les éléments dans les moyeux — la position de rangement,
  pour un coup de vent ou pour l'hiver. Au prochain accord, l'antenne ressort
  d'elle-même.
- **Calibrer** (SteppIR) amène chaque élément en butée pour que le contrôleur
  retrouve son zéro. C'est le remède à une antenne qui s'accorde à la mauvaise
  longueur : après une coupure de courant en pleine course, après avoir poussé
  les éléments à la main, après un moteur qui a glissé.

  Cela prend plusieurs minutes et l'antenne est inutilisable jusqu'à la fin,
  donc pas pendant un concours.

### Récupérer un contrôleur figé

Certains contrôleurs se figent et ne reviennent qu'après débranchement — ce que
personne ne peut faire depuis une autre ville. Si le contrôleur est branché sur
l'une de tes **cartes relais**
([Amplis et commutateurs](Amplifiers-and-Switches-fr)), OpsLog peut le faire
redémarrer.

> Ceci commute du 230 V sans personne devant. **Vérifie deux fois le numéro de
> relais** — le mauvais coupe ton amplificateur ou ta radio.

Cela ne se déclenche jamais pendant que tu émets, et après le dernier essai cela
cesse d'essayer jusqu'à ce que le contrôleur réponde à nouveau.

Matériel apparenté : [Amplis et commutateurs](Amplifiers-and-Switches-fr)
(commutateur Antenna Genius, Tuner Genius, relais).
