# OpsLog

> 🇬🇧 This page in English: **[Home](Home)**

Un carnet de trafic radioamateur moderne et rapide pour **Windows, Linux et
macOS** — saisie à la Log4OM, CAT en temps réel pour une douzaine de familles de
radios, **partage du CAT** pour que WSJT-X et compagnie utilisent la même liaison
radio, un cluster DX avec alertes sur les spots, le suivi des diplômes, des
cartes et des graphes de propagation, la journalisation en contest, la gestion
des QSL et un créateur de cartes QSL.

Construit avec **Wails v2** (backend Go + frontend React/TypeScript), en **Go
pur** (aucune bibliothèque cgo, SQLite comprise). SQLite contient la
configuration ; le journal peut être le fichier SQLite local *ou* une base
**MySQL partagée**, pour que plusieurs opérateurs tiennent un seul log.
Entièrement thémable et bilingue (anglais / français).

Développé par **F4BPO**.

## Nouveau ici ? À lire en premier

1. **[Installation](Installation-fr)** — télécharger ou compiler, et le premier
   lancement.
2. **[Prise en main](Getting-Started-fr)** — le bandeau de saisie, ton premier
   QSO, le choix d'un profil.
3. **[Pilotage CAT](CAT-Control-fr)** — connecter ta radio.

Sur Mac ou sur Linux : **[Windows, Linux et macOS](Platforms-fr)** est la seule
page de différences.

## Avec quoi OpsLog parle

Tout ce qui suit est piloté par OpsLog lui-même, en série, en TCP ou en USB —
sans programme de contrôle tiers entre les deux, à moins que tu n'en veuilles un.

| | |
|---|---|
| **Radios** | Douze backends CAT : OmniRig, FLRig, **FlexRadio/SmartSDR** natif (LAN *et* SmartLink), **Icom CI-V** en USB *et* par internet (en remplacement de RS-BA1), **Yaesu** dans ses trois protocoles (l'ASCII moderne, le binaire des FT-817/857/897/100, la famille FT-1000), **Kenwood** et **Elecraft K3/K4**, **Xiegu**, **TCI** (SunSDR / Expert Electronics), et un autre OpsLog qui tient la radio. → [Pilotage CAT](CAT-Control-fr) |
| **Amplis** | SPE Expert 1.3K/1.5K/2K, ACOM 500S–2020S, Elecraft KPA, PowerGenius XL de 4O3A — plusieurs à la fois, et OpsLog sait répondre aux interrogations de fréquence d'un ampli pour qu'il suive la bande. → [Amplis et commutateurs](Amplifiers-and-Switches-fr) |
| **Coupleurs et commutateurs** | Tuner Genius XL et Antenna Genius de 4O3A, WebSwitch 1216H, KMTronic, Dingtian, relais USB Denkovi. |
| **Rotors** | Deux à la fois, de n'importe quel type : PstRotator, Rotator Genius 4O3A, GS-232 (microHAM ARCO, ERC), ERC-M az/él, Green Heron RT-21 / Hy-Gain DCU-1 / Rotor-EZ, SPID AlfaSpid, EasyComm II. → [Cartes et antennes](Maps-and-Antennas-fr) |
| **Antennes motorisées** | Ultrabeam et SteppIR, qui suivent la fréquence de la radio. |
| **Manipulateurs** | **WinKeyer** K1EL, manipulation par lignes série DTR/RTS, le manipulateur interne de la radio (Icom, Yaesu, Kenwood/Elecraft, TCI) et le **CWX** FlexRadio — plus un keyer vocal. → [Audio et manipulateurs](Audio-and-Keyers-fr) |
| **Alimentations** | Alimentations programmables BSIDE / Wanptek en Modbus. |
| **Services en ligne** | LoTW, QRZ.com, eQSL, ClubLog, HRDLog, POTA, Cloudlog/Wavelog. → [Gestion des QSL](QSL-Management-fr) |

## Ce que fait OpsLog

| Domaine | Pages |
|---------|-------|
| Saisir et gérer les QSO | [Bases du log](Logging-Basics-fr) · [QSO récents et filtres](Recent-QSOs-and-Filters-fr) · [Import et export ADIF](Import-and-Export-ADIF-fr) |
| Regarder tout le journal | [Statistiques](Statistics-fr) |
| Piloter la radio | [Pilotage CAT](CAT-Control-fr) · [FlexRadio](FlexRadio-fr) · [Icom](Icom-fr) · [Yaesu](Yaesu-fr) · [Kenwood et Xiegu](Kenwood-and-Xiegu-fr) |
| Opérer d'ailleurs | [Station distante](Remote-Station-fr) (ta radio à la maison, toi n'importe où) · [Icom distant par internet](Remote-Icom-over-the-Internet-fr) |
| Chasser le DX | [Cluster DX et spots](DX-Cluster-and-Spots-fr) · [Cartes et antennes](Maps-and-Antennas-fr) |
| Savoir quand la bande est ouverte | [Prédiction Voacap](Voacap-Prediction-fr) (bande × heure sur un trajet) · [Propagation (carte MUF)](Propagation-MUF-Map-fr) (le monde) |
| Modes numériques | [Modes numériques dans OpsLog](Digital-Modes-in-OpsLog-fr) (FT8/FT4/FT2, RTTY, PSK, WSPR intégrés) · [Modes numériques et GridTracker](Digital-Modes-and-GridTracker-fr) · [Connexions](Connections-fr) |
| Matériel de station | [Amplis et commutateurs](Amplifiers-and-Switches-fr) · [Audio et manipulateurs](Audio-and-Keyers-fr) |
| Satellites | [Satellites](Satellites-fr) |
| Événements et contests | [Contest](Contest-Logging-fr) · [Net Control](Net-Control-fr) · [Multi-opérateur en direct](Multi-Operator-Live-Status-fr) · [OpsLog On Air](OpsLog-On-Air-fr) |
| Confirmations | [Diplômes](Awards-fr) · [Gestion des QSL](QSL-Management-fr) · [Créateur de cartes QSL](QSL-Card-Designer-fr) |
| Configuration | [Réglages et données](Settings-and-Data-fr) · [Sécurité](Security-fr) · [Profils et bases de données](Profiles-and-Databases-fr) · [Windows, Linux et macOS](Platforms-fr) |
| S'en servir sur deux PC | [Synchro entre PC](Sync-Across-PCs-fr) (un opérateur, un PC de shack et un portable) |
| Quelque chose ne va pas ? | [FAQ](FAQ-fr) · [Dépannage](Troubleshooting-fr) · [Si OpsLog est lent](Performance-fr) |

## La conception en une ligne

Tout ce que tu configures (réglages, profils, radios, nœuds cluster, listes de
diplômes, modèles de QSL, cache de recherche) vit dans un fichier **SQLite
local**, pour que l'interface soit instantanée. Seuls les **QSO** vivent là où le
profil actif les envoie — SQLite local ou MySQL partagé. Voir
[Profils et bases de données](Profiles-and-Databases-fr).
