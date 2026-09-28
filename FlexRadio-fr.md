# FlexRadio

> 🇬🇧 [FlexRadio](FlexRadio)

Quand le backend CAT est un **FlexRadio (SmartSDR)**, OpsLog affiche un panneau
de contrôle complet dans le style SmartSDR (comme volet de la vue principale ou
comme onglet FlexRadio). Il parle directement l'API TCP de la radio et diffuse
les mesures en direct en UDP (VITA-49).

## Les slices (multi-slice)

Un FlexRadio peut faire tourner plusieurs slices de réception (A/B/C/D…).
OpsLog montre **chaque slice utilisée** en rangée de boutons sous l'en-tête :

- Clique une slice pour en faire la slice **active** — la fréquence principale,
  le mode, le DSP et les clics sur les spots la suivent tous.
- Clique le badge **TX** d'une slice pour y déplacer l'émetteur.
- Le **split** n'est détecté que quand la slice d'émission et une slice de
  réception de la même bande forment un vrai split ; des slices indépendantes
  sur d'autres bandes ne sont pas montrées comme du split.

Tout ce que tu fais vise la slice **active**, si bien qu'une seconde slice qui
surveille une autre bande ne détourne jamais ta fréquence principale.

## En-tête

Modèle et état RX/TX, plus les affichages compacts de **tension PA** et de
**température PA** (la température passe à l'ambre puis au rouge quand elle
monte).

## Émission

Puissance HF, puissance d'accord, **TUNE**, **MOX**, **SPLIT**, processeur de
parole (NOR / DX / DX+), VOX (+ niveau + délai), monitor (+ niveau), gain micro,
coupures basse/haute du **filtre d'émission**, et le sélecteur de **profil
micro**. En CW le panneau bascule sur les contrôles du manipulateur (vitesse /
tonalité / break-in / sidetone / filtre).

## Réception (slice active)

Antenne RX/TX, mode AGC et seuil, niveau audio, et les filtres de bruit et de
notch : **NB**, **WNB** (noise blanker large bande), **NR**, **ANF**, et **APF**
en CW — chacun avec son interrupteur et son niveau. Des largeurs de filtre
prédéfinies par mode.

## Amplificateur (PowerGenius XL)

Si un PowerGenius XL est détecté, ses **OPERATE / STANDBY**, son **mode de
ventilation** et ses **défauts** s'affichent dans une carte Amplificateur, avec
les mesures FWD / ID / TEMP de l'ampli en ligne. Voir
[Amplis et commutateurs](Amplifiers-and-Switches-fr).

## Mesures

Mesures UDP en direct sous les slices : **S-mètre** (points S, clic → remplit le
RST), **puissance directe** (W), **ROS**, niveau **micro** (−40…+10 dB, rouge =
surmodulation) et **compression**. Tension et température PA sont dans
l'en-tête.

## Antennes et puissance, par bande

Configure les **antennes RX/TX Flex par bande** (Réglages → FlexRadio), et un
niveau de puissance avec elles. OpsLog applique les **antennes au changement de
bande**, et la **puissance au changement de bande ou de mode** — laisse une case
de puissance vide et il ne touche pas à la puissance de cette bande.

## RIT et XIT

Le **RIT** décale ta fréquence de **réception** seule ; le **XIT** décale ta
fréquence d'**émission** seule. Molette, boutons plus/moins ou flèches pour
ajuster, avec Ctrl pour des pas de 100 Hz, et le décalage est mémorisé quand tu
l'éteins.

## Chasser le pile-up depuis le panadapter

Quand le skimmer CW écrit un report sur le panadapter — `599`, `5NN`, ce que ton
skimmer envoie — c'est là que le DX écoutait il y a une seconde. La **chasse au
RST** y déplace ta fréquence d'**émission** en un clic. Le récepteur ne bouge
jamais.

Le texte du marqueur est configurable, et on peut en donner plusieurs séparés
par des virgules ; ajoute le marqueur des reports anciens pour les chasser
aussi. Clic droit sur le marqueur pour le changer. Fonctionne sur un FlexRadio
et sur une radio TCI.
