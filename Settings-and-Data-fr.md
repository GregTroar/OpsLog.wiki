# Réglages et données

> 🇬🇧 [Settings and Data](Settings-and-Data)

## Où vit quoi

Un dossier `data/` contient tout ce qu'écrit OpsLog :

- **Base de réglages** (SQLite) : réglages, profils, radios et antennes, nœuds
  cluster, cache de recherche, listes de diplômes, modèles de QSL. Toujours
  locale.
- **Journal** (`logbook.db`, SQLite) : les QSO, quand le profil journalise en
  local.
- `data/qsl/templates/…` — les modèles de cartes QSL et leurs photos.
- `data/qsl/outbox/…` — les JPEG des cartes QSL envoyées.
- Dossier des enregistrements (configurable) — les WAV/MP3 par QSO.
- Sauvegardes, journaux de diagnostic.

Les chemins sont enregistrés **relativement au dossier**, donc tout le
répertoire OpsLog peut aller sur un autre disque ou un autre PC. Sauvegarde ta
configuration en copiant `data/`. Voir
[Profils et bases de données](Profiles-and-Databases-fr) pour le journal local
ou MySQL.

### Où se trouve ce dossier

| | |
|---|---|
| **Windows** | à côté de `OpsLog.exe` ; si ce dossier est en lecture seule, `%LOCALAPPDATA%\OpsLog` |
| **Linux** | à côté du binaire ; si ce dossier est en lecture seule (un `.deb` installe dans `/usr/bin`), `~/.local/share/OpsLog/data` |
| **macOS** | toujours `~/Library/Application Support/OpsLog/data` |

À côté du programme, c'est la disposition **portable**, et c'est celle à
préférer : le dossier voyage avec le journal. Elle est écartée quand l'endroit
n'est pas accessible en écriture, et sur macOS elle ne sert jamais, parce que
« à côté du binaire » y veut dire *dans le bundle de l'application*, qu'une
recompilation ou un glisser vers Applications emporterait avec lui.

**Le chemin exact est écrit dans le log au démarrage** : c'est la réponse à
« où sont mes données » sur n'importe quelle machine. Voir
[Windows, Linux et macOS](Platforms-fr).

## Carte des réglages

| Section | Contenu |
|---------|---------|
| **Général** | langue, thème, format de date (US / FR / standard), volets de la vue principale, regroupement des modes numériques, Super Check Partial, exceptions ClubLog et Most Wanted |
| **Station** | ton indicatif, ton locator, ton nom, ton adresse (ADIF « ma station ») — les zones CQ/ITU corrigées à la main restent corrigées |
| **CAT** | backend radio et connexion, partage du CAT (rigctld), trace du protocole ([Pilotage CAT](CAT-Control-fr)) |
| **Recherche** | identifiants QRZ.com / HamQTH |
| **Audio** | périphériques du manipulateur vocal et de l'enregistreur, PTT, gains et niveaux, écoute de la réception |
| **Manipulateur CW** | moteur (WinKeyer / série / Icom / Flex CWX / Yaesu / TCI), macros, ESM |
| **Services externes** | LoTW (TQSL), QRZ, eQSL, ClubLog, HRDLog, POTA, Cloudlog/Wavelog |
| **E-mail** | SMTP pour l'eQSL par e-mail et *Envoyer le journal à F4BPO* |
| **Amplificateur / Tuner Genius / Antenna Genius / Rotator / Antenne** | matériel de station ([Amplis et commutateurs](Amplifiers-and-Switches-fr) · [Cartes et antennes](Maps-and-Antennas-fr)) |
| **Base de données** | base de réglages et journal de ce profil, renommer/déplacer |
| **Sauvegarde** | sauvegarde base + ADIF à la fermeture |

## Apparence et langue

Quatre thèmes (clair chaud, sombre chaud, graphite sombre, contraste élevé) plus
**Auto** (suit le système) ; une installation neuve démarre en sombre.
Interface complète en **anglais / français**, avec un choix par drapeau au
premier lancement et un sélecteur dans Réglages → Général. **Ctrl + molette**
zoome toute l'interface (mémorisé ; Ctrl+0 remet à zéro). La barre de titre de la
fenêtre est dessinée par OpsLog — glisse la barre du haut pour déplacer,
double-clic pour agrandir — et la fenêtre se rouvre sur l'écran où elle a été
fermée.

## Intégrations UDP

- **En entrée** : journalisation et statut des QSO WSJT-X / MSHV / JTDX
  (unicast ou multicast), et les paquets d'indicatif distant de DXHunter
  (remplissent l'indicatif, accordent la radio quand le paquet porte
  `<FREQ>`/`<MODE>`).
- **En sortie** : la fréquence courante vers **PstRotator**, les infos radio au
  format **N1MM `RadioInfo`**, ou un **enregistrement ADIF à chaque QSO
  journalisé**.

## Divers

- **Démarrage automatique** de programmes externes (WSJT-X, JTAlert, contrôle de
  rotor…) au lancement, en sautant ceux qui tournent déjà.
- **Vérification des mises à jour** au démarrage, à l'ouverture d'Aide → À
  propos, et toutes les 5 minutes. Un résumé « Nouveautés » apparaît au premier
  lancement après chaque mise à jour.
- **Aide → Envoyer le journal à F4BPO** (affiché quand le SMTP est configuré)
  envoie les journaux de diagnostic directement au développeur.
- **Télémétrie d'usage anonyme** — un battement de cœur une fois par jour
  (identifiant d'installation aléatoire + version + OS ; ni indicatif ni données
  de QSO). Désactivable dans les préférences.
- **Liste des utilisateurs LoTW** — télécharge la liste publique ARRL des
  utilisateurs LoTW et leur date de dernier envoi, ce qui alimente le badge LoTW
  coloré à côté d'un indicatif : vert à moins d'une semaine, ambre d'une à quatre
  semaines, rouge au-delà de trente jours.
- **Publication web** — écrit ton journal dans un fichier destiné à un site :
  une page HTML autonome ou un CSV, conservé en local et envoyé par FTP si tu le
  souhaites. Il est rafraîchi à chaque QSO enregistré et, si tu règles un
  intervalle, périodiquement.
- **Synchronisation par dossier** — fais pointer chaque OpsLog vers le **même**
  dossier, un que tes PC synchronisent déjà (Seafile, OneDrive, Dropbox, un
  partage NAS). Chaque machine y écrit ce qu'elle enregistre et lit celui des
  autres. Les bases de données elles-mêmes ne sont jamais partagées : ce n'est
  donc pas un substitut au journal MySQL
  ([Profils et bases de données](Profiles-and-Databases-fr)).
- **QSL envoyée via** — les anciennes versions d'OpsLog, et beaucoup d'imports
  ADIF, rangeaient le *mode d'envoi* (bureau, direct, électronique) dans le champ
  où va le **manager** QSL. OpsLog propose une fois de déplacer ceux-là vers le
  vrai champ `QSL_SENT_VIA`.

## Bandes et modes : tes listes, partout

Deux éditeurs de listes décident ce que le reste de l'interface propose.

- **Bandes** — choisis celles que tu utilises vraiment. Le bandeau de saisie, la
  grille de créneaux de bande et le sélecteur de carte de bande n'affichent que
  ce qui est dans la colonne de droite, et l'ordre y est l'ordre d'affichage.
- **Modes** — pareil, et partout où l'interface propose un sélecteur de mode,
  elle parcourt cette colonne. Choisir un mode dans le formulaire remplit aussi
  le **RST envoyé/reçu** depuis les valeurs par défaut définies ici, sauf si tu
  as déjà tapé quelque chose.
- **Listes RST** — les choix proposés dans les menus RST du formulaire, par
  famille de mode. Une valeur par ligne (ou séparées par des espaces) ; la
  première est en haut de la liste.

## Statuts de confirmation par défaut

Le statut QSL / eQSL / LoTW / envoi avec lequel chaque QSO démarre — autant pour
un QSO tapé à la main que pour un auto-journalisé en UDP depuis WSJT-X, JTDX ou
MSHV. Laisse un champ vide pour garder la colonne vide sur le QSO. Voir
[Gestion des QSL](QSL-Management-fr), qui explique pourquoi *envoyé = Oui*
signifie qu'un QSO ne sera jamais envoyé.
