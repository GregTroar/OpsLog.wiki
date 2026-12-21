# Référence des réglages — Amplificateur, alimentation, audio et décodeurs

> 🇬🇧 [Settings reference — Amplifier, power, audio and decoders](Settings-Reference-Station-Hardware)

Le groupe **Matériel** des Réglages, seconde moitié : les boîtiers autour de la
radio (amplificateurs, alimentation, wattmètre, relais), les compléments
FlexRadio, les cartes son, et les décodeurs CW et numériques d'OpsLog. Pour la
liaison radio elle-même, le rotor, le manipulateur et les antennes, voir
[Radio, manipulateur et antennes](Settings-Reference-Radio-fr).
Retour à la [Référence des réglages](Settings-Reference-fr).

La plupart de ces réglages appartiennent au **profil actif**. Un appareil
injoignable ne bloque jamais le reste d'OpsLog : sa carte indique simplement
*not connected*.

---

## Amplificateurs

Une **liste** : une carte par amplificateur, si bien qu'une station avec deux
SPE sur un coupleur, ou un SPE et un PowerGenius sur des antennes différentes,
configure chacun d'eux. Chaque amplificateur a sa pastille dans la barre du bas,
sa carte dans Station Control et dans le widget amplificateur (une liste sur le
widget choisit lequel, ou *All*). Guide complet :
[Amplis et commutateurs](Amplifiers-and-Switches-fr).

### Commun à tous les amplificateurs

**Ajouter un amplificateur** — ajoute une carte. Une nouvelle carte part sur un
SPE : change d'abord la marque, puis le reste.

**Case d'activation** (à gauche du nom) — décochée, l'amplificateur reste dans la
liste mais OpsLog ne s'y connecte pas. Pratique pour un ampli parti en
réparation.

**Nom** — ce qu'affichent la pastille, le widget et les cartes (*SPE gauche*,
*Shack 2*). Vide, c'est le modèle qui s'affiche.

**Corbeille** (*Supprimer cet amplificateur*) — supprime la carte.

**Brand** et **Model** (marque et modèle, libellés en anglais) — choisis le
fabricant (4O3A, SPE, Acom, Elecraft, OM Power, RF-KIT, DXWorld, Palstar, Icom), puis
le modèle. Changer de marque prérègle le type de liaison, la vitesse série et le
port réseau habituel de la famille : un choix neuf est donc en général déjà
juste.

**Connection** — *USB (serial COM)* ou *Network (RS232-to-Ethernet)*. Proposé
seulement pour les familles qui ont les deux (SPE, Acom, Elecraft). Le choix
réseau sert pour un pont série-Ethernet branché sur le port RS-232 de l'ampli.

**COM port** et **Baud** (liaison série) — le port sur lequel l'ampli apparaît,
avec le bouton d'actualisation à côté, et sa vitesse dans une liste fixe. La
vitesse est préréglée par famille (voir le tableau ci-dessous) ; ne la change que
si tu l'as changée sur l'ampli.

**Host / IP** et **TCP port** (liaison réseau) — l'adresse de l'ampli ou de son
pont, et le port.

**Standby après … minutes** — le garde-fou d'inactivité. Après ce nombre de
minutes sans émettre, OpsLog met l'ampli en STANDBY ; la prochaine émission le
remet en OPERATE. **0 = jamais** (défaut). Utile pour un ampli laissé en OPERATE
toute la soirée ; note que le premier passage après un standby traverse l'ampli
en by-pass. Un ampli que tu as mis toi-même en standby n'est jamais réveillé.

**Carte d'état** — apparaît une fois l'ampli enregistré et activé : connecté ou
non, la dernière erreur, les valeurs en direct et un bouton **OPERATE /
STANDBY** pour tester la liaison sans quitter les Réglages.

| Famille | Liaison par défaut | Vitesse / port par défaut |
|---|---|---|
| 4O3A PowerGenius XL | réseau seulement | TCP 9008 |
| SPE Expert 1.3K / 1.5K / 2K | série ou pont | 115200 bauds |
| SPE Expert 1K-FA | série ou pont | 9600 bauds |
| Acom 500S – 2020S | série ou pont | 9600 bauds (8N1) |
| Elecraft KPA500 | série | 38400 bauds |
| Elecraft KPA1500 | série ou réseau | 38400 bauds / TCP 1500 |
| OM Power | réseau seulement | TCP 10001 |
| RF-KIT RF2K-S | réseau seulement | TCP 8080 |
| DXWorld DX-HF1000 / DX-HF500 | réseau seulement | TCP 80 |
| Palstar LA-1K | série seulement | 9600 bauds |
| Icom IC-PW2 | série, passerelle ou son propre port LAN | 19200 bauds / TCP 50200 |

### 4O3A PowerGenius XL

Le **modèle** est fixe (*PowerGenius XL*) et la liaison toujours réseau, port TCP
**9008**. Avec un FlexRadio, la radio remonte déjà l'ampli ; la liaison directe
ajoute le mode du ventilateur et la température.

**Code distant** — seulement quand tu joins l'ampli depuis **l'extérieur** du
réseau local, où il demande un code avant d'accepter la moindre commande.
Laisse vide en LAN.

### SPE Expert

Modèles 1.3K-FA, 1.5K-FA, 2K-FA et 1K-FA (le 1K-FA est expérimental). Bascule
OPERATE et état en direct par le protocole série propre à l'ampli. L'allumage
demande le câble USB / RS-232, pas un pont réseau.

**Envoyer la fréquence à l'amplificateur (suivi de bande)** — pour un SPE qui lit
normalement la fréquence sur le port CAT de la radio, quand ce port est pris par
OpsLog. OpsLog répond alors à l'ampli **comme une radio Kenwood** sur un second
port COM. Laisse décoché si l'ampli est câblé à la radio et la suit déjà.

- **Port COM CAT/AUX** — le second port, câblé sur l'entrée CAT de l'ampli. Pas
  le même port que la liaison de commande au-dessus.
- **Baud** — 9600 par défaut ; doit être la vitesse réglée sur l'ampli.
- **Envoyer aussi sans être interrogé** — *Non — répondre seulement à
  l'amplificateur* (défaut) pour un ampli qui interroge ; *Oui, toutes les
  500 ms* ou *toutes les 1000 ms* pour un ampli qui ne fait qu'écouter la ligne
  CAT.

Règle l'ampli sur le jeu de commandes Kenwood, à la même vitesse, et en
OPERATE : en standby il acquitte mais ne change pas de bande.

### Acom

Modèles 500S, 600S, 700S, 1200S, 2020S, en série à 9600 8N1 ou par un pont.
OPERATE / STANDBY / OFF et télémesures en direct. L'**allumage** demande les fils
supplémentaires dans le câble série et n'est pas possible à travers un pont
réseau (voir [Amplis et commutateurs](Amplifiers-and-Switches-fr)).

**Envoyer la fréquence à l'amplificateur (suivi de bande)** — le même bloc que
pour le SPE ci-dessus : second port COM, sa vitesse, et l'envoi spontané. Sur un
Acom, choisis le jeu de commandes Kenwood (jeu 5).

### Elecraft KPA500 / KPA1500

Le KPA500 est en série seulement (38400 bauds) ; le KPA1500 en série ou en
réseau (TCP 1500).

**Garder l'amplificateur sur la bande de la radio** — OpsLog envoie le numéro de
bande sur la liaison déjà ouverte, sans second port. Coché par défaut pour un
KPA. Décoche-le si l'ampli est câblé à la radio et prend sa bande par là.

### OM Power

**Model** — *as the amplifier reports* lit le modèle dans l'ampli lui-même ;
choisir le modèle exact (OM1700A+ … OM4001C) gradue la barre de puissance à son
vrai maximum, pour qu'un ampli de 4 kW n'affiche pas un tiers de barre à pleine
puissance.

Réseau seulement, par son Lantronix XPort sur le port **10001** (le 9999 est le
menu de configuration du XPort). Sur un OM4000A ou un OM2500A le XPort est dans
la commande déportée : donne l'adresse de **ce boîtier**. Le DB9 de l'ampli
n'est pas une prise de commande.

### RF-KIT RF2K-S

Réseau seulement, par son API REST sur le port **8080** (firmware 2.x) :
OPERATE / STANDBY, les mesures, les antennes 1 à 4 et le reset d'erreur. Pas de
marche/arrêt. Le suivi de bande ne se règle pas ici : c'est la ligne RF2K-S des
réglages UDP (Réglages → Connexions).

### DXWorld DX-HF1000 / DX-HF500

Réseau seulement, par son interface web sur le port **80**.

**Mot de passe web** — le mot de passe de la page web de l'ampli. Vide = *admin*,
celui d'usine.

### Palstar LA-1K

Série seulement, par son port RS-232 à 9600 bauds : OPERATE / STANDBY, les
mesures et les antennes 1 à 3.

### Icom IC-PW2

CI-V sur sa prise **REMOTE AUX**, par un câble USB-série dont TX et RX sont
reliés sur la pointe du jack (RTS relié à CTS), ou par une passerelle série
sur le réseau. La vitesse doit être celle réglée pour le CI-V REMOTE AUX de
l'amplificateur.

**Adresse CI-V (hex)** — laissée vide, OpsLog la demande à l'amplificateur.

OPERATE / STANDBY, marche / arrêt, antennes ANT1 à ANT6, le reset de
protection, et les mesures : puissance, ROS, ALC, courant et tension de
drain, température. L'amplificateur prend sa bande sur son excitateur tout
seul : il n'y a pas de suivi de bande à régler.

**Par son propre port LAN** — choisir *LAN (port réseau du PW2)* dans
Connexion : l'adresse de l'amplificateur, le port 50200, et l'**identifiant et
le mot de passe** réglés dans le PW2 pour la commande à distance (ceux du
logiciel RS-PW2). Ce n'est pas du CI-V : OpsLog lit la façade de
l'amplificateur, les mesures sont donc celles de ses bargraphes (puissance à
50 W près environ, ROS entre 1,1 et 3,0, lus en émission) et la température
est celle de l'air aspiré. OPERATE / STANDBY, marche / arrêt et les antennes
fonctionnent comme en CI-V ; le reset de protection se fait sur
l'amplificateur. Un seul client LAN à la fois : fermer RS-PW2 avant.

L'affichage des mesures du PW2 doit être en **bargraphe** : en vue aiguille
les mesures restent vides dans OpsLog (le reste fonctionne).

### Plusieurs amplificateurs

Affiché dès que deux amplificateurs ou plus sont configurés.

**Amplificateurs commandés ensemble** — coche ceux qui partagent un coupleur :
ON, OFF et OPERATE agissent alors sur tous à la fois, et aucun ne reste en
STANDBY à alimenter une seule entrée du coupleur. Un ampli non coché garde ses
propres boutons. Un nouvel ampli doit être enregistré avant de pouvoir être
coché.

**Une seule barre de puissance pour les amplis combinés** — affiche la sortie des
amplis liés en un seul chiffre. Laisse décoché pour surveiller chaque ampli
séparément (et repérer celui qui s'emballe).

---

## Alimentations

Une alimentation de laboratoire programmable sur port série, en **Modbus RTU** —
BSIDE, Wanptek et similaires. Une carte dans Station Control affiche alors le
bouton marche/arrêt de la sortie, les volts / ampères / watts mesurés et les
consignes.

**Piloter cette alimentation** — active la liaison. Décoché, rien n'est ouvert.

**Port COM** — le port série de l'alimentation (bouton d'actualisation à côté).

**Vitesse** — **9600** par défaut (8N1). Ne la change que si tu l'as changée sur
l'alimentation.

**Adresse Modbus** — **1** par défaut. Même règle.

OpsLog n'écrit jamais que la **marche/arrêt de la sortie**. La tension, le
courant et les seuils de protection sont lus et affichés, jamais modifiés :
règle-les sur l'alimentation.

---

## Wattmètres

Un wattmètre de station qu'OpsLog lit : puissance directe et réfléchie, ROS et
les valeurs de charge. Les mesures apparaissent dans un widget, un volet de la
vue principale et une carte Station Control. Le panneau montre lui-même ce qui
arrive (FWD, REF, SWR, Z, phase, R, X), si bien qu'un mauvais port se voit tout
de suite.

**Lire un wattmètre** — active la liaison.

**Appareil** — *TelePost LP-100A* ou *MetroPWR FX773 / FX775*.

**Port série** — le port USB du wattmètre. Un seul programme peut le tenir :
ferme d'abord le logiciel du wattmètre ou tout pont.

**Débit** — **115200** par défaut. Le LP-100A est fixé à cette vitesse ; le
FX773/775 l'utilise sauf si tu l'as changée sur l'appareil.

**Adresse réseau (pont TCP)** — FX773 / FX775 seulement, facultatif. `hôte:port`
d'un pont série-TCP branché sur le wattmètre ; renseigné, il remplace le port
COM. Laisse vide pour un wattmètre en USB.

**Bouton de mode** (LP-100A, dans la lecture en direct) — fait défiler Average,
Peak et Tune, comme la touche de sa face avant. Le LP-100A doit rester sur son
écran **Watts**, car les données suivent l'écran. Le FX773/775 y affiche sa voie
à la place ; il est en lecture seule, et OpsLog ne manœuvre jamais ses
commutateurs d'antenne.

---

## FlexRadio

Affiché seulement quand le backend CAT est un **FlexRadio**. Les listes
d'antennes viennent de la radio : connecte-la avant d'ouvrir cette page. La
plupart des cases s'enregistrent dès qu'elles changent. Guide complet :
[FlexRadio](FlexRadio-fr).

### FlexRadio — antennes et puissance par bande

Une ligne par bande de Réglages → Bandes.

**Antenne RX** / **Antenne TX** — les ports d'antenne que propose la radio (ANT1,
ANT2, RX_A, XVTR…). Appliqués au changement de **bande**. *— none —* ne touche
pas à l'antenne sur cette bande.

**Phonie / CW / Numérique** (puissance) — la puissance d'émission (0–100) de
cette bande dans cette famille de modes, appliquée au changement de bande **ou**
de mode. Une case vide ne touche pas à la puissance. Utile pour descendre au
niveau d'attaque de l'ampli sur les bandes où il est en ligne, ou garder les
modes numériques bas.

### AGC par mode

**Phonie / CW / Numérique** — *ne pas toucher*, OFF, SLOW, MED ou FAST. Appliqué
à chaque changement de mode, d'où qu'il vienne (la radio, OpsLog, un clic sur un
spot). Pas par bande. Laisse les trois sur *ne pas toucher* si tu règles l'AGC
toi-même sur la radio.

### Ce qu'OpsLog fait avec la radio

**Afficher les décodes WSJT-X sur le panadapter** — chaque station FT8/FT4
entendue dans ton flux UDP WSJT-X / JTDX devient un marqueur sur la radio, un
par indicatif. Utile pour voir qui est vraiment sur la bande. Décoché par
défaut.

**Affichage pendant … secondes** — visible quand la case précédente est cochée.
Combien de temps une station décodée reste sur le panadapter après sa dernière
écoute ; **120** par défaut, de 10 à 3600.

**Basculer l'audio d'émission sur DAX pour les messages vocaux** — pendant qu'un
message du manipulateur vocal part, OpsLog bascule l'audio d'émission de la
radio sur DAX, puis le remet comme avant. Coche-le quand l'audio du
manipulateur vocal arrive au Flex par DAX et que tu émets d'habitude au micro.

**MTU réseau** — laisse **vide en réseau local**. Seulement pour une radio jointe
par un tunnel (Tailscale, WireGuard, un VPN) : le symptôme, ce sont des commandes
qui répondent et des mesures qui ne bougent jamais. **1200** convient à
Tailscale.

**Trafic réduit (radio ancienne)** — demande moins de mesures à la radio (micro,
compression, température du PA et tension d'alimentation restent alors vides) et
n'envoie les spots que pour les bandes où un récepteur est calé. Pour une radio
ancienne qui crachote ou devient lente ; laisse décoché sur une radio récente.
L'enregistrer reconnecte la radio.

**PTT via le CAT de l'appli SDR (macOS SmartSDR / AetherSDR)** — sur Mac,
SmartSDR et AetherSDR n'envoient l'audio d'émission que s'ils passent eux-mêmes
la radio en émission. Indique l'`adresse:port` de leur port CAT (AetherSDR :
`127.0.0.1:5001`, avec son CAT activé). **Laisse vide sous Windows.**

**Tranche de split : même AGC et volume que la tranche d'écoute** — la tranche
qu'OpsLog crée pour le split reprend l'AGC et le volume de la tranche que tu
écoutes, au lieu des valeurs par défaut de la radio.

**Tranche de split : son coupé** — la tranche de split (émission) est créée muette,
pour entendre le DX et pas le pile-up en double.

### Largeur du panadapter par mode

**Régler la largeur du panadapter selon le mode** — au changement de mode, le
panadapter prend la largeur réglée pour ce mode. Décoché par défaut.

**CW / Phonie / FM / AM / Numérique (kHz)** — la largeur de chaque famille. Par
défaut : CW 25, Phonie 200, Numérique 50 ; FM et AM suivent la Phonie si elles
sont vides.

**Recentrer aussi** — recentre aussi le panadapter sur la tranche. Décoché, ta
fenêtre reste où tu l'as mise et seule sa largeur change.

### Couleurs des spots sur le panadapter

**Afficher les spots cluster sur le panadapter** — les spots du cluster DX
d'OpsLog apparaissent sur la radio et expirent au bout de 30 minutes.
L'interrupteur général des spots sur la radio.

**Colorer les spots selon leur statut** — colore chaque spot selon ce qu'il
représente pour toi. Décoché, les spots partent dans la couleur par défaut de la
radio.

**Une ligne par statut** — *Sur ma liste de veille*, *Entité jamais contactée*,
*Entité nouvelle sur cette bande ET ce mode*, *Entité nouvelle sur cette bande*,
*Entité nouvelle dans ce mode*, *Nouveau slot*, *Nouveau parc POTA*, *Nouveau
comté US*, *Nouveau préfixe WPX*, *Mon propre indicatif*, *Entendu ici (ma propre
marque)*, *Mon skimmer CW*, *Mon skimmer CW — doublon contest*, *Indicatif déjà
contacté*, *Rien de neuf*. Sur chaque ligne :

- **Case** (*Envoyer ce statut au panadapter*) — décochée, les spots de ce statut
  ne sont pas envoyés du tout. Décoche *Rien de neuf* ou *Indicatif déjà
  contacté* pour désencombrer une bande chargée.
- **Couleur du texte** / **Couleur de fond** — les couleurs utilisées, avec un
  aperçu à côté.

**valeurs par défaut** — remet toutes les couleurs d'origine.

---

## Relais automatiques

Commute les relais des cartes configurées dans **Station Control** selon la
fréquence ou la bande de la radio, une plage horaire ou la direction d'un rotor,
comme le contrôle automatique de PstRotator. Rien n'est commuté pendant
l'émission. Les changements s'enregistrent tout de suite. Guide complet :
[Amplis et commutateurs](Amplifiers-and-Switches-fr).

**Activer les relais automatiques** — l'interrupteur général. Décoché, tous les
relais restent en commande manuelle.

**Relâcher les relais gérés ici à la fermeture d'OpsLog** — en quittant, ouvre
chaque relais qui a une règle ici, pour ne pas laisser les relais d'antenne sous
tension toute la nuit. Les autres sorties des mêmes cartes ne sont pas touchées.
Au lancement suivant, OpsLog remet ce que la bande demande.

### Par relais

Une ligne par relais de chaque carte, nommée par son libellé. **Mode** :

| Mode | Le relais est fermé… |
|---|---|
| **Off (manuel)** | jamais touché par OpsLog (défaut) |
| **Fréquence** | tant que la fréquence est dans la plage **de – à**, en kHz |
| **Bande** | tant que la bande fait partie de celles que tu cliques |
| **Horaire** | dans une plage quotidienne, quoi que fasse la radio |
| **Azimut** | tant qu'un rotor pointe dans un secteur |
| **Au démarrage** | fermé une fois au lancement d'OpsLog (relais d'alimentation de la station), puis laissé comme tu le mets |

Une fréquence ou une bande inconnue (CAT déconnecté) ne change rien.

Conditions supplémentaires sur une règle Fréquence, Bande, Horaire ou Azimut :

- **+ plage horaire** — ajoute une plage quotidienne comme seconde condition :
  **de – à** (un début plus tard que la fin passe minuit), **UTC** (décoché =
  heure locale), et les **jours** où elle s'ouvre (aucun = tous les jours).
  Exemple : 160 m *et* 18:00–07:00 pour une antenne de réception de nuit.
- **+ azimut** — ajoute un secteur en degrés (début compris, fin exclue ; un
  début plus grand que la fin passe par le nord), lu sur un rotor donné ou sur le
  **Rotor actif**.
- **toutes les slices** (Fréquence et Bande seulement) — avec plusieurs
  récepteurs (slices Flex), le relais n'est fermé que si **tous** les récepteurs
  correspondent, au lieu d'un seul. Pour un relais qui donne l'antenne à un
  skimmer sauf quand une slice passe sur une bande basse.

Sur un commutateur qro.cz ou Trio, une seule voie est active à la fois : une
bande sans règle garde son antenne.

### Directions (antennes commutées)

Pour une antenne dont la direction est une **combinaison** de relais (un
four-square, un réseau commuté).

**+ antenne** — ajoute un tableau. Donne-lui un **Nom** et choisis son rotor
(en général un rotor *Virtuel* de Réglages → Rotors) ou **Rotor actif**.

**Toutes bandes / boutons de bande** — les bandes sur lesquelles le tableau
agit ; *Toutes bandes* = toutes. En dehors, les relais restent où ils sont.

**+ relais** — ajoute un relais en colonne. La croix à côté d'une colonne la
retire.

**+ direction** — ajoute une ligne : son nom de **Direction**, son secteur
**de – à** en degrés, et une coche pour chaque relais que cette direction ferme.
Tout relais du tableau non coché sur cette ligne est ouvert. La corbeille retire
la ligne ou le tableau.

Un relais utilisé dans un tableau l'emporte sur une règle par relais de la même
sortie.

---

## Périphériques audio

Les cartes son qu'utilisent le manipulateur vocal, l'enregistreur de QSO,
l'écoute RX et, par défaut, les décodeurs CW et numériques. Guide complet :
[Audio et manipulateurs](Audio-and-Keyers-fr).

**Actualiser les périphériques** — recharge la liste après avoir branché une carte
son USB.

### Périphériques

**Depuis la radio (entrée RX)** — l'entrée qui porte l'audio du récepteur (le
codec USB du poste, *DAX RX* sur un Flex). Utilisée par l'enregistreur de QSO,
l'écoute et, s'ils ne désignent pas leur propre entrée, les décodeurs. Avec un
Icom en réseau ou une radio TCI, choisis l'entrée audio réseau de la radio.

**Vers la radio (sortie TX)** — la sortie qui attaque l'entrée micro / data du
poste. Les messages du manipulateur vocal et, par défaut, l'audio d'émission des
modes numériques y partent. L'entrée audio réseau de la radio est proposée ici
aussi.

**Micro d'enregistrement** — ton micro, pour enregistrer les messages vocaux et
ta part d'un enregistrement de QSO.

**Écoute / réception du remote** — là où tu entends la radio (haut-parleurs,
casque). Vide = le défaut du système.

**Audio d'émission WSJT-X** — affiché seulement quand *Vers la radio* est l'audio
réseau de la radio. La radio n'a pas de carte son sur ce PC : WSJT-X joue dans un
**câble audio virtuel** et OpsLog en récupère l'autre côté ici.

**Station distante** — sur le PC qui tient la radio, remplis *Depuis la radio* et
*Vers la radio* ; sur un poste d'opération, sans radio, remplis *Écoute* et
*Micro d'enregistrement*. Le panneau indique le rôle de ce PC quand une liaison
distante est configurée. Voir [Station distante](Remote-Station-fr).

**▶ Écouter ici** — joue *Depuis la radio* sur *Écoute* sur ce PC. Rien n'est
émis. Indisponible quand la radio elle-même est la source.

**🎙 Parler dans le poste (ÉMET)** — passe en émission et envoie le micro de ce
PC vers *Vers la radio*. Un moyen rapide de vérifier la carte son et les menus
du poste (l'ALC et la puissance doivent bouger). Clique à nouveau pour arrêter.

### Enregistreur de QSO

**Enregistrer chaque QSO dans un fichier audio (Depuis la radio + votre micro)** —
garde une capture glissante et enregistre un fichier par QSO loggé. Décoché, le
point rouge à côté de l'indicatif enregistre quand même un contact à la main.

**Dossier des enregistrements** — où vont les fichiers ; **Parcourir…** pour le
choisir.

**Pré-enregistrement (secondes)** — combien d'audio antérieur au début du QSO
est conservé, de 0 à 60.

**Format de fichier** — *WAV* (sans perte, plus volumineux) ou *MP3* (compressé,
léger).

**Niveau depuis la radio** — gain sur l'audio reçu, de 10 à 300 %.

**Niveau de relecture QSO** — le niveau quand un enregistrement est rejoué à
l'antenne pour la station contactée, de 10 à 300 %. Séparé du manipulateur
vocal, car une sortie ligne demande bien moins de gain qu'un micro.

**Niveau micro** — gain sur ton micro dans les enregistrements, de 10 à 300 %.
Si ta voix est plus forte que la station, baisse-le.

**Envoyer automatiquement l'enregistrement à la station par e-mail lorsque
j'enregistre un QSO** — envoie le fichier à l'adresse de la station quand tu
loggues. Demande que Réglages → E-mail soit configuré et que la station ait une
adresse e-mail.

### Messages du manipulateur vocal (F1–F12)

**Méthode PTT** — comment le manipulateur vocal passe l'émetteur en émission :

- **Aucune (VOX)** — c'est le VOX de la radio.
- **CAT (la liaison radio)** — par le backend CAT actif (son nom est affiché).
  Le choix habituel.
- **RTS série** / **DTR série** — une ligne d'un port série.

**Tester le PTT** — passe brièvement en émission pour vérifier la méthode.

**L'audio du keyer arrive sur l'entrée DATA / USB** — CAT Kenwood et Yaesu natif
seulement. Utilise la commande d'émission *data* de la radio, qui prend l'audio
arrière / USB au lieu du micro de façade. Coche-la quand les messages passent la
radio en émission mais partent muets.

**Port COM du PTT** — pour RTS / DTR : le port série qui porte la ligne.

**Niveau du voice keyer** — gain de relecture des messages, de 10 à 400 %.
Augmente-le si les messages sont bien plus faibles que ton micro.

**Lignes de messages** — pour chaque touche : un **libellé** (*CQ*, *report*,
*73*…), **● Maintenir pour enreg.** (enregistre tant que le bouton est tenu, sur
le Micro d'enregistrement), **▶ Lire** (écoute locale), l'icône **dossier**
(*Importer un fichier WAV*) et la **corbeille** (*Supprimer ce message*). La
durée de l'enregistrement est affichée à côté.

---

## Décodeur CW

Le décodeur CW intégré d'OpsLog (le bouton oreille de la barre d'outils). Il ne
tourne qu'en CW. Guide complet : [Audio et manipulateurs](Audio-and-Keyers-fr).

**Décoder l'audio du récepteur** — active le décodeur. La première utilisation le
télécharge (15 Mo).

**Entrée audio** — *Depuis la radio (réglages Audio)* (défaut) utilise l'entrée
Depuis la radio des Périphériques audio ; ou choisis un périphérique, p. ex.
*DAX RX 1* sur un Flex. Les entrées DAX IQ ne sont pas proposées : ce n'est pas
de l'audio.

**Mode** (aussi modifiable depuis la ligne du décodeur) :

- **Une station** — la meilleure copie, derrière un filtre étroit.
- **Plusieurs stations (filtre large)** — chaque signal CW de la bande passante a
  sa ligne dans le widget *CW — plusieurs stations*. Ouvre le filtre.
- **Pile-up (IQ radio : Flex, TCI)** — décode les appelants dans une fenêtre à
  côté du DX à partir de l'IQ de la radio, pour trouver où le DX écoute.
- **Skimmer (tout le panadapter : Flex, TCI)** — un skimmer CW sur le
  panadapter ; chaque station copiée donnant son indicatif devient un spot.

**Fenêtre depuis le DX** (Pile-up) — la plage explorée, en kHz depuis la
fréquence du DX, **0,5 → 6,5** par défaut. Des valeurs négatives regardent sous
le DX.

**Afficher le widget plusieurs stations seulement en split** (tous les modes sauf
Une station) — le widget ne s'ouvre que lorsque la radio est en split, quand il y
a un pile-up à regarder.

**Afficher les indicatifs du pile-up sur le panadapter** (Pile-up) — chaque
appelant copié devient un marqueur. Coché par défaut ; décoche-le dans un gros
pile-up pour ne garder que le marqueur de report.

**Seulement les stations qui appellent CQ / TEST** (Skimmer) — ne spotte que les
stations qui font le run. Décoché, toute station entendue donnant son indicatif
est spottée.

**Afficher aussi les spots du skimmer dans le cluster et la carte des bandes**
(Skimmer) — décoché, les spots du skimmer ne vont que sur le panadapter.

La tonalité CW doit être **entre 400 et 1200 Hz**.

---

## Modes numériques

Les FT8 / FT4 / FT2, WSPR, RTTY et PSK propres à OpsLog. Les changements
s'enregistrent tout de suite. Guide complet :
[Modes numériques dans OpsLog](Digital-Modes-in-OpsLog-fr).

### Carte son

Commune à tous les modes numériques.

**Entrée audio** — l'audio du récepteur. *Depuis la radio (réglages Audio)*
(défaut) utilise l'entrée Depuis la radio des Périphériques audio. Avec une radio
TCI ou un Icom en réseau, choisis l'entrée audio réseau de la radio.

**Sortie TX** — où part l'audio d'émission. *Vers radio (réglages Audio)*
(défaut) utilise la sortie Vers la radio des Périphériques audio.

**Canal TX** — *Les deux* (défaut), *Gauche*, *Droite* ou *Mono*, pour une
interface qui ne prend qu'un côté du signal stéréo.

**PTT** — comment une émission numérique passe la radio en émission :

- **Auto (PTT du manipulateur vocal, sinon CAT)** (défaut) — le RTS/DTR du
  manipulateur vocal s'il en utilise un ; sinon le CAT avec la commande data.
- **CAT (entrée data)** — toujours le CAT avec la commande data (audio arrière /
  USB).
- **Comme le manipulateur vocal** — exactement le PTT du manipulateur vocal, y
  compris sa case DATA / USB.
- **Aucun (VOX)** — OpsLog ne passe pas en émission.

Si *Tester le PTT* marche mais que le FT8 part sans puissance, essaie *Comme le
manipulateur vocal* avec la case DATA / USB décochée. Voir
[Quel PTT pour les modes numériques](Audio-and-Keyers-fr#quel-ptt-pour-les-modes-numériques).

**Garde-fou TX … min** — minutes sans que le QSO avance avant que l'émetteur
s'arrête, de 1 à 60, **6** par défaut (comme WSJT-X).

### FT8 / FT4 / FT2

**Décoder avec OpsLog** — active le décodeur et l'émetteur intégrés. Décoché
(défaut) si tu utilises WSJT-X, JTDX ou MSHV.

**Profondeur de décodage** — *Rapide*, *Normale* ou *Profonde* (défaut). Baisse-la
sur un PC lent.

**Décodage AP (mon indicatif, celui du DX)** — le décodeur se sert de ton
indicatif et de celui du DX pour sortir des messages plus faibles, marqués a1 à
a6 comme dans WSJT-X. Décoché par défaut.

**Le mode suit le plan de bandes (segments FT8 / FT4 / FT2)** — lors d'un QSY dans
un segment qui en nomme un, le décodeur bascule (14.074 FT8, 14.080 FT4). Coché
par défaut.

**La fréquence TX suit la RX** — la tonalité d'émission suit celle de réception ;
la même chose que *TX = RX* sur le bandeau. Décoché par défaut.

**Split** — *Aucun* (défaut), *Radio (Rig)* (le VFO d'émission bouge, split réglé
sur la radio), *Fake It* (le VFO bouge par pas de 500 Hz le temps de l'émission
pour que la tonalité reste entre 1500 et 2000 Hz). Radio ou Fake It gardent la
pleine puissance pour une tonalité au bord du filtre d'émission.

### En CQ

**Ordre des appelants** — quel appelant est servi en premier : *Off* (dans
l'ordre du décodage), *Meilleur S/N* (défaut), *Plus lointain*.

**Message spécial : le RR73 donne aussi son report au suivant** — le message
combiné façon DXpédition, p. ex. `K1ABC RR73; DL1XYZ <F4XYZ> -12`. Décoché par
défaut.

**Abandonner une station muette après … envois (0 = jamais)** — en CQ, laisse
tomber un appelant qui ne répond plus après ce nombre de répétitions et passe au
suivant. 0 par défaut.

**Arrêter d'appeler une station muette après … envois (0 = jamais)** — quand
c'est **toi** qui appelles une station, l'émission s'arrête après ce nombre
d'appels sans réponse. 0 par défaut (une expédition répond à son rythme).

**Ne répondre qu'à ceux qu'on appelle (CQ JA : que les JA)** — après un CQ dirigé
(CQ NA, SA, EU, AS, AF, OC, AN, JA), seules les stations de là-bas reçoivent une
réponse.

### PSK Reporter

**TX sur le créneau libre que PSK Reporter trouve chez le DX** — en appelant un
DX, le premier message part là où sa bande passante est dégagée selon PSK
Reporter. Demande l'analyse PSK Reporter active (Réglages → DXHunter).

**Aussi en CQ, pour la station qui nous répond (PSK Reporter sur toute la
bande)** — la même chose pour une station qui répond à ton CQ. Disponible
seulement quand la case précédente est cochée et que l'analyse PSK Reporter
couvre toute la bande.

**Envoyer mes décodages à PSK Reporter** — envoie les stations entendues par le
décodeur d'OpsLog, toutes les 5 minutes. Laisse décoché si WSJT-X ou MSHV fait
déjà les rapports pour toi.

Le bas de la page affiche l'état du décodeur (*Dernier créneau … : N décodages*)
et toute erreur. L'émission se fait en haut de l'onglet des décodages FT.
