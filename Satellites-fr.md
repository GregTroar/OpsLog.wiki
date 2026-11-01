# Satellites

> 🇬🇧 [Satellites](Satellites)

OpsLog prédit les passages, pointe un pylône azimut/élévation dessus, et corrige
les deux côtés de la liaison du Doppler pendant que tu travailles le satellite.

Deux endroits se partagent le travail :

- **Réglages ▸ Satellite** — où se trouve l'antenne, et la machine qui la
  pointe.
- **l'onglet Satellites** — les satellites que tu suis, les plans de fréquences,
  la liste des passages, et le suivi lui-même.

## Où se trouve l'antenne

Les passages sont calculés depuis le **locator de ta station** (Informations
station). Deux choses se règlent ici par-dessus :

- l'**altitude** — celle de l'antenne au-dessus du niveau de la mer. Elle
  déplace l'horizon, et donc déplace le début et la fin d'un passage rasant ;
- le **passage minimal** — masque les passages qui ne font que raser l'horizon
  et ne feront jamais un QSO.

Si ta station satellite est ailleurs que le locator avec lequel tes QSO sont
enregistrés, remplis les champs de l'**autre site**. Les laisser vides signifie
« au même endroit que le reste de la station ».

## Pointer le pylône

La page satellite **ne configure pas de rotor**. Chaque interface est décrite une
seule fois dans **Réglages ▸ Rotator**
([Cartes et antennes](Maps-and-Antennas-fr)), et cette page dit seulement lequel
d'entre eux suit le satellite.

C'est normalement une machine différente de ton rotor HF, et avoir les deux est
parfaitement ordinaire — le pylône azimut/élévation suit le passage pendant que
la beam reste où elle était.

- **Démarrer au-dessus de** laisse le pylône tranquille tant que le satellite ne
  mérite pas d'être pointé.
- **Déplacer par** est le plus petit écart qui vaille une commande. Garde-le dans
  ton ouverture de faisceau, sinon le rotor tourne en permanence pour rien.
- L'**amplitude** propre au rotor (360° ou 450°) appartient à l'interface, dans
  Réglages ▸ Rotator.
- **Anticiper** vise où le satellite sera dans ce nombre de secondes plutôt
  qu'où il est — règle-le sur le temps que met ton rotor à y arriver. Le
  satellite traverse alors le milieu du faisceau au lieu de traîner derrière,
  ce qui permet un *Déplacer par* plus grand — et c'est *Déplacer par* qui
  décide à quelle fréquence le pylône tourne.
- **Se tourner vers le prochain passage avant qu'il commence** met le pylône sur
  l'azimut où le satellite va se lever, dans la demi-heure qui précède. Une
  antenne déjà en place au début du passage ne le passe pas à rattraper sa
  première minute, la meilleure. Au-delà d'une demi-heure, rien ne bouge.
- **Rotor**, dans l'onglet satellite à côté de *Suivi*, coupe et reprend le
  pointage automatique sans quitter le passage — pour une antenne omni, ou pour
  tourner le pylône à la main. Le couper **relâche aussi le contrôleur**, donc
  un autre logiciel peut prendre le port ; le rallumer le reprend. Il ne range
  pas : le pylône reste où il est.

### Sans moteur d'élévation

L'**azimut seul** est pour une station avec un rotor d'azimut ordinaire et sans
moteur d'élévation. Ça marche mieux que ça n'en a l'air : un passage en bord
d'empreinte reste entre l'horizon et 15° environ sur toute sa durée, et
l'ouverture d'une beam couvre ça, donc le cap seul suffit.

Ce qu'on perd, ce sont les **passages hauts**, où un satellite au zénith a un
cap qui ne veut plus rien dire. Avec cette option, n'importe quel rotor peut
être choisi.

Si aucun de tes rotors n'a d'axe d'élévation, OpsLog le dit et te renvoie vers
les interfaces azimut/élévation : ERC-M, EasyComm, SPID Rot2Prog, ou PstRotator
avec l'élévation cochée.

### Par PstRotator

PstRotator gère azimut et élévation et connaît déjà ton contrôleur : OpsLog lui
envoie le **cap** et le laisse tourner le pylône. Son port UDP se trouve dans
PstRotator sous *Setup ▸ TCP/UDP Server* — **12000** par défaut.

Rien d'autre sur la page ne s'applique dans ce cas : la course du rotor et son
recouvrement sont l'affaire de PstRotator.

## Les éléments orbitaux (TLE)

Les éléments viennent de la liste amateur de **Celestrak**, avec un miroir
derrière, et sont **conservés sur disque**. L'onglet Satellites est donc rempli
dès son ouverture, même sans internet — un jeu vieux de quelques jours prédit
très bien les passages de ce soir.

Pour un satellite qu'aucun flux ne diffuse encore, **colle ses éléments**.
Ceux-là sont conservés dans leur propre fichier et survivent à chaque mise à
jour.

**Suivre** restreint l'onglet et la liste des passages aux satellites que tu
choisis. N'en suis aucun et tous les satellites ayant à la fois des éléments et
un plan de fréquences sont affichés.

## Suivi et Doppler

**Suivre** met la radio sur le satellite et l'y garde : la descente *et* la
montée corrigées du Doppler, une fois par seconde. Accorde le récepteur
librement — l'émetteur suit là où tu te poses.

Le **trim de montée** est ta correction propre à la montée, relevée sur le VFO
d'émission et conservée par transpondeur. Les transpondeurs ne translatent pas
exactement de l'écart publié, et c'est ici que cet écart est mémorisé.

Le QSO est enregistré sur la fréquence **nominale**, pas sur celle décalée par
le Doppler.
