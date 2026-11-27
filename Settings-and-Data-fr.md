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

La fenêtre Réglages range ses sections en quatre groupes, dans l'arbre de
gauche. Chaque ligne ci-dessous est une section, dans l'ordre de l'arbre.

### Trouver un réglage : la case de recherche

En haut de l'arbre, **Rechercher un réglage…** le filtre à mesure que tu tapes.
Elle cherche dans le nom des sections **et dans ce que dit leur panneau** : tape
le mot que tu cherches plutôt que de deviner où il se trouve — `baud` trouve
Rotors et Interface CAT. Les groupes qui contiennent un résultat s'ouvrent
d'eux-mêmes ; vide la case pour retrouver l'arbre entier. *Rien trouvé* veut
dire qu'aucun panneau n'emploie ce mot.

### Configuration utilisateur

| Section | Ce qu'elle règle |
|---------|---------|
| **Informations station** | tes indicatifs de station, d'opérateur et de titulaire, ton nom, ton locator, ton pays, tes zones, ton adresse, et tes propres SOTA / POTA / IOTA / WWFF / SIG — inscrits en MY_* sur chaque QSO |
| **Profils** | créer, dupliquer, supprimer et activer les profils de station ([Profils et bases de données](Profiles-and-Databases-fr)) |
| **Conditions d'opération** | tes radios et les antennes de chacune, par bande — remplit MY_RIG et MY_ANTENNA ([Prise en main](Getting-Started-fr)) |
| **Plan de bande** | limites de bande et segments de mode par région IARU, et si le mode suit la fréquence ([Pilotage CAT](CAT-Control-fr)) |
| **Satellites** | le site de ton antenne satellite, les prévisions de passage, la mise à jour des éléments et le rotor qui suit ([Satellites](Satellites-fr)) |
| **Confirmations** | le statut QSL / eQSL / LoTW avec lequel chaque nouveau QSO démarre ([Statuts de confirmation par défaut](#statuts-de-confirmation-par-défaut)) |
| **Diplômes** | les diplômes que tu suis, et la liste des districts russes (RDA) ([Diplômes](Awards-fr)) |
| **Services externes** | QRZ.com, Club Log, HRDLog.net, eQSL, LoTW, Cloudlog/Wavelog, CRX Cloud, DXNode, HAMLOG.online, HamQTH, POTA et OpsLog On Air, chacun avec son propre moment d'envoi ([Gestion des QSL](QSL-Management-fr) · [OpsLog On Air](OpsLog-On-Air-fr)) |

### Configuration logicielle

| Section | Ce qu'elle règle |
|---------|---------|
| **Général** | langue, affichage des dates et des fréquences, région IARU, thème, volets de la vue principale, Super Check Partial, regroupement des modes numériques, vérification des mises à jour et code beta, chiffrement des mots de passe, exceptions ClubLog et Most Wanted ([Sécurité](Security-fr)) |
| **Apparence** | couleur des lignes selon le statut QSL, lignes alternées, bandeau de saisie en bas, couleurs de la matrice bande/mode, utilisateurs LoTW sur la carte de bande |
| **E-mail (SMTP)** | le serveur d'envoi, et les messages des enregistrements et des cartes QSL OpsLog ([Gestion des QSL](QSL-Management-fr)) |
| **Recherche d'indicatif** | QRZ.com / HamQTH en principal et en secours, options d'affichage, le cache de recherche |
| **Listes → Bandes** | les bandes que l'interface propose ([plus bas](#bandes-et-modes--tes-listes-partout)) |
| **Listes → Modes & RST par défaut** | les modes proposés, leur RST par défaut, et les listes RST ([plus bas](#bandes-et-modes--tes-listes-partout)) |
| **DX Cluster** | les nœuds telnet (le premier activé est le maître), la surveillance des ouvertures de bande ([Cluster DX et spots](DX-Cluster-and-Spots-fr)) |
| **DXHunter** | ce que tu chasses — nouveau ou non confirmé, POTA, SOTA, comtés, préfixes, États, zones, carrés — plus Chase new, l'analyse PSK Reporter, la liste de surveillance et l'appel automatique ([Modes numériques et GridTracker](Digital-Modes-and-GridTracker-fr)) |
| **Connexions** | UDP en entrée et en sortie, et messages personnalisés sur changement de bande, QSO, rotor ou recherche ([Connexions](Connections-fr)) |
| **ADIF → Moniteur ADIF** | fichiers ADIF et dossiers de dépôt surveillés pour les QSO journalisés par d'autres logiciels (fldigi, N1MM, VarAC), importés dès qu'ils apparaissent |
| **ADIF → ADIF POST** | les adresses web auxquelles chaque QSO journalisé est envoyé en ADIF |
| **Synchro entre PC** | le dossier partagé par lequel tes PC échangent leurs contacts ([Synchro entre PC](Sync-Across-PCs-fr)) |
| **Publication web** | ton journal en page HTML ou en CSV, envoyé en ligne si tu veux ([plus bas](#publication-web)) |
| **Base de données** | la base de réglages et le journal de ce profil (SQLite ou MySQL), renommer, déplacer, compacter, et la sauvegarde à la fermeture ([Profils et bases de données](Profiles-and-Databases-fr)) |
| **Démarrage auto** | les programmes lancés avec OpsLog, et fermés avec lui si tu veux |

### Maintenance

| Section | Ce qu'elle règle |
|---------|---------|
| **Bases de données** | les données de référence sur le disque — cty.dat, exceptions Club Log, utilisateurs LoTW, MASTER.SCP, comtés US, licences japonaises, RDA — chacune avec sa date, un bouton **Mettre à jour** et un rafraîchissement **Auto** ; et l'[appartenance aux clubs](#appartenance-aux-clubs) |
| **Comtés US** | télécharger la base FCC ULS, et remplir comté, État et locator des QSO US existants ([Diplômes](Awards-fr)) |
| **Licences japonaises** | télécharger le registre des licences japonaises, et remplir préfecture et JCC/JCG des QSO japonais existants |

### Configuration matérielle

| Section | Ce qu'elle règle |
|---------|---------|
| **Interface CAT** | backend radio et connexion, partage du CAT, la liaison station distante ([Pilotage CAT](CAT-Control-fr) · [Station distante](Remote-Station-fr)) |
| **Rotors** | un ou plusieurs rotors : type, connexion, plage, cadran ([Cartes et antennes](Maps-and-Antennas-fr)) |
| **Manipulateur CW** | moteur du manipulateur, ESM, macros, suivi de la vitesse ([Audio et manipulateurs](Audio-and-Keyers-fr)) |
| **microHAM** | les mémoires du manipulateur par le port de contrôle du microHAM Router — Windows seulement |
| **Antenne motorisée** | pilotage Ultrabeam / SteppIR ([Cartes et antennes](Maps-and-Antennas-fr)) |
| **Commutateurs d'antennes** | Antenna Genius (4O3A) ou qro.cz Easy Controller ([Amplis et commutateurs](Amplifiers-and-Switches-fr)) |
| **Boîtes d'accord** | Tuner Genius XL ([Amplis et commutateurs](Amplifiers-and-Switches-fr)) |
| **Amplificateurs** | un ou plusieurs amplis — PowerGenius XL, SPE Expert, ACOM, Elecraft KPA, OM Power, RF2K-S ([Amplis et commutateurs](Amplifiers-and-Switches-fr)) |
| **Alimentations** | une alimentation de labo Modbus RTU sur port série ([Amplis et commutateurs](Amplifiers-and-Switches-fr)) |
| **Wattmètres** | TelePost LP-100A ou MetroPWR FX773 / FX775 ([Amplis et commutateurs](Amplifiers-and-Switches-fr)) |
| **FlexRadio** | antennes et puissance par bande, largeur du panadapter par mode, couleurs des spots — affiché seulement quand le CAT est un Flex ([FlexRadio](FlexRadio-fr)) |
| **Relais automatiques** | les relais du Station Control commutés selon la fréquence, la bande, l'heure ou l'azimut ([Amplis et commutateurs](Amplifiers-and-Switches-fr)) |
| **Périphériques audio** | les cartes son du manipulateur vocal, de l'enregistreur, de l'écoute et de la liaison distante, PTT, niveaux ([Audio et manipulateurs](Audio-and-Keyers-fr)) |
| **Décodeur CW** | l'entrée audio du récepteur et le mode de décodage ([Audio et manipulateurs](Audio-and-Keyers-fr)) |
| **Modes numériques** | le décodeur et l'émetteur FT8/FT4/FT2, WSPR, RTTY et PSK d'OpsLog : audio en entrée et en sortie, PTT ([Modes numériques dans OpsLog](Digital-Modes-in-OpsLog-fr)) |

## Apparence et langue

Quatorze thèmes — des clairs (Clair chaud, Clair froid, Clair sauge, Clair
nordique, Sahara), des sombres (Ardoise tamisé, Sombre chaud, Sombre graphite,
Indigo, Océan, Prune, DXHunter, DXHunter orange) et Contraste élevé — plus
**Auto** (suit le système), dans **Réglages → Général → Thème** ; une
installation neuve démarre en Sombre graphite.

L'interface existe en **anglais, français, allemand, espagnol et
néerlandais** : cinq drapeaux au premier lancement, et les mêmes cinq dans
**Réglages → Général → Langue**, qui bascule aussitôt. Un texte pas encore
traduit s'affiche en anglais. Les notes *Nouveautés* et ce wiki n'existent
qu'en anglais et en français ; **Aide → Manuel (le wiki)** ouvre le wiki
français dans une interface en français, l'anglais sinon.

**Ctrl + molette**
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
- **Publication web** — écrit ton journal dans un fichier destiné à un site,
  conservé en local et envoyé en ligne si tu le souhaites. Voir
  [Publication web](#publication-web) plus bas.
- **Synchro entre PC** ([la page](Sync-Across-PCs-fr)) — fais pointer chaque OpsLog vers le **même**
  dossier, un que tes PC synchronisent déjà (Seafile, OneDrive, Dropbox, un
  partage NAS). Chaque machine y écrit ce qu'elle enregistre et lit celui des
  autres. Les bases de données elles-mêmes ne sont jamais partagées : ce n'est
  donc pas un substitut au journal MySQL
  ([Profils et bases de données](Profiles-and-Databases-fr)).
- **QSL envoyée via** — les anciennes versions d'OpsLog, et beaucoup d'imports
  ADIF, rangeaient le *mode d'envoi* (bureau, direct, électronique) dans le champ
  où va le **manager** QSL. OpsLog propose une fois de déplacer ceux-là vers le
  vrai champ `QSL_SENT_VIA`.

## Publication web

**Réglages → Publication web** transforme ton journal en un fichier qu'un site
peut afficher ; coche **Publier le journal dans un fichier** pour la lancer.

**Le fichier**

- **Format** — une **page HTML** (un seul fichier autonome, rien d'autre à
  envoyer) ou un **CSV**.
- **Dossier de sortie** et **Nom du fichier** — où va la copie locale ; le nom
  est par défaut `log.html` ou `log.csv`.
- **Titre de la page** — vide, c'est ton indicatif.
- **N derniers QSO** — combien de tes contacts les plus récents y figurent (100
  par défaut).
- **Rafraîchir toutes les** — en minutes ; **0** veut dire seulement à chaque
  QSO.

**Colonnes** — **Choisir les colonnes…** ouvre une liste cherchable de tous les
champs d'un QSO, plus **une colonne par diplôme** — ceux livrés avec OpsLog et
ceux que tu as créés — avec la référence pour laquelle ce contact compte. Un
nouveau diplôme est dans la liste dès qu'il existe. Clique sur une colonne
choisie pour la retirer ; l'ordre affiché est celui du fichier. Choisis avec
soin : la page est publique, et la liste contient adresses et e-mails.

**Envoyer par FTP** — facultatif. **Protocole** : **FTP** (non chiffré),
**FTPS** (FTP sur TLS) ou **SFTP** (sur SSH) ; puis **Serveur / port**,
**Utilisateur**, **Mot de passe**, **Dossier distant** et **Nom du fichier
distant**. En SFTP, l'**empreinte du serveur** est enregistrée au premier
contact puis vérifiée à chaque fois ; **Oublier** l'efface si la clé du serveur
a vraiment changé. **Tester la connexion** vérifie les réglages sans rien
envoyer.

**Quand elle publie** — quand tu journalises un QSO, OpsLog attend 15 secondes
avant d'écrire, si bien qu'une série de contacts donne un seul envoi et non un
par QSO ; et selon l'intervalle si tu en as réglé un. **Publier maintenant** le
fait tout de suite, et **Dernière exécution** dit quand c'est parti pour la
dernière fois, ou affiche l'erreur.

Sur la page HTML publiée, un clic sur un en-tête de colonne trie le tableau, un
deuxième inverse le tri et un troisième le remet dans l'ordre de publication.

## Appartenance aux clubs

Plusieurs clubs publient qui en fait partie, et le savoir *avant* d'appeler est
tout l'intérêt : un numéro SKCC est ce que la station d'en face attend, et un
numéro 10-10 **est** l'échange. **Réglages → Bases de données → Appartenance
aux clubs.**

Coche les clubs que tu chasses. Chacun se télécharge aussitôt et se tient
ensuite à jour avec les autres bases (même case **Auto** et même délai). Quand
tu saisis un indicatif, chaque appartenance apparaît en pastille à côté du
pays dans la matrice **Stats (F1)**, numéro compris.

| Liste | Ce qu'elle porte |
|---|---|
| SKCC | le numéro avec sa lettre de classe — 2C Centurion, 3T Tribune, 9S Senator |
| FISTS | le numéro |
| NAQCC | le numéro et le prénom |
| 10-10 | le numéro |
| PODXS 070 | le numéro et le prénom |
| HSC | **quatre clubs dans un seul fichier** — HSC, VHSC, SHSC, EHSC — et les autres indicatifs d'un membre, donc une station qui utilise son deuxième indicatif est reconnue |

### L'écrire dans le journal

ADIF n'a pas de champ « club ». La paire qui convient est **SIG** (groupe
d'intérêt) et **SIG_INFO** (son détail), celle qu'emploient les loggers qui
échangent ces numéros : choisis **un** club dans la case *Écrire dans
SIG / SIG_INFO* et chaque QSO avec un de ses membres portera `SIG=SKCC`,
`SIG_INFO=12345`. Un seul, parce qu'il n'y a qu'une paire de champs : une
station inscrite à quatre clubs doit être classée sous celui que tu chasses.
Rien n'est écrit si tu as rempli l'un des deux toi-même, et les deux ont leur
colonne dans la grille des QSO.

### Ajouter un club à toi

Tout club qui publie un annuaire s'ajoute sans attendre une nouvelle version
d'OpsLog : **Tes propres listes → Ajouter une liste**.

- **Code** — ce qu'affiche la pastille : `FOC`, `YLRL`, `CWOPS`…
- **Nom** — pour la page de réglages.
- **Adresse** — l'URL du fichier. Une feuille Google convient : prends son
  adresse d'export `…/gviz/tq?tqx=out:csv&sheet=<nom>`.
- **Séparateur**, **colonne indicatif**, **colonne numéro** — ouvre le fichier
  dans un éditeur de texte, regarde la première ligne et compte. Les colonnes
  sont numérotées à partir de 1 ; un 0 pour le numéro signifie que le club n'en
  attribue pas.
- **La 1re ligne est un en-tête** — à cocher si le fichier commence par les
  noms de colonnes.

### Ce qui est gardé sur ton disque

Uniquement ce qu'affiche la pastille : indicatif, club, numéro, prénom.
Certains de ces annuaires sont le registre complet du club — adresses
postales, courriels, noms — et un carnet de trafic n'a pas à détenir ça : chaque
fichier est réduit au téléchargement et l'original n'est pas conservé.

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
