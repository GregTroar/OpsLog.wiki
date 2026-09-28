# OpsLog

> 🇬🇧 This page in English: **[Home](Home)**

Un carnet de trafic radioamateur moderne et rapide pour **Windows** — saisie à la
Log4OM, CAT en temps réel pour **OmniRig**, **FlexRadio/SmartSDR** natif,
**Icom CI-V** (USB *et* à distance par internet, en remplacement de RS-BA1),
**Yaesu**, **Kenwood**, **Xiegu** et **TCI** (SunSDR / Expert Electronics) — avec
le **partage du CAT** pour que WSJT-X et compagnie utilisent la même liaison
radio — un cluster DX avec alertes sur les spots, le suivi des diplômes, des
cartes, la journalisation en contest, la gestion des QSL et un créateur de cartes
QSL.

Construit avec **Wails v2** (backend Go + frontend React/TypeScript), en **Go
pur** (sans CGO). SQLite contient la configuration ; le journal peut être le
fichier SQLite local *ou* une base **MySQL partagée**, pour que plusieurs
opérateurs tiennent un seul log. Entièrement thémable et bilingue (anglais /
français).

Développé par **F4BPO**.

## Nouveau ici ? À lire en premier

1. **[Installation](Installation-fr)** — téléchargement / compilation et premier
   lancement.
2. **[Prise en main](Getting-Started-fr)** — le bandeau de saisie, ton premier
   QSO, le choix d'un profil.
3. **[Pilotage CAT](CAT-Control-fr)** — connecter ta radio (OmniRig, FlexRadio,
   Icom, Yaesu, Kenwood, Xiegu, TCI).

## Ce que fait OpsLog

| Domaine | Pages |
|---------|-------|
| Saisir et gérer les QSO | [Bases du log](Logging-Basics-fr) · [QSO récents et filtres](Recent-QSOs-and-Filters-fr) · [Import et export ADIF](Import-and-Export-ADIF-fr) |
| Piloter la radio | [Pilotage CAT](CAT-Control-fr) · [FlexRadio](FlexRadio-fr) · [Icom](Icom-fr) · [Yaesu](Yaesu-fr) · [Kenwood et Xiegu](Kenwood-and-Xiegu-fr) |
| Opérer d'ailleurs | [Station distante](Remote-Station-fr) (ta radio à la maison, toi n'importe où) · [Icom distant par internet](Remote-Icom-over-the-Internet-fr) |
| Chasser le DX | [Cluster DX et spots](DX-Cluster-and-Spots-fr) · [Cartes et antennes](Maps-and-Antennas-fr) · [Propagation (carte MUF)](Propagation-MUF-Map-fr) |
| Modes numériques | [Modes numériques et GridTracker](Digital-Modes-and-GridTracker-fr) · [Connexions](Connections-fr) |
| Matériel de station | [Amplis et commutateurs](Amplifiers-and-Switches-fr) · [Audio et manipulateurs](Audio-and-Keyers-fr) |
| Satellites | [Satellites](Satellites-fr) |
| Événements et contests | [Contest](Contest-Logging-fr) · [Net Control](Net-Control-fr) · [Multi-opérateur en direct](Multi-Operator-Live-Status-fr) |
| Confirmations | [Diplômes](Awards-fr) · [Gestion des QSL](QSL-Management-fr) · [Créateur de cartes QSL](QSL-Card-Designer-fr) |
| Configuration | [Réglages et données](Settings-and-Data-fr) · [Sécurité](Security-fr) · [Profils et bases de données](Profiles-and-Databases-fr) |
| Quelque chose ne va pas ? | [Dépannage](Troubleshooting-fr) |

## La conception en une ligne

Tout ce que tu configures (réglages, profils, radios, nœuds cluster, listes de
diplômes, modèles de QSL, cache de recherche) vit dans un fichier **SQLite
local**, pour que l'interface soit instantanée. Seuls les **QSO** vivent là où le
profil actif les envoie — SQLite local ou MySQL partagé. Voir
[Profils et bases de données](Profiles-and-Databases-fr).
