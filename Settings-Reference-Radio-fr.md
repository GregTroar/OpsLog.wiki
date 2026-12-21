# Référence des réglages — Radio, manipulateur et antennes

> 🇬🇧 [Settings reference — Radio, keyer and antennas](Settings-Reference-Radio)

Tous les réglages du groupe **Configuration matérielle** des Réglages, dans
l'ordre de la barre latérale : **Interface CAT**, **Rotors**, **Manipulateur
CW**, **microHAM**, **Antenne motorisée**, **Commutateurs d'antennes** et
**Boîtes d'accord**. Cette page dit ce que fait chaque case et quand y toucher ;
les pages de fonctions citées dans chaque section expliquent le fonctionnement.

Sauf mention contraire, les réglages appartiennent au **profil actif** et
s'appliquent quand tu cliques sur **Enregistrer** en bas de la fenêtre des
Réglages.

> Quelques libellés de ces pages ne sont pas encore traduits dans l'interface
> (*Detect radios*, *Host / IP*, *TCP port*, *COM port*, *Stop*, *Park*…) : ils
> sont cités ici tels qu'ils apparaissent à l'écran.

---

## Interface CAT

La liaison avec la radio : OpsLog lit la fréquence, la bande et le mode dans le
bandeau de saisie, et accorde la radio quand tu cliques sur un spot. Contexte :
[Pilotage CAT](CAT-Control-fr).

### Radios

Le bloc du haut contient **une configuration par radio**. Tout ce qui est
en dessous dans le panneau appartient à la radio sélectionnée ici.

- **Radio** (liste) — la radio dont tu modifies les réglages. En changer
  enregistre d'abord la radio en cours. Au quotidien, on change de radio par le
  **bouton CAT de la barre d'état** ; le journal et le reste de la station ne
  bougent pas.
- **Nom (ex. FTDX10)** — le nom affiché dans la liste et sur le bouton de la
  barre d'état. Facultatif, mais utile dès qu'il y a deux radios.
- **+** — ajoute une radio, **copiée sur la radio en cours** : un second poste
  du même type n'a plus que son port à changer.
- **Icône corbeille** — supprime la radio sélectionnée. Grisée tant qu'il n'en
  reste qu'une.
- **MY_RIG** — texte inscrit dans le champ MY_RIG de chaque QSO fait avec cette
  radio (ex. `IC-7610 + PGXL`). Vide, l'ancien comportement est conservé
  (MY_RIG pris dans les conditions de trafic, s'il y en a).

### Réglages communs

- **Activer le CAT** — l'interrupteur général. Décoché, rien ne se connecte,
  même si tout le reste est juste ; un bandeau jaune le rappelle. Décoche-le
  pour loguer sans radio, ou quand un autre logiciel doit tenir le poste.
- **Radio** (marque) — la marque de la radio, ou le logiciel qui la tient :
  *OpsLog Master (remote station)*, *OmniRig (any rig)* (Windows uniquement),
  *FLRig (any rig)*, *Hamlib rigctld (any rig)*, *Elecraft K3 / K4*, *Expert
  Electronics / SunSDR (TCI)*, *FlexRadio (SmartSDR)*, *Icom*, *Kenwood*,
  *Xiegu*, *Yaesu*. Les champs plus bas changent selon ce choix.
- **Connexion** — affiché seulement quand la marque se joint de plusieurs
  façons : *USB / série*, *RS-232 vers Ethernet (pont série)* (Kenwood,
  Elecraft) ou *Protocole réseau propre à la radio* (Icom en LAN/internet).
- **Modèle** — Yaesu seulement ; voir [Yaesu](#yaesu).
- **Intervalle de poll (ms)** — la fréquence à laquelle OpsLog interroge la
  radio, pour toutes les radios. 50 à 2000 ms, 250 par défaut. En liaison série
  chaque poll coûte un aller-retour : augmente si la radio bafouille ou perd des
  commandes, baisse pour un affichage plus vif.
- **Délai CAT (ms)** — une pause entre deux commandes, 0 à 500 ms, 0 par défaut.
  À augmenter seulement pour un poste qui perd les commandes envoyées à la
  suite (certains anciens Kenwood et Yaesu).
- **Port PTT séparé** — passe en émission par la ligne RTS ou DTR d'un port COM
  dédié au lieu de la commande CAT, comme le « PTT method RTS/DTR » de WSJT-X.
  Utilisé par tout ce qui émet par le CAT : FT8, RTTY, voice keyer, partage CAT
  et touche PTT. Enregistré avec cette radio. Laisse *— aucun, PTT par CAT —*
  sauf si ton interface a un port PTT dédié. Ce ne peut pas être le port CAT
  lui-même : pour lui, utilise l'option de ligne PTT propre à la radio (Icom,
  Xiegu). Le bouton **↻** recharge la liste des ports.
- **Ligne PTT** — RTS (par défaut) ou DTR sur ce port séparé. Grisée tant
  qu'aucun port séparé n'est choisi.
- **Décalage transverter** — à cocher quand la radio travaille sur une FI et
  qu'un transverter la porte sur la vraie bande. Le poste affiche sa FI ; OpsLog
  logue, spotte et accorde sur la vraie bande. Laisse décoché pour une radio
  utilisée sur ses propres bandes.
  - **Offset TX (MHz)** — ce qu'il faut ajouter à la fréquence de la radio, ex.
    `116` pour une FI 28 MHz sur 144 MHz. Une valeur négative est acceptée.
  - **Offset RX (MHz)** — le côté réception quand il diffère, pour le trafic en
    bande croisée comme QO-100 (montée en 13 cm, descente en 3 cm). `0` veut
    dire « comme le TX ».
  - **Aucun** — à cocher quand la réception n'a **aucun** décalage (puisque 0
    veut déjà dire « comme le TX »).
- **Mode numérique par défaut (quand le poste indique DIG)** — le mode affiché
  et logué quand la radio (ou OmniRig) dit seulement « numérique ». FT8 par
  défaut ; choisis ce que tu fais le plus (FT4, RTTY, PSK31, JS8…).
- **Mettre la radio en USB pour les modes numériques** — met la radio en USB
  simple pour le FT8 et consorts, au lieu de lui demander un mode data. Pour les
  postes dont le CAT traduit « numérique » par RTTY/FSK. Le QSO reste logué en
  FT8. Décoché par défaut.
- **Envoyer le CW à la radio en CW-R** — pour ceux qui trafiquent toujours en
  CW-R : un clic sur un spot CW met la radio en CW-R. Le QSO reste logué en CW.
  Décoché par défaut.
- **RTTY met la radio en** — *RTTY (FSK)* (par défaut) met la radio dans son
  mode RTTY ; *LSB (AFSK)* ou *USB (AFSK)* la laissent en bande latérale pour un
  logiciel RTTY par carte son. Le QSO est logué en RTTY dans tous les cas. Voir
  [RTTY : AFSK ou FSK](Audio-and-Keyers-fr#rtty--afsk-ou-fsk).
- **Journaliser le protocole CAT** — affiché pour les liaisons Icom, Xiegu,
  Kenwood, Elecraft et Yaesu. Écrit chaque commande et chaque réponse dans le
  journal de diagnostic. À activer pour signaler une radio qui répond bizarrement :
  reproduis le problème, puis désactive-le, il remplit vite le journal.

### Partager le CAT avec les autres logiciels

Une liaison native tient le port de la radio en exclusivité ; le partage permet
à WSJT-X, JTDX, MSHV, Log4OM et aux autres d'utiliser la radio à travers OpsLog.
Voir [Partager la radio](CAT-Control-fr#partager-la-radio-avec-wsjt-x--jtdx--mshv-rigctld).

- **Partager le CAT avec les autres logiciels** — démarre le serveur. Décoché
  par défaut.
- **Protocole** :
  - *Hamlib NET rigctl — WSJT-X, JTDX, MSHV, Log4OM* — dans l'autre logiciel,
    choisis le modèle **Hamlib NET rigctl** sur `127.0.0.1:4532`. Le choix
    habituel.
  - *TCI — Expert Electronics* — pour les logiciels qui parlent TCI (WSJT-X
    Improved, JTDX…), `127.0.0.1:40001`. À essayer quand le split « Fake It » se
    bat avec ta radio.
  - *Kenwood TS-2000 (TCP)* — pour un logiciel qui connaît les radios mais pas
    rigctld : choisis un Kenwood TS-2000 sur un port TCP, `127.0.0.1:4533`.
  - *Station distante OpsLog (CAT + audio)* — fait de ce PC la **station**
    d'une [Station distante](Remote-Station-fr) : un autre OpsLog exploite la
    radio par internet.
- **Port de partage** — chaque protocole a son port : 4532 (rigctl), 40001
  (TCI), 4533 (TS-2000), 8300 (station distante). À changer seulement en cas de
  conflit. Quand ton propre CAT est en TCI, ExpertSDR occupe probablement déjà
  le 40001 et OpsLog le signale : prends un autre port ou partage en Hamlib.

Avec le protocole *Station distante OpsLog* :

- **Secret partagé** — obligatoire, **12 caractères minimum** ; le poste
  d'opération doit saisir le même. Ce port met un émetteur en l'air depuis
  internet.
- **Un poste peut aussi piloter** — **les rotors** / **les amplis**. Décochés
  par défaut : la radio passe avec la liaison, mais tourner ton antenne ou
  mettre ton ampli en l'air, c'est à toi de l'accorder.
- **Audio envoyé en** — le codec que ce bout envoie : *Opus (~55 kbit/s, la
  meilleure voix)*, *Compressé (~55 kbit/s)*, *Voix claire (~90 kbit/s)*, *Non
  compressé (~150 kbit/s)*. Effectif à la prochaine émission. Prends-en un plus
  léger sur une liaison lente.
- **Tampon audio** — 40 / 80 / 120 / 160 ms. Plus = moins de clics sur une
  liaison irrégulière, mais plus de retard.
- **Enregistrer 10 s de l'audio** — écrit un court fichier de ce que ce bout
  envoie à la carte son, à joindre à un signalement sur la qualité du son.

### Touche PTT

- **Activer la touche PTT** — une touche du clavier qui passe en émission tant
  qu'OpsLog a le focus. Elle utilise la méthode PTT de **Réglages → Audio** et
  se rabat sur le CAT. Décoché par défaut.
- **Cliquez pour définir une touche** — clique, puis appuie sur la touche
  (Échap annule). Choisis une touche que tu ne tapes jamais en loguant : Pause,
  Arrêt défil, ou une pédale associée à l'une d'elles. **Effacer** la retire.
- **Mode bascule (appui = émission, nouvel appui = arrêt)** — décoché :
  l'émission dure tant que la touche est enfoncée. Coché : un appui passe en
  émission, le suivant l'arrête.

### OmniRig

Windows uniquement. Règle le port COM, le débit et le modèle **d'abord dans
OmniRig** ; OpsLog ne choisit que le slot.

- **Slot OmniRig** — *Rig 1* ou *Rig 2*, les deux emplacements d'OmniRig.
- **VFO à lire** — *Selon le fichier radio* (par défaut), *Toujours le VFO A
  (principal)* ou *Toujours le VFO B (secondaire)*. Force un VFO si la fréquence
  paraît figée ou suit le mauvais : certains fichiers de rig déclarent le
  mauvais VFO actif.
- **Ce fichier de rig appelle la CW « PM_CW_L » — cocher si un clic sur un spot
  CW met la radio en CW-R** — certains fichiers de rig associent CW et CW-R à
  l'envers. Coche seulement si la CW sort en CW-R. Effet immédiat.
- **Régler le mode avant la fréquence** — envoie le mode d'abord, puis la
  fréquence. Pour les anciens postes qui perdent le mode après un changement de
  bande. Décoché par défaut.

OpsLog et OmniRig doivent tourner au même niveau de privilèges (tous deux
normaux, ou tous deux « en tant qu'administrateur »), sinon ils ne se voient
pas.

### FLRig

FLRig s'installe, se configure et se lance hors d'OpsLog : c'est lui qui tient la
radio, OpsLog l'interroge.

- **Adresse FLRig** — `127.0.0.1` sauf si FLRig tourne sur une autre machine.
- **Port** — 12345, le défaut de FLRig. À changer seulement si tu l'as changé
  dans FLRig.

### Hamlib rigctld

rigctld s'installe, se configure et se lance hors d'OpsLog, avec ton modèle de
poste et ton port série (ex. `rigctld -m 1035 -r COM5 -s 38400 -t 4532`).

- **Adresse rigctld** — `127.0.0.1`, ou la machine qui tient la radio (un PC de
  station, un Raspberry Pi…).
- **Port** — 4532, le défaut de Hamlib. Si OpsLog **partage** aussi le CAT en
  rigctl sur le même port de ce PC, OpsLog s'interrogerait lui-même : un
  avertissement s'affiche, change l'un des deux.

### FlexRadio

Seule la liaison se règle ici ; les spots sur le panadapter, les antennes et la
puissance par bande et les options DAX sont dans **Réglages → FlexRadio**. Voir
[FlexRadio](FlexRadio-fr).

- **IP FlexRadio** — l'adresse de la radio sur ton réseau.
- **Port** — 4992, le port de l'API SmartSDR. Ne pas toucher.
- **Detect radios** — écoute la diffusion des radios sur le réseau local et les
  liste ; clique sur l'une pour remplir l'adresse et le port. Si rien n'est
  trouvé, vérifie que la radio est sur le même réseau ou saisis l'adresse.
- **Joindre la radio par SmartLink (sans VPN ni redirection de port)** — pour
  une radio qui n'est pas sur ce réseau. Il **remplace** l'adresse ci-dessus,
  grisée tant qu'il est coché. Décoche-le pour revenir au réseau local.
  - **E-mail FlexRadio** / **Mot de passe** — ton compte SmartLink. Le mot de
    passe est envoyé à FlexRadio pour obtenir un jeton, puis oublié ; OpsLog ne
    garde que le jeton. **Se connecter à SmartLink…** lance la connexion.
  - **se connecter par le navigateur à la place** — si FlexRadio refuse la
    méthode directe : **Ouvrir le navigateur…**, connecte-toi, puis copie toute
    l'adresse où le navigateur a abouti dans **Adresse de la page où le
    navigateur a abouti** et clique sur **Valider**.
  - **Radio** — une fois connecté, choisis laquelle de tes radios joindre.
  - **Se déconnecter** — oublie le jeton.

### Icom

Choisis *Icom*, puis la **Connexion** : *USB / série* ou *Protocole réseau
propre à la radio*. Voir [Icom](Icom-fr) et
[Icom distant par internet](Remote-Icom-over-the-Internet-fr).

USB / série :

- **Port CI-V Icom** — le port COM de la radio. Tu peux saisir un port aussi
  bien que le choisir (sous Linux, un chemin stable `/dev/serial/by-id/…`).
- **Débit (baud)** — doit correspondre au débit CI-V de la radio (1200 à 115200,
  115200 par défaut). Les anciens postes derrière un convertisseur CT-17
  peuvent demander 1200 à 9600.
- **Modèle de poste** — règle la bonne adresse CI-V et adapte la console (pas
  de l'atténuateur, commandes disponibles). *Autre (adresse perso)* permet de
  saisir l'adresse soi-même.
- **Adresse CI-V (hex)** — remplie par le modèle ; à changer seulement si tu as
  changé l'adresse CI-V de la radio.
- **Passage en émission** — *Commande CI-V* (par défaut), *RTS* ou *DTR*. Un
  IC-706 (toutes ses marks) et un IC-718 n'ont pas de commande PTT en CI-V :
  passe-les en émission par la ligne que ton câble relie au PTT.

Sur la radio, mets **CI-V USB Echo Back** sur OFF et fais correspondre le débit
CI-V.

Réseau (le serveur LAN intégré de la radio, à la place de RS-BA1) :

- **IP / nom d'hôte du poste** — l'adresse de la radio, sur le réseau local ou
  par internet.
- **Modèle de poste** et **Adresse CI-V (hex)** — comme ci-dessus.
- **Utilisateur réseau (ID)** / **Mot de passe réseau** — l'ID et le mot de
  passe *Network User1* de la radio.
- **Ports réseau du poste** — contrôle / CI-V / audio. Vide = les 50001 / 50002
  / 50003 d'origine Icom ; à remplir seulement si tu les as changés dans la
  radio.
- **Diffuser l'audio RX par le réseau (expérimental)** — reçoit l'audio de la
  radio par la même liaison. Laisse décoché si le contrôle se comporte mal.
- **Écouter dans les enceintes** — affiché quand le flux est activé. Décoche pour
  garder le flux silencieux ; enregistrements et voice keyer marchent toujours.
  Effet immédiat.

Ferme RS-BA1 et Remote Utility avant de te connecter : la radio n'accepte
qu'une session de ce genre.

### Kenwood et Elecraft

Voir [Kenwood et Xiegu](Kenwood-and-Xiegu-fr). **Connexion** : *USB / série* ou
*RS-232 vers Ethernet (pont série)*.

- **Port COM Kenwood** et **Débit (baud)** (USB / série) — doivent correspondre
  au menu de la radio. 9600 par défaut.
- **Ou par le réseau (hôte:port)** (pont série) — ex. `192.168.1.50:4999` : les
  mêmes commandes CAT en TCP via ser2net ou un adaptateur série-Ethernet. Ce
  n'est ni la prise RJ45 de la radio, ni du Hamlib.
- **Abaisser les lignes DTR et RTS à la connexion** — à cocher seulement si la
  radio passe en émission dès qu'OpsLog ouvre le port (une interface qui lit
  DTR ou RTS comme PTT). Décoché par défaut.
- **Modes data (FT8/PSK…)** — Kenwood seulement : *USB* (par défaut), *DATA A —
  MD6+DT0 (Elecraft K3/K4)* ou *Ne pas changer le mode de la radio*. Sur un
  TS-590 / TS-990, garde USB ou « ne pas changer » (le mode data se règle sur la
  radio) : MD6 tomberait sur FSK. Avec la marque *Elecraft K3 / K4*, les modes
  numériques passent automatiquement en DATA A et cette liste n'apparaît pas.

### Yaesu

Voir [Yaesu](Yaesu-fr).

- **Modèle** — **choisis la radio que tu possèdes** : il choisit entre trois
  protocoles différents. Les postes modernes (FTDX10, FTX-1, FTDX101, FT-991,
  FT-891, FT-710, FT-450, FTDX3000/5000, FT-2000, FT-950, ou *Another modern
  Yaesu*) utilisent le CAT ASCII ; FT-817/857/897, FT-100 et FT-847 le CAT
  binaire à cinq octets ; FT-1000MP et FT-1000/1000D ont le leur. Pour un
  FT-847, le numéro de série décide de l'entrée (les premiers ne se relisent
  pas).

Postes modernes :

- **Port CAT Yaesu** — sur un FTDX10/FTDX101 en USB, c'est le port COM
  **Enhanced**, pas le Standard.
- **Débit (baud)** — doit correspondre au menu de la radio (FTDX10/FTDX101 :
  38400 par défaut).
- **Abaisser les lignes DTR et RTS à la connexion** — comme pour Kenwood :
  seulement si la radio émet dès l'ouverture du port.
- **RTTY en USB (RTTY-U)** — décoché, la radio passe en RTTY-L (la convention
  habituelle) ; coche si ton décodeur FSK attend la bande latérale supérieure.
- **Modes numériques en MOX (MX1)** — décoché, les modes numériques passent en
  émission par `TX1`, comme WSJT-X. Ne coche que si le FT8 émet sans audio en
  `TX1`.

Famille FT-817/857/897 :

- **Port CAT** et **Débit (baud)** (4800 / 9600 / 38400) — règle le menu CAT
  RATE de la radio sur la même valeur.
- **Abaisser les lignes DTR et RTS à la connexion** — comme ci-dessus.

Famille FT-1000 :

- **Port CAT** et **Débit (baud)** (4800 à 38400, 4800 par défaut) — un FT-1000D
  est à 4800 sans menu pour en changer ; le MP propose les autres. Un mauvais
  modèle fausse toutes les fréquences d'un facteur 1,6.

### Xiegu

Voir [Kenwood et Xiegu](Kenwood-and-Xiegu-fr).

- **Port CAT Xiegu** — le port COM de la radio.
- **Débit (baud)** — doit correspondre au menu de la radio (G90 : 19200 par
  défaut).
- **Adresse CI-V (hex)** — l'adresse d'usine de la famille G90/X6100 est `0x70`.
- **Passage en émission** — *Commande CI-V*, *RTS* ou *DTR*. Un **G90 ignore la
  commande PTT en CI-V** : choisis la ligne de ton interface. OpsLog abaisse les
  deux lignes à la connexion, pour que la radio ne passe pas en émission à
  l'ouverture du port.

### Expert Electronics / SunSDR (TCI)

Active d'abord le serveur TCI dans ExpertSDR (Options → TCI).

- **Hôte TCI** — `127.0.0.1` quand ExpertSDR tourne sur ce PC.
- **Port** — 40001 par défaut (ExpertSDR2). ExpertSDR3 utilise le 50001.
- **Afficher les spots cluster sur le panorama** — les spots du cluster DX
  d'OpsLog apparaissent sur le panadapter du SDR. Décoché par défaut.

### OpsLog Master (station distante)

Ce PC est le **poste d'opération** ; la radio est sur un autre OpsLog. Voir
[Station distante](Remote-Station-fr).

- **Adresse de la station** — adresse publique, adresse locale ou adresse de
  réseau superposé (Tailscale, ZeroTier) de la station.
- **Port (TCP + UDP)** — le port réglé sur la station, 8300 par défaut.
- **Secret partagé** — la même chaîne que sur la station, 12 caractères minimum.
- **Audio envoyé en**, **Tampon audio**, **Enregistrer 10 s de l'audio** —
  comme pour la station, ci-dessus ; ici ils portent sur ce que ce poste envoie
  (ton micro). La réception sort sur ton périphérique d'*écoute*, et le
  périphérique d'*enregistrement* sert de micro (Réglages → Audio).

---

## Rotors

Un bloc par rotor, ajouté par **Ajouter un rotor** et supprimé par l'icône
corbeille. Contexte : [Cartes et antennes](Maps-and-Antennas-fr#les-rotors).

### Pour chaque rotor

- **Nom** — le nom du rotor sur la boussole (par défaut *Rotor 1*, *Rotor 2*…).
  Le badge **Az** / **Az + Él** à côté dit si cette interface peut suivre un
  satellite.
- **Type de rotator** :

  | Type | Connexion, par défaut |
  |---|---|
  | PstRotator (UDP) | UDP 12000 — active l'écouteur UDP de PstRotator (Setup → Communication → UDP) |
  | Hamlib rotctld (TCP) | TCP 4533, vers un rotctld déjà lancé |
  | Rotator Genius (4O3A, native) | TCP 9006 |
  | GS-232 azimuth controller (microHAM ARCO, ERC) | LAN 4001 ou COM 9600 bauds ; contrôleur réglé sur Yaesu GS-232A |
  | ERC-M by DF9GR (Yaesu G-5500 az/el) | LAN 4001 ou COM 19200 bauds ; émulation GS-232 |
  | Green Heron RT-21 / Hy-Gain DCU-1 (Rotor-EZ, RotorCard DXA) | LAN 4001 ou COM 4800 bauds |
  | Green Heron GH Everywhere (server, TCP) | TCP 17220 |
  | SPID / AlfaSpid (RAS, BIG-RAS, MD-01, MD-02) | COM seulement, 600 bauds |
  | EasyComm II (SatPC32, Gpredict, K3NG…) | TCP 4533 ou COM 9600 bauds |
  | Prosistel (D series, Combi-Track) | LAN 4001 ou COM 9600 bauds |
  | Virtual (no hardware — steers relays) | aucune : une direction que lisent les règles de relais (four-square, antennes commutées) |

  Choisir un type remplit son port et son débit par défaut.
- **Rotator n°** — Rotator Genius seulement : laquelle de ses deux sorties est ce
  rotor.
- **Ce Rotator Genius pilote deux rotors (en ajoute un second)** — fait d'une
  entrée Rotator Genius deux rotors, chacun avec son nom, son antenne, son
  décalage et ses bandes.
- **Protocole SPID** — *Rot2Prog (RAS, BIG-RAS/HR, MD-01, MD-02)*, az + él à 600
  bauds, ou *Rot1Prog (azimuth only)* à 1200 bauds. Doit correspondre au
  contrôleur ; un mauvais choix ne répond jamais.
- **Modèle Prosistel** — *Série D — azimut*, *Série D — élévation*,
  *Combi-Track — azimut + élévation*, *Élévation D avec azimut CBOX*. Pas
  cosmétique : un D parle en degrés entiers et un Combi-Track en dixièmes, le
  mauvais modèle tourne donc l'antenne dix fois trop loin.
- **Connection** — *Network (LAN)* ou *USB (serial COM)*, pour les types qui
  ont les deux.
- **COM port** + débit (série) — le port et la vitesse du contrôleur ; doivent
  correspondre au contrôleur.
- **Host / IP** + **TCP port** / **UDP port** (réseau) — l'adresse du
  contrôleur, du pont ou du logiciel. `127.0.0.1` pour PstRotator sur ce PC.
- **Ce rotor possède un axe d'élévation (VHF / satellite)** — PstRotator,
  rotctld et Prosistel seulement, là où OpsLog ne peut pas le savoir : coche si
  le mât a vraiment un moteur d'élévation, pour pouvoir le choisir pour le suivi
  satellite.
- **Amplitude du rotor** — 360° ou 450°, pour les contrôleurs qu'OpsLog pilote
  lui-même (ERC-M, EasyComm). 450° laisse un passage traverser le nord sans
  dérouler ; garde 360° sauf si le mât a vraiment le recouvrement.
- **Décalage °** — l'écart entre ce que dit le contrôleur et l'endroit où vise
  l'antenne (un capteur monté de travers de quelques degrés). Ajouté à chaque
  lecture et retiré de chaque ordre. 0 par défaut.
- **Antenne** — affiché avec plus d'un rotor : *Antenne standard* ou
  *Motorisée (Ultrabeam/SteppIR)*. Ne mets *Motorisée* que sur le rotor qui
  porte l'antenne motorisée.
- **Rotation intelligente** — antenne motorisée seulement : tourne vers le plus
  proche du cap et de son opposé et inverse le diagramme de l'antenne, ce qui
  épargne le rotor.
- Ligne **Bande** — les bandes que porte ce mât. Une bande n'appartient qu'à un
  rotor à la fois : prise ailleurs, elle affiche le nom de l'autre rotor, et un
  clic la déplace ici. Au changement de bande, la boussole passe au rotor qui
  porte la bande.
- Ligne **Offset °** (sous chaque bande cochée) — un décalage pour cette bande,
  ajouté à celui du rotor ; ex. un dipôle 40 m fixé à 90° de la tribande.
- **Nom du rotor 2**, **Décalage ° 2**, **Antenne rotor 2** (et sa ligne de
  bandes) — le second rotor d'un Rotator Genius double.
- **Tester (pointer vers 0°)** / **Tester rotor 1** / **Tester rotor 2** —
  vérifie la liaison. PstRotator et un Rotator Genius sont envoyés à 0° ; un
  SPID, un ARCO, un DCU-1 ou un GH Everywhere sont seulement interrogés sur
  leur azimut, et rien ne bouge.

### Pour tous les rotors

- **Stop** — arrête tous les rotors. **Park** — PstRotator seulement, l'envoie à
  sa position de parking.
- **Cadran** — *Carte du monde (nouveau)* ou *Cadran classique* pour le widget du
  rotor.
- **Mode compact** — seulement le cadran et les azimuts courte/longue distance ;
  les boutons de rotation rapide et les commandes sont masqués, et tu tournes
  l'antenne depuis la pastille de cap du bandeau de saisie.
- **Boutons de rotation rapide** — jusqu'à huit boutons, chacun un **Nom**
  (6 caractères) et un azimut. Ils sont calculés au départ depuis ton carré :
  ils visent ces régions depuis chez toi. **Ajouter un bouton** en ajoute un, la
  corbeille en retire un, **Recalculer depuis mon carré** les remet à zéro
  (après un déménagement, par exemple).

---

## Manipulateur CW

Contexte : [Audio et manipulateurs](Audio-and-Keyers-fr#le-manipulateur-cw).

### Général

- **Activer le manipulateur CW (affiche le panneau)** — active le manipulateur et
  affiche son panneau et ses touches de macros.
- **Moteur du manipulateur** :
  - *WinKeyer (K1EL, série)* — un WK1/2/3 sur un port COM.
  - *Port série (DTR=CW / RTS=PTT)* — OpsLog manipule lui-même une ligne série
    (Yaesu SCU-17, interface maison, second port du FTDX10).
  - *Icom CI-V (keyer de la radio)*, *Yaesu (keyer de la radio)*, *Kenwood /
    Elecraft (keyer de la radio)*, *FlexRadio (CWX)*, *TCI (SunSDR / Expert
    Electronics)*, *Hamlib rigctld (keyer de la radio)* — le manipulateur intégré de la radio, par la liaison CAT déjà
    ouverte. La marque CAT doit correspondre ; un avertissement le signale
    sinon.
- **ÉCHAP efface aussi l'indicatif (sinon ÉCHAP arrête seulement la
  transmission)** — décoché, Échap arrête seulement la CW ; coché, il vide aussi
  le champ indicatif.
- **ESM — Entrée envoie le message (CW)** — à la N1MM : Entrée envoie F1 / F2 /
  F3 selon l'étape du QSO au lieu de loguer directement.
- **Connecter le manipulateur au démarrage d'OpsLog** — moteurs WinKeyer et série
  seulement. Laisse décoché si le manipulateur n'est pas toujours branché.
- **Suivre la vitesse du correspondant (décodeur CW)** — envoie à la vitesse que
  lit le décodeur CW, plus le décalage en **WPM** à côté (−20 à +20, négatif =
  plus lent).
  - **Contest : seulement en S&P, pas en RUN** — garde ta propre vitesse quand
    tu appelles CQ en concours.

### Manipulateurs des radios (Icom, Yaesu, Kenwood / Elecraft, FlexRadio, TCI)

- **Vitesse (WPM)** — le seul réglage qu'OpsLog envoie ; poids, sidetone et mode
  paddle restent ceux de la radio. Le keyer Yaesu marche sur FTDX101 / FT-991A /
  FT-710 ; un FTDX10 le refuse (prends le moteur série). TCI n'a pas de
  correction en frappe anticipée. FlexRadio exige le break-in activé ; Icom le
  break-in SEMI ou FULL.

### Moteur port série

- **Port COM de manip** — le port dont les lignes manipulent la radio. Ni le port
  CAT ni le port PTT séparé du CAT, déjà ouverts.
- **Ligne de manip CW** — *DTR = CW, RTS = PTT* (par défaut) ou *RTS = CW, DTR =
  PTT*.
- **Vitesse (WPM)** — 10 à 99.
- **Farnsworth** — vitesse des caractères pour l'espacement Farnsworth ; 0 =
  désactivé.
- **Lead-in (ms)** / **Tail (ms)** — délai entre le PTT et le premier élément, et
  maintien du PTT après le dernier. Actifs seulement avec **Manipuler la ligne
  PTT**.
- **Manipuler la ligne PTT** — lève la ligne PTT pendant l'envoi. Coché par
  défaut avec ce moteur : sans lui, la radio repasse en réception entre les
  mots.
- **Inverser le keying (actif-BAS)** — à cocher seulement si la radio émet au
  repos ou manipule à l'envers.
- **Clé basée (maintenir)** — un bouton de test : maintient la ligne de manip
  tant qu'il est enfoncé (10 s au plus). Regarde le voyant TX en changeant un
  réglage à la fois.

### Moteur WinKeyer

- **Port série** — le port COM du WinKeyer.
- **Baud** — 1200 (le standard WinKeyer) ou 9600.
- **Vitesse (WPM)** — 10 à 99, 25 par défaut.
- **Poids** — 10 à 90, 50 par défaut : le poids des éléments.
- **Lead-in (ms)** / **Tail (ms)** — avance et maintien du PTT autour de l'envoi
  (10 / 50 par défaut).
- **Ratio (33-66)** — rapport trait/point, 50 = le 3:1 standard.
- **Farnsworth** — 0 = désactivé.
- **Sidetone (Hz)** — la tonalité d'écoute du manipulateur, 600 par défaut.
- **Mode paddle** — Iambic B, Iambic A, Ultimatic ou Bug.
- **Inverser les paddles** — pour un gaucher ou un paddle câblé à l'envers.
- **Auto-espacement** — le manipulateur insère l'espace entre lettres quand tu
  marques une pause au paddle.
- **Manipuler PTT** — le manipulateur commande sa sortie PTT pendant l'envoi.
- **Écho série** — le manipulateur renvoie à OpsLog chaque caractère qu'il
  transmet.
- **Le potentiomètre de vitesse ne règle rien** — la vitesse se règle seulement
  dans OpsLog et le bouton du manipulateur est ignoré (« Pot controls :
  Nothing » de DXLog). Pour une station en remote, où le bouton reste là où on
  l'a laissé.
- **Sortie de manipulation** — *Sortie 1*, *Sortie 2* ou *Les deux* : quelle
  sortie du manipulateur attaque la radio. Selon ton câblage.
- **Maintien du PTT** — 1 mot + 1 / 2 / 4 / 8 points : durée du PTT après un
  envoi au paddle, proportionnelle à la vitesse. Au paddle seulement.
- **Journaliser le protocole du keyer (diagnostic)** — écrit chaque octet
  échangé avec le manipulateur dans le journal de diagnostic, pour un
  signalement de bug. Désactivé au prochain démarrage.

### Macros de messages CW (F1…)

Douze touches, F1 à F12, chacune avec :

- **Libellé** et texte **Normal** — ce que le bouton affiche et envoie.
  Variables :
  `<MY_CALL> <CALL> <STX> <STRX> <MY_NAME> <HIS_NAME> <MY_QTH> <GRID> <CONT_TX> <n>` ;
  `*` = mon indicatif, `!` = son indicatif ; `<LOGQSO>` logue le QSO à cet
  endroit ; prosignes `<AR> <BT> <KN> <SK> <BK>`. Une touche vide est masquée.
- **Libellé concours** et texte **Concours** — envoyés à la place pendant une
  session de concours. Laisse-les vides pour garder la version normale de cette
  touche.

---

## microHAM

**Windows uniquement** (microHAM Router n'existe pas ailleurs). Joue les
mémoires d'un manipulateur microHAM par le port de contrôle de Router. Ces
réglages ont leur propre bouton **Enregistrer** et valent pour toute la station,
pas par profil. Voir [Keyer microHAM](Audio-and-Keyers-fr#keyer-microham-router).

- **Activer le contrôle microHAM** — affiche le bouton microHAM dans la barre
  d'outils.
- **Port de contrôle Router** — le port COM virtuel que Router attribue au canal
  CONTROL du keyer (ni le port CAT ni le port CW). **↻** recharge la liste.
- **Pause boucle CQ (s)** — 0 à 9 secondes entre deux répétitions d'un message
  en boucle, 3 par défaut.
- **Boutons de focus MK2R (SO2R)** — ajoute les boutons de focus radio TX/RX
  d'un MK2R/MK2R+. Laisse décoché sur un keyer à une seule radio.
- **Noms des messages** — les libellés des neuf boutons de mémoire (12
  caractères au plus) ; vides, ils affichent M1…M9.
- **Enregistrer** — enregistre cette page. Le point à côté indique si le port est
  connecté, ou la dernière erreur.

---

## Antenne motorisée

L'antenne motorisée (Ultrabeam / SteppIR). Contexte :
[Cartes et antennes](Maps-and-Antennas-fr#antennes-motorisées-ultrabeam--steppir).

- **Activer le contrôle de l'antenne** — se connecte au contrôleur et affiche le
  widget de l'antenne.
- **Type d'antenne** — *Ultrabeam* ou *SteppIR*.
- **Connexion** — *Réseau (TCP)* (un pont série-Ethernet) ou *Série (COM)*.
- **Port série** — le port COM du contrôleur. Pour une Ultrabeam par son câble
  USB, c'est le **second** port du câble. Une SteppIR utilise son port DB9
  **DATA OUT**.
- **Débit** — fixé à 19200 pour une Ultrabeam ; pour une SteppIR, choisis le
  débit réglé dans le contrôleur (9600 par défaut).
- **Host / IP** et **TCP port** — l'adresse et le port du pont (23 par défaut).
- **Suivre la fréquence du rig (accord auto de l'antenne)** — réaccorde l'antenne
  quand la radio bouge. Décoché : l'antenne ne s'accorde que depuis son widget.
  - **Quand l'antenne a le droit de se réaccorder** — *À chaque changement*
    (résonance idéale, moteurs en mouvement permanent), *Au-delà d un pas* (par
    défaut : suit un QSY, ignore la recherche autour) ou *Changement de bande*
    (les moteurs bougent quelques fois par jour).
  - **Pas de réaccord** — 25, 50 (par défaut) ou 100 kHz, en mode *Au-delà d un
    pas*.
  - **Port Flex** — seulement sur un FlexRadio à plusieurs ports d'antenne : le
    port auquel l'antenne est reliée, pour qu'elle suive la slice de ce port.
    *Slice active* (par défaut) suit la slice qui a le focus.
- **Bandes couvertes** — les bandes sur lesquelles l'antenne peut être accordée ;
  clique pour (dé)sélectionner. Sous chaque bande choisie, la fréquence (kHz)
  sur laquelle son bouton de bande accorde. Laisse vide pour le défaut affiché.
- **Inhiber la transmission pendant que l'antenne bouge** — bloque l'émission
  pendant le déplacement des éléments. Nécessite un FlexRadio en mode API ; sans
  effet avec les autres radios.
- **Couper et remettre l'alimentation du contrôleur quand il ne répond plus** —
  pour un contrôleur qui ne revient qu'après débranchement, branché sur une de
  tes cartes de relais. Ne se déclenche jamais en émission.
  - **Relais** — la carte, puis le relais qui alimente le contrôleur.
    **Vérifie deux fois le numéro** : il commute le secteur sans personne
    devant.
  - **Muet pendant (s)** — combien de temps le contrôleur doit rester muet avant
    une coupure (180 par défaut, 30 au minimum).
  - **coupé (s)** — combien de temps l'alimentation reste coupée (10 par
    défaut).
  - **essais** — combien de coupures avant d'abandonner jusqu'à ce qu'il
    réponde de nouveau (3 par défaut).
- **Tester la connexion** — ouvre la liaison et attend une trame de statut.

---

## Commutateurs d'antennes

**Marque** choisit le commutateur que tu **regardes**, pas celui que tu as :
chaque marque garde sa propre case d'activation, et plusieurs peuvent tourner
en même temps. Voir [Amplis et commutateurs](Amplifiers-and-Switches-fr).

### Antenna Genius (4O3A)

En TCP sur le port 9007, seule l'adresse est nécessaire.

- **Enable Antenna Genius control** — se connecte et affiche le widget de
  commutation A/B.
- **Host / IP** — l'adresse du commutateur.
- **Mot de passe distant** — seulement pour joindre le commutateur à distance ;
  vide sur le réseau local.
- **Utiliser l'antenne sélectionnée comme MY_ANTENNA** — inscrit l'antenne
  sélectionnée sur le commutateur dans chaque QSO, avant l'antenne par défaut de
  la bande. Décoché par défaut : laisse-le décoché si tes antennes portent des
  noms différents dans le commutateur et dans les conditions de trafic.
- **La prise ANT1 de la radio est câblée sur** — *Port A* ou *Port B*. Le câblage
  de la station, que ni la radio ni le commutateur ne peuvent dire ; ANT2 va
  alors sur l'autre port.

### qro.cz Easy Controller

Easy Controller (IP) devant un commutateur 6 vers 2.

- **Activer le contrôleur qro.cz** — se connecte et affiche le widget.
- **Host / IP** — l'adresse du contrôleur.
- **Port** — 59 sur les appareils vus jusqu'ici.
- **Noms des antennes** — six noms ; le contrôleur ne renvoie qu'un numéro, ce
  sont donc eux que le widget affiche.

### microHAM TRIO

Bêta. Affiche la radio qui a le focus et ses six antennes, et en sélectionne
une.

- **Se connecter au microHAM TRIO** — se connecte au boîtier.
- **Host / IP** — l'adresse de la TRIO (ex. `trio.local`).
- **Utilisateur web** / **Mot de passe web** — seulement si un mot de passe web
  est réglé sur la TRIO.
- **Entrée du TRIO où est la radio pilotée par OpsLog** — *La radio qui a le
  focus, quelle qu'elle soit* (par défaut), ou RADIO 1 / 2 / 3. Le TRIO ne
  décrit et ne commute que la radio qui a le focus ; OpsLog ne change d'antenne
  que si c'est la sienne, et jamais en émission.

Le TRIO n'accepte qu'une session réseau à la fois : tant qu'OpsLog est connecté,
sa page web dans un navigateur est déconnectée, et inversement.

---

## Boîtes d'accord

Comme pour les commutateurs, **Marque** choisit la boîte que tu regardes ;
chacune garde sa propre case d'activation.

### Tuner Genius XL (4O3A)

- **Activer le contrôle du Tuner Genius** — se connecte et affiche le widget et
  les cartes de la boîte d'accord.
- **Host / IP** — l'adresse de la boîte. Le port TCP est fixé à 9010.
- **Code distant** — seulement pour joindre la boîte à distance ; vide sur le
  réseau local.

### Palstar HF-AUTO

Coupleur automatique sur port série.

- **Activer le Palstar HF-AUTO** — se connecte et affiche le widget du coupleur.
- **COM port** — le port série du coupleur.
- **Baud** — 4800 (par défaut), 9600, 19200 ou 38400 ; selon le coupleur.
- **Suivre la fréquence TX** — envoie au coupleur la fréquence d'émission de la
  radio une fois qu'elle est stable un instant, pour qu'il se prépositionne sur
  la bande. Laisse décoché pour n'accorder que depuis le coupleur lui-même.
- **Charge fictive sur ANT3** — à cocher seulement si une charge fictive est
  branchée sur la sortie ANT3 du coupleur : active la commutation vers la charge
  (ANT3 en bypass, et retour).
