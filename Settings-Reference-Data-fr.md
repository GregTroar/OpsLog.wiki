# Référence des réglages — Données, synchro et maintenance

> 🇬🇧 [Settings reference — Data, sync and maintenance](Settings-Reference-Data)

Les réglages qui font entrer et sortir les contacts d'OpsLog, les mettent à
l'abri et tiennent à jour les données de référence. Les sections suivent l'ordre
de la barre latérale : **ADIF** (Moniteur ADIF, ADIF POST), **Synchro entre
PC**, **Publication web**, **Base de données**, **Démarrage auto**,
**Raccourcis clavier**, puis le groupe **Maintenance** (Bases de données, Comtés
US, Licences japonaises).

Retour à la [Référence des réglages](Settings-Reference-fr).

---

## ADIF → Moniteur ADIF

Importe les contacts faits dans un autre programme — fldigi, N1MM, VarAC — comme
s'ils avaient été saisis dans OpsLog : même enrichissement, même contrôle des
doublons, mêmes envois. Plus de détails dans
[Import et export ADIF](Import-and-Export-ADIF-fr#moniteur-adif).

**Activer le moniteur ADIF** — interrupteur général de toute la page. Laisse-le
décoché si tous tes contacts sont saisis dans OpsLog. Décoché par défaut.

**Ajouter un fichier ADIF…** — choisit un fichier journal qu'un autre programme
complète au fil de l'eau. Chaque nouveau contact qui y est écrit est importé
dans l'instant. Un fichier ajouté démarre à sa **fin actuelle** : ce qu'il
contient déjà n'est *pas* importé (fais un import ADIF classique pour
l'historique).

**Case du fichier** (à côté de chaque fichier surveillé) — met en pause la
surveillance de ce fichier sans l'oublier, par exemple quand l'autre programme
ne sert pas.

**Ne plus surveiller ce fichier** (icône corbeille) — retire le fichier de la
liste.

**Dossiers de dépôt → Ajouter un dossier…** — un dossier dans lequel **tout**
fichier ADIF déposé est importé en entier, puis déplacé. Pour les programmes qui
écrivent un nouveau fichier à chaque fois (un par contact ou par session) au lieu
de compléter toujours le même.

**Case du dossier** — met ce dossier de dépôt en pause.

**Archive → Changer** — où les fichiers importés sont déplacés. Par défaut un
sous-dossier `imported` dans le dossier de dépôt ; choisis-en un autre si tu veux
l'archive ailleurs.

**Envoyer aux services externes (pas LoTW)** — par dossier de dépôt. Coché, les
contacts importés depuis ce dossier partent vers tes services externes (QRZ,
Club Log et les autres que tu as activés) comme n'importe quel QSO. Laisse
décoché pour un dossier qui sert à rentrer de vieux journaux ou des contacts déjà
envoyés par l'autre programme. LoTW n'est jamais alimenté d'ici. Décoché par
défaut.

## ADIF → ADIF POST

Envoie chaque QSO enregistré à une adresse web à toi — page de club, serveur de
diplôme, ton site — comme l'ADIF POST de Log4OM, si bien que les instructions
écrites pour Log4OM s'appliquent telles quelles. Plus de détails dans
[Import et export ADIF](Import-and-Export-ADIF-fr#adif-post).

**Ajouter** — crée une nouvelle connexion ; chacune a son bouton en haut. Tu peux
en avoir plusieurs, toutes reçoivent chaque QSO.

**Nom de la connexion** — ton libellé, affiché sur le bouton.

**Activée** — si cette connexion est utilisée. Décoche pour en suspendre une sans
perdre ses réglages.

**URL cible** — l'adresse de la page réceptrice, telle que fournie par celui qui
gère le serveur.

**Méthode** — **POST** (le cas habituel) ou **GET**. Suis les instructions du
serveur.

**Paramètres** (**Clé** / **Valeur**, **Paramètre** pour en ajouter un,
**Retirer** pour en enlever un) — les champs envoyés avec chaque QSO. `<ADIF>`
dans une valeur est remplacé par le contact au format ADIF ; les autres valeurs
partent telles que tapées (mot de passe, indicatif, clé de station…). Une
nouvelle connexion démarre avec `adif = <ADIF>`.

**Réponse attendue si OK** — le texte que le serveur renvoie quand il a accepté
le contact (`OK` par défaut). Si la réponse ne le contient pas, l'envoi compte
comme refusé et une notification s'affiche. Vide : toute réponse réussie est
acceptée.

**Tester avec le dernier QSO** — envoie ton contact le plus récent tout de suite
et affiche la réponse du serveur. À faire après chaque modification.

**Supprimer** — supprime la connexion sélectionnée.

## Synchro entre PC

Un opérateur, plusieurs PC, un seul journal, au travers d'un dossier que tes PC
synchronisent déjà (Seafile, OneDrive, Dropbox, un partage NAS). Chaque PC y
écrit ce qu'il logue et lit ce que les autres ont écrit. Suis l'ordre de mise en
place de [Synchro entre PC](Sync-Across-PCs-fr) — surtout l'étape de l'identité
après avoir copié OpsLog sur une deuxième machine. Pour plusieurs opérateurs qui
loguent en même temps, utilise plutôt un journal MySQL partagé.

**Garder mes contacts à jour sur tous mes PC** — active la synchro. Si OpsLog ne
peut pas écrire dans le dossier choisi, la case se décoche avec une erreur plutôt
que de perdre des contacts en silence. Décoché par défaut.

**Ce PC** — un nom parlant pour cette machine (`shack`, `portable`…), qui sert à
distinguer les PC dans le dossier.

**Dossier → Choisir…** — le dossier partagé. Ce doit être le **même** dossier sur
chaque PC. Ne le fais jamais pointer vers le dossier de données d'OpsLog
lui-même.

**État** (lecture seule) — l'identité de ce PC, la **Dernière vérification**,
le nombre de changements **Envoyés** et **Reçus**, et les autres PC qui ont écrit
dans le dossier, avec *nouveaux contacts en attente* quand l'un d'eux a des
changements pas encore repris.

**Synchroniser maintenant** — vérifie le dossier tout de suite au lieu
d'attendre la prochaine vérification automatique. Disponible seulement quand la
synchro est active.

**Nouvelle identité pour ce PC** — donne une identité neuve à cette machine.
Nécessaire quand OpsLog a été copié depuis un autre PC (la copie porte
l'identité du premier) — OpsLog affiche un avertissement quand il voit deux PC
écrire sous la même identité. Ne t'en sers pas sinon.

## Publication web

Écrit ton journal dans un fichier qu'un site web peut afficher — une page HTML
autonome ou un CSV — et peut l'envoyer en ligne. Plus de détails dans
[Réglages et données](Settings-and-Data-fr#publication-web).

**Publier le journal dans un fichier** — interrupteur général ; le reste de la
page apparaît quand il est coché. Décoché par défaut.

### Le fichier

**Format** — **Page HTML** (un seul fichier autonome avec un tableau triable,
rien d'autre à envoyer) ou **CSV** (pour un site qui construit son propre
tableau).

**Dossier de sortie** / **Parcourir…** — où la copie locale est écrite.

**Nom du fichier** — le nom du fichier local ; vide donne `log.html` ou
`log.csv`.

**Titre de la page** — le titre de la page HTML ; vide = ton indicatif.

**N derniers QSO** — combien de tes contacts les plus récents sont publiés (100
par défaut).

**Rafraîchir toutes les** — minutes entre deux réécritures automatiques. **0**
(défaut) = seulement à chaque QSO — suffisant pour la plupart des stations. Un
minuteur sert quand des contacts arrivent par d'autres chemins (imports,
synchro).

### Colonnes

**Choisir les colonnes…** — une liste avec recherche de tous les champs d'un
QSO, plus une colonne par diplôme qui porte la référence comptée pour chaque
contact. Coche pour ajouter ; les colonnes choisies s'affichent au-dessus de la
liste dans l'ordre de publication, et un clic sur l'une la retire. La page est
publique : réfléchis à deux fois avant d'y mettre noms, adresses et e-mails.

### Envoi

**Envoyer par FTP** — envoie le fichier sur ton serveur web après chaque
publication. Laisse décoché si le dossier de sortie est déjà servi ou
synchronisé vers le web.

**Protocole** — **FTP (non chiffré)**, **FTPS (FTP sur TLS)** ou **SFTP (sur
SSH)**. Préfère FTPS ou SFTP si ton hébergeur les propose : le FTP simple envoie
le mot de passe en clair. Changer de protocole met à jour le port s'il était
encore celui par défaut (21, ou 22 pour SFTP).

**Serveur / port** — le nom du serveur de ton hébergeur et son port.

**Utilisateur** / **Mot de passe** — le compte sur le serveur.

**Dossier distant** — le dossier sur le serveur (par ex. `/www/log`).

**Nom du fichier distant** — le nom sur le serveur ; vide reprend le nom local.

**Empreinte du serveur** / **Oublier** (SFTP seulement) — la clé du serveur,
enregistrée à la première connexion puis vérifiée à chaque fois ; l'envoi
s'arrête si elle change. Ne clique **Oublier** que si tu sais que le serveur a
été réinstallé.

**Publier maintenant** — écrit (et envoie) tout de suite ; le résultat ou
l'erreur s'affiche dessous, avec la dernière exécution.

**Tester la connexion** — vérifie les réglages d'envoi sans rien publier.

## Base de données

Où vivent tes réglages et tes QSO. Le contexte est dans
[Profils et bases de données](Profiles-and-Databases-fr).

**Masquer l’adresse du journal dans la barre d’état** — la barre d'état n'affiche
alors que *MySQL* ou *SQLite* au lieu de l'adresse du serveur ou du chemin du
fichier. Coche-la avant un partage d'écran, un direct ou une vidéo. Décoché par
défaut.

### Base de réglages (réglages + profils)

Tes réglages et tes profils — **pas** tes QSO. Le fichier actuel est affiché,
avec *(par défaut)* ou *(emplacement personnalisé)*. Changer de fichier prend
effet après un redémarrage ; OpsLog propose alors un bouton **Redémarrer
OpsLog**.

**Nouvelle base…** — crée une base de réglages neuve et vide à l'endroit choisi.
Rarement utile : tu repars sans aucun réglage.

**Ouvrir existante…** — utilise un autre fichier de réglages, par exemple
restauré d'une sauvegarde ou rangé sur un autre disque.

**Enregistrer une copie & basculer…** — copie la base de réglages actuelle à un
nouvel endroit et utilise la copie dès lors. La façon habituelle de déplacer tes
réglages sur un autre disque.

**Renommer…** — renomme la base de réglages actuelle en gardant tous tes
réglages ; l'ancien fichier est supprimé au prochain lancement.

**Compacter** — rend au disque la place restée inutilisée dans le fichier après
de grosses suppressions. Sans risque ; utile de temps en temps.

**Ouvrir le dossier** — ouvre le dossier qui contient le fichier.

**Réinitialiser par défaut** (seulement avec un emplacement personnalisé) —
revient à l'emplacement par défaut de la base de réglages.

### Journal

**Journal** — **SQLite — fichier local** ou **MySQL — serveur partagé
(multi-opérateur)**, pour le profil actif. Le changement s'applique tout de
suite. En dessous, OpsLog indique le backend actif, ou prévient quand MySQL est
choisi mais n'a pas pu être joint au démarrage (il tourne alors sur le fichier
local).

Avec **SQLite** :

**Nouvelle base…** — donne à ce profil son propre fichier journal. Un nouveau nom
crée un journal vide ; pratique pour un opérateur invité ou une identité /P
tenue à part.

**Ouvrir existante…** — fait pointer ce profil vers un fichier journal existant,
avec ses QSO.

**Renommer / déplacer…** — renomme ou déplace le fichier journal de ce profil,
en emmenant ses QSO.

**Compacter** — récupère la place inutilisée dans le fichier journal.

**Utiliser le journal par défaut** (seulement avec un fichier dédié) — ramène ce
profil au fichier journal par défaut.

Avec **MySQL** (voir [Journal MySQL partagé](Profiles-and-Databases-fr#journal-mysql-partagé-multi-opérateur)) :

**Hôte** / **Port** (3306 par défaut) / **Base** / **Utilisateur** / **Mot de
passe** — la connexion au serveur partagé.

**Tester & créer la base** — vérifie la connexion et crée la base et les tables
si elles n'existent pas encore. À lancer en premier.

**Connecter et utiliser** — enregistre la connexion et bascule le journal de ce
profil dessus. Les QSO déjà présents dans ton fichier local ne sont pas recopiés.

**Compacter** — optimise la table sur le serveur. La table est verrouillée le
temps de la reconstruire, les autres opérateurs attendent : à faire quand
personne n'est en l'air.

**En direct à l’antenne (QRZ.com) → Enregistrer status.php…** — enregistre la
petite page web qui montre qui est en l'air, à poser sur ton serveur web, avec
l'hôte, la base et l'utilisateur déjà remplis (jamais le mot de passe — ajoute-le
toi-même). Voir [Multi-opérateur en direct](Multi-Operator-Live-Status-fr).

### Sauvegarde base

Tout est décoché par défaut. Voir aussi
[Sauvegardes](Profiles-and-Databases-fr#sauvegardes).

**Sauvegarde auto à la fermeture d'OpsLog (max 1×/jour)** — à la fermeture,
enregistre une copie de ton journal (un export ADIF quand le journal est sur
MySQL) et un instantané de tes réglages. Vivement conseillé pour un journal
local.

**Dossier de sauvegarde** / **Parcourir…** — où vont les sauvegardes. Vide = le
dossier par défaut affiché dessous. Un dossier sur un autre disque ou un dossier
synchronisé protège contre un disque qui lâche.

**Second dossier (autre disque)** — facultatif. Chaque sauvegarde y est aussi
écrite, avec la même rotation : le journal survit à la perte d'un disque. Si ce
dossier est inaccessible (disque débranché), la sauvegarde signale l'erreur.

**Rotation (copies à garder)** — combien de sauvegardes sont gardées avant que
la plus ancienne soit supprimée (5 par défaut).

**Sauvegarde ZIP (fichier plus petit)** — compresse chaque sauvegarde. Utile
pour un gros journal.

**Sauvegarder à chaque fermeture (pas une fois par jour)** — sauvegarde à chaque
fermeture plutôt qu'à la première de la journée. Utile si tu fermes OpsLog
plusieurs fois par jour et veux couvrir chaque session.

**Garder chaque sauvegarde (fichiers horodatés)** — affiché avec l'option
précédente. Chaque fermeture écrit son propre fichier daté au lieu d'écraser
celui du jour. La rotation s'applique toujours : augmente-la si tu veux plus
d'historique.

**Sauvegarder maintenant** — lance une sauvegarde tout de suite avec les valeurs
à l'écran et indique où elle a été écrite. **Dernière exécution** montre la date
de la dernière sauvegarde.

## Démarrage auto

Lance d'autres programmes au démarrage d'OpsLog — WSJT-X, JTAlert, un logiciel
de rotor… Enregistré **par profil**, donc chaque profil de station peut lancer
les siens.

**Ajouter un programme…** — choisit le programme à lancer ; son nom est repris
du fichier.

**Lancer au démarrage** (case sur chaque ligne) — décoche pour garder le
programme dans la liste sans le lancer automatiquement.

**Nom** — ton libellé.

**Lancer** — le démarre maintenant, pour tester. Un programme déjà ouvert n'est
pas relancé.

**Supprimer** (icône corbeille) — le retire de la liste.

**Programme** / **Parcourir** — le fichier du programme ; **Parcourir** en
choisit un autre.

**Arguments** — arguments de ligne de commande facultatifs passés au programme
(un nom de configuration, par exemple). Laisse vide dans le doute.

**Le fermer à la fermeture d'OpsLog** — ferme le programme quand tu quittes
OpsLog, mais seulement si c'est OpsLog qui l'a lancé : une copie que tu as
ouverte toi-même est laissée tranquille.

**Les fermer avant l'arrêt d'OpsLog** — ferme *d'abord* les programmes cochés
ci-dessus, avant qu'OpsLog coupe la liaison avec la radio. Coche-la quand ces
programmes passent par OpsLog pour joindre la radio (WSJT-X sur le CAT partagé) :
sinon ils peuvent afficher une boîte d'erreur quand la liaison disparaît. Ajoute
une courte attente à chaque fermeture. Décoché par défaut.

## Raccourcis clavier

Les touches que tu peux réaffecter. Elles marchent partout dans OpsLog et
appartiennent à cette installation plutôt qu'à un profil.

| Groupe | Raccourci | Défaut |
|---|---|---|
| Radio | Spot suivant au-dessus du VFO | Ctrl+↑ |
| Radio | Spot suivant en dessous du VFO | Ctrl+↓ |
| Keyer CW | Vitesse du keyer +2 WPM | Page préc. |
| Keyer CW | Vitesse du keyer −2 WPM | Page suiv. |
| Keyer CW | Passer de l'indicatif au texte CW | Alt+K |
| Rotor | Tourner l'antenne (chemin court) | Ctrl+F10 |
| Rotor | Tourner l'antenne (chemin long) | Alt+F10 |
| Saisie et log | Effacer la saisie | Alt+W |
| Saisie et log | Importer un fichier ADIF | Ctrl+O |
| QSL papier (QSO sélectionnés) | QSL envoyée = R (demandée) | aucune |
| QSL papier (QSO sélectionnés) | QSL envoyée = Y | aucune |
| QSL papier (QSO sélectionnés) | QSL reçue = Y | aucune |

**Bouton de la touche** — clique dessus, puis appuie sur la nouvelle touche ou
combinaison (Échap annule). Un avertissement s'affiche si la touche sert déjà à
un autre raccourci, ou si c'est une touche F — avec le keyer CW ou vocal actif,
les touches F envoient des macros.

**Retirer** (×) — laisse le raccourci sans touche.

**Revenir au défaut** (↺) — remet la touche par défaut de ce raccourci.

**Tout remettre par défaut** — remet tous les raccourcis.

Les raccourcis QSL papier agissent sur les QSO sélectionnés dans la liste —
pratique pour pointer une pile de cartes d'un coup.

**Touches fixes** (listées pour mémoire, non modifiables) : F1–F12 (macros du
keyer ou onglets de détail), Ctrl+F1–F5 (onglets de détail quand un keyer est
actif), Échap (arrêter l'envoi, effacer la saisie), Ctrl+0 / Ctrl++ / Ctrl+−
(zoom), Entrée / Suppr dans la liste des QSO, et la touche PTT, réglée dans
Réglages → Radio (CAT).

## Maintenance → Bases de données

Les données de référence qu'OpsLog garde sur disque, une ligne chacune, avec ce
qu'elle contient et sa dernière actualisation. Plus de détails dans
[Réglages et données](Settings-and-Data-fr#maintenance).

Chaque ligne a les mêmes commandes :

- **Mettre à jour** — télécharge la dernière version tout de suite.
- **Auto** + **j** — la met à jour toute seule dès qu'elle dépasse le nombre de
  jours indiqué. Activé par défaut : tous les 7 jours, tous les 30 jours pour
  les comtés US et les licences japonaises (gros téléchargements qui bougent
  peu). Ne décoche que si tu veux maîtriser les téléchargements toi-même
  (connexion limitée, station hors ligne).

| Ligne | À quoi elle sert |
|---|---|
| **Fichier pays (cty.dat)** | indicatif → entité DXCC, zones, continent. Garde-le à jour : les nouveaux préfixes et les DXpéditions y apparaissent. |
| **Exceptions pays Club Log** | corrections datées pour les DXpéditions et les indicatifs particuliers, pour que le contact soit crédité à la bonne entité. |
| **Utilisateurs LoTW** | la liste des stations sur LoTW et leur dernier envoi — la pastille LoTW à côté d'un indicatif. |
| **Super Check Partial (MASTER.SCP)** | les indicatifs actifs connus derrière les suggestions d'indicatif partiel et N+1 ([Bases du log](Logging-Basics-fr#super-check-partial--n1)). |
| **Comtés US (FCC ULS)** | identique à la page Comtés US ci-dessous. |
| **Licences japonaises (JA)** | identique à la page Licences japonaises ci-dessous. |
| **Districts russes (RDA)** | intégrée, rien à télécharger. |

### Appartenance aux clubs

**Case du club** (SKCC, FISTS, NAQCC, 10-10, PODXS 070, HSC…) — cocher un club
télécharge sa liste de membres ; dès lors chaque indicatif tapé y est cherché et
un membre s'affiche avec une pastille portant son numéro. Ne coche que les clubs
que tu chasses. Chaque club coché a ses propres commandes **Mettre à jour** et
**Auto**. Détails dans [Appartenance aux clubs](Settings-and-Data-fr#appartenance-aux-clubs).

**Écrire dans SIG / SIG_INFO** — un club dont l'appartenance est inscrite dans
chaque QSO avec un membre (par ex. `SIG=SKCC`, `SIG_INFO=12345`). Un seul, car un
QSO n'a qu'une paire de ces champs ; *rien* (le défaut) n'écrit rien. Les champs
que tu as remplis toi-même ne sont jamais écrasés.

### Tes propres listes

**Ajouter une liste** — ajoute n'importe quel club qui publie un fichier de
membres. Pour chaque liste :

- **Code** — ce qu'affiche la pastille (`FOC`, `CWOPS`…).
- **Nom du club** — pour cette page.
- **Adresse** — l'URL du fichier des membres.
- **séparateur** — `,` `;` `|` tabulation ou espace, comme dans le fichier.
- **col. indicatif** / **col. numéro** — quelles colonnes portent l'indicatif et
  le numéro de membre, comptées à partir de 1 ; numéro 0 si le club n'a pas de
  numéros.
- **la 1re ligne est un en-tête** — coche quand le fichier commence par les noms
  des colonnes.
- **Icône corbeille** — retire la liste.

### Listes de références des diplômes

Une ligne par diplôme dont la liste de références a une source en ligne (les
autres sont livrées ou éditées à la main), avec les mêmes commandes **Mettre à
jour** et **Auto**. Garde-les à jour pour que les nouveaux parcs, sommets ou îles
soient reconnus. Voir [Diplômes](Awards-fr).

## Maintenance → Comtés US

Résout un indicatif US en comté et locator, hors ligne, depuis la base des
licences de la FCC (pour l'USA-CA et les autres diplômes de comtés). Voir
[Diplômes](Awards-fr).

**Télécharger** / **Mettre à jour** — récupère la base FCC (environ 150 Mo,
stockée en local), avec une barre de progression. Nécessaire une fois avant que
le reste de la page fonctionne ; utile seulement si tu chasses les comtés US ou
veux le comté et le locator remplis pour les contacts US. Un avertissement te
demande de la retélécharger si ta copie est antérieure à une correction (comtés
du Connecticut).

**Remplir les comtés manquants** — parcourt tes QSO US existants et remplit
comté, État et locator là où ils sont vides. Seuls les vides sont remplis ; rien
de ce que tu as saisi n'est modifié. À lancer après le premier téléchargement ou
après l'import d'un vieux journal.

## Maintenance → Licences japonaises

Résout un indicatif japonais en préfecture et numéro JCC/JCG, hors ligne, depuis
le registre japonais des licences.

**Télécharger** / **Mettre à jour** — récupère le registre des licences, avec
une barre de progression. Utile si tu chasses le JCC/JCG ou contactes beaucoup
de stations JA.

**Compléter les QSO japonais** — remplit la préfecture et le JCC/JCG des QSO
japonais existants qui n'en ont pas. Seuls les champs vides sont remplis.
Disponible une fois le registre téléchargé.
