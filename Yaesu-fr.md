# Yaesu (CAT natif)

> 🇬🇧 [Yaesu](Yaesu)

Un backend natif parle à un **FTDX10 / FTDX101** (et proches parents)
directement par le port USB/série de la radio — sans OmniRig. Choisis **Yaesu
(USB)** dans Réglages → CAT : port COM et débit (38400 par défaut sur
FTDX10/101).

Le **FTX-1 Field / Optima** est aussi dans la liste des modèles : même CAT
ASCII, et OpsLog envoie le chiffre MAIN/SUB qu'exige sa commande de bande et
qu'aucun autre Yaesu n'utilise.

Fréquence, mode, VFO A/B (MAIN/SUB sur le 101), split et PTT sont couverts, et
OpsLog **suit le VFO sur lequel tu es réellement** — la fréquence affichée, la
fréquence enregistrée et le VFO qu'un spot du cluster accorde. Le split est
déduit de celui des VFO qui émet, donc du simplex sur le récepteur SUB n'est pas
présenté comme du split.

## Les postes plus anciens : le CAT binaire cinq octets

Les Yaesu modernes prennent des commandes ASCII (`FA`, `MD0`, `VS`). Trois
familles ne le font pas, et OpsLog a un backend distinct pour chacune — d'où le
fait que **le modèle que tu choisis doit être celui que tu possèdes** :

**FT-817 / FT-857 / FT-897** — le CAT binaire cinq octets de Yaesu.

- Règle le menu **CAT RATE** de la radio sur la même vitesse qu'ici.
- Le port s'ouvre avec **deux bits de stop**, ce que ces radios attendent.
- **Le split n'est pas relu** : sur ces modèles il vit en EEPROM, et OpsLog ne
  le devinera pas.

**FT-1000MP** et **FT-1000 / FT-1000D** — les mêmes trames de cinq octets, des
commandes entièrement différentes, et les deux annoncent leur fréquence **dans
des unités différentes**. Aucune commande ne permet de demander à la radio
laquelle elle est, donc :

> Choisir le mauvais des deux fausse toutes les fréquences d'un facteur **1,6**.
> Si tes fréquences sont fausses de cet ordre, c'est pour ça.

Le CAT RATE et les deux bits de stop s'appliquent aussi ici. Le split peut être
réglé mais n'est pas relu.

## Bande latérale en RTTY

L'ADIF n'enregistre que *RTTY*, et la radio a les deux bandes latérales. OpsLog
règle **RTTY-L** par défaut, la convention ancienne ; une option permet
**RTTY-U** si ton interface FSK ou ton décodeur veut la supérieure.

## FT8 / modes numériques : émission sans audio (FTX-1)

La radio passe en émission mais ne sort rien. **Depuis la 0.51.55, OpsLog
commute un Yaesu avec `TX1` pour les modes numériques**, la commande de WSJT-X :
mets d'abord à jour. Avant, la commande « data » était `MX1` (MOX), qui sur un
FTX-1 ouvre le micro au lieu de prendre l'audio de l'ordinateur. Une radio qui
ne prend l'audio de l'ordinateur qu'en MOX : coche **Réglages → CAT → Modes
numériques en MOX (MX1)**.

Sur une version plus ancienne, règle **les deux** PTT sur `TX1` :

1. **Réglages → Audio → Messages du manipulateur vocal → Méthode PTT** :
   **CAT (la liaison radio)**, case **L'audio du keyer arrive sur l'entrée
   DATA / USB** **décochée**.
2. **Réglages → Modes numériques → PTT** : **Comme le manipulateur vocal**.
   Ni *Auto* ni *CAT (entrée data)* : les deux envoient `MX1`.

Le test PTT (étape 1) utilise alors la même commande que le FT8. Si la radio
émet toujours sans modulation, vérifie que sa source de modulation en mode DATA
est sur **USB**. Détail :
[Quel PTT pour les modes numériques](Audio-and-Keyers-fr#quel-ptt-pour-les-modes-numériques).

## La console Yaesu

Avec le backend natif connecté, un onglet de console (et un volet de la vue
principale) donne :

- **Mesures S / PO / ROS** — la puissance en watts sur une courbe relevée contre
  l'afficheur de la radio, le ROS en tant que rapport, avec maintien de crête
  pour qu'elles restent lisibles entre deux mots de CW ou deux syllabes de SSB.
- **Boutons de bande et de mode** — CW, RTTY, DIGI et PSK affichent leur bande
  latérale ; reclique le bouton actif pour la changer.
- AF / HF / squelch, AGC, IPO–AMP1–AMP2, atténuateur 6/12/18 dB, NB, DNR, filtre
  étroit, puissance, gain micro, VOX, split et **accord ATU**.
- **SPLIT** place le VFO d'émission 1 kHz plus haut en CW/data, 5 kHz plus haut
  en phonie.
- En CW, le gain micro et le VOX cèdent la place à une **carte CW** : vitesse du
  keyer, break-in et ZIN (mise à zéro).
- **MONITOR** avec son niveau — entendre son propre audio d'émission, c'est
  ainsi qu'on remarque que le gain micro écrête avant que quelqu'un ne le dise à
  l'antenne.
- **Niveau NB**, dans le 0-10 de la radio plutôt qu'en pourcentage.
- **DNF** (notch automatique) et **NOTCH** (le manuel, avec sa fréquence),
  **CONTOUR** avec sa fréquence, et en CW l'**APF** avec son décalage, de -250 à
  +250 Hz autour de ta tonalité.
- **Filtre de toit** — 12 kHz / 3 kHz / 500 Hz / 300 Hz, selon ce dont ta radio
  est équipée. C'est celui qui garde un voisin puissant hors du récepteur, et pas
  seulement hors de l'audio.
- **Largeur FI**, sous l'index 0-23 propre à la radio.

  L'index et non un chiffre en hertz, volontairement : la bande passante que
  représente chaque pas dépend du mode *et* du filtre de toit installé, et la
  radio l'affiche elle-même. Mettre ici un nombre qui ne serait peut-être pas
  celui que la radio entend serait pire que rien.

Les curseurs ne répondent à la molette qu'après un clic, pour qu'un défilement
du panneau ne change pas la puissance d'émission par accident.

## Scope et cascade (FT-710)

Le bouton **Scope** en haut de la console affiche le scope de la radio et une
cascade. Un clic sur l'un ou l'autre accorde la radio à cet endroit.

Le scope ne passe pas par le CAT. La radio l'envoie sur une seconde puce USB,
une FTDI **FT4222**, qui n'apparaît que si on le demande à la radio :

1. Sur la radio : **MENU → OPERATION SETTING → GENERAL → SCU-LAN10 = ON**.
2. **Éteindre et rallumer la radio**, puis **débrancher et rebrancher le câble
   USB**. Windows ne voit le FT4222 qu'après les deux.
3. Vérifier dans le Gestionnaire de périphériques qu'un périphérique
   **FT4222** est listé (USB `0403:601C`), à côté des ports COM du CAT et de
   l'audio USB.
4. Installer la bibliothèque **LibFT4222** de FTDI (ftdichip.com,
   « LibFT4222 »), ou copier **LibFT4222-64.dll** à côté d'`OpsLog.exe`. Le
   simple pilote FTDI ne la contient pas.
5. Dans OpsLog, ouvrir la console Yaesu et cliquer sur **Scope**.

L'étendue et le mode du scope sont ceux réglés sur la radio. Utiliser le mode
**Center** : l'échelle de fréquence y est exacte. En mode Cursor elle est
approximative.

Si un message rouge apparaît à côté du bouton :

- *LibFT4222-64.dll not found* : étape 4.
- *no FT4222 on USB* : étapes 1 à 3, et fermer tout autre programme qui lit
  le scope (710 Console, POTACAT, le pont N1MM…). Un seul programme peut le
  lire à la fois.

Windows seulement. Le lien CAT n'est pas touché : le scope a son propre canal
USB.

Les FTDX10 et FTDX101 n'envoient pas leur scope par l'USB : il sort par la
prise ACC à l'arrière et demande un matériel en plus pour arriver au PC, le
bouton ne peut donc pas l'afficher sur ces radios.

## La CW avec le keyer de la radio

Un moteur CW envoie tes macros avec le keyer interne de la radio (commande CAT
`KY`) — sans WinKeyer, sans second câble. Choisis **Yaesu (keyer radio)** dans
Réglages → Manipulateur CW.

- **Plusieurs Yaesu le refusent.** Un FTDX10 et un FTDX101MP répondent tous
  deux `?;` à `KY`, `DAKY` n'y changeant rien — constaté sur l'air dans les
  deux cas. Considère que ta radio peut en faire partie et essaie avant d'en
  dépendre.
- Quand c'est refusé, OpsLog le dit et renvoie vers le **keyer série DTR** sur
  le second port COM de la radio (le moteur CW *Port série*), qui fonctionne :
  le CAT garde le port enhanced, le keyer prend le standard, et le menu CW de la
  radio demande **PC KEYING = DTR**. Le bouton *Clé basée (maintenir)* de ce
  panneau manipule la ligne pour que tu regardes le voyant TX en changeant un
  réglage à la fois. Voir [Audio et manipulateurs](Audio-and-Keyers-fr).
- La vitesse CW est un réglage unique partout : le curseur de la console, le
  panneau CW et la face avant de la radio restent d'accord.

## Notes

- Un Yaesu éteint est signalé comme tel (ouvrir le port n'est pas « connecté »).
- Si ton interface passe en émission dès qu'OpsLog se connecte, active l'option
  **baisser DTR/RTS à la connexion** — voir [Pilotage CAT](CAT-Control-fr).
