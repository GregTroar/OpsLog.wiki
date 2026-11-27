# Profils et bases de données

> 🇬🇧 [Profiles and Databases](Profiles-and-Databases)

## Les profils

Chaque réglage d'OpsLog est **par profil** : identité de station, CAT,
recherche, valeurs QSL par défaut, affichage des diplômes, antennes, et le
journal à utiliser. Crée un profil par indicatif / station / événement.

La **pastille dans la barre du haut est le sélecteur de station** — clique-la et
choisis un profil. Elle affiche le **nom** du profil actif, pas son indicatif :
tous les profils d'un même opérateur ont le même indicatif, donc le nom est la
seule chose qui distingue « Main » de « Remote ». L'indicatif et le locator sont
dans l'infobulle. La gestion des profils est en bas de cette liste (et dans les
réglages).

## Deux bases de données séparées

Depuis la 0.21.0, les réglages et les QSO vivent dans des **fichiers
distincts** :

| Base | Contenu | Emplacement |
|------|---------|-------------|
| **Base de réglages** (`settings.db`, ou `opslog.db` sur les anciennes installations) | réglages, profils, radios et antennes, nœuds cluster, cache de recherche, listes de diplômes, modèles de QSL | toujours un fichier **SQLite local** — sous `data/`, sauf si tu as choisi un autre endroit dans Réglages → Base de données |
| **Journal** (`logbook.db`) | tes QSO | là où pointe le profil actif — un fichier SQLite local **ou** un MySQL partagé |

Garder les réglages en local rend l'interface instantanée même quand le journal
est un serveur MySQL lointain. Réglages → Base de données montre les deux comme
sections séparées, avec un raccourci *Ouvrir le dossier* ; un fichier de journal
peut être **renommé ou déplacé** (ses QSO le suivent), et la barre d'état nomme
le fichier du **journal** — c'est celui-là qu'il faut sauvegarder.

Un profil peut pointer vers **son propre fichier de journal** — idéal pour un
opérateur de passage, dont les contacts restent hors de ton log sans toucher à
tes réglages.

**Portable** : les chemins situés dans le dossier OpsLog sont enregistrés
relativement à lui, donc déplacer tout le dossier sur un autre disque ou un
autre PC ne perd rien.

## Un deuxième profil avec son propre journal

Le cas courant, c'est une station et une seconde identité à côté : ton
indicatif à la maison et le même indicatif **/P**, un QTH de vacances, un
indicatif de club emprunté pour un événement. Tu veux que ses QSO restent à
part de ton log principal.

C'est en deux étapes, et c'est la seconde qu'on oublie.

**1 — Créer le profil.** Clique sur la pastille de station dans la barre du
haut, puis *Gérer les profils…* (le même panneau est dans Réglages →
Profils).

- **Nouveau** donne un profil vide : tous les champs sont à remplir.
- **Dupliquer** copie le profil sélectionné avec tous ses champs, et demande un
  nom. Pour une version portable de ta propre station, c'est celui-là : même
  radio, mêmes antennes, même compte de recherche, donc seuls le nom, le
  locator et éventuellement la puissance changent.

Donne-lui un nom que tu reconnaîtras dans le sélecteur : la pastille affiche le
**nom**, pas l'indicatif, justement parce que les deux profils en portent le
plus souvent un seul.

**2 — Lui donner son propre journal.** Ça ne se fait pas tout seul. Un profil
créé à l'étape 1 utilise **le même journal qu'avant**, et c'est pour ça qu'un
profil tout neuf affiche exactement les mêmes QSO que le principal.

Le nouveau profil étant **actif**, va dans Réglages → Base de données, et dans
la section **Journal** (celle du bas) choisis *Choisir un fichier dédié…*.
Nomme le fichier — `portable.db`, `F4NJP-P.db`, ce que tu reconnaîtras — et
c'est tout : à partir de là ce profil écrit dans ce fichier et nulle part
ailleurs, et revenir au profil principal ramène ton log principal. *Utiliser le
journal par défaut* annule le choix à tout moment.

Deux profils peuvent aussi **partager** un journal volontairement : il suffit
de laisser le nouveau sur le journal par défaut. Un profil de concours avec
d'autres réglages d'échange mais le même log est une très bonne raison de le
faire.

> ### Pas la base de réglages
>
> La section **Base de réglages**, au-dessus du journal, est autre chose : elle
> contient tes réglages et la liste des profils, et *pas un seul QSO*.
>
> *Nouvelle base…* y crée une base **vide** — aucun profil, aucun réglage,
> rien. Ce n'est pas comme ça qu'on sépare deux logs, et après le redémarrage
> ça ressemble exactement à tout avoir perdu.
>
> Rien n'est réellement effacé : ton ancien fichier est toujours sur le disque,
> et **Réinitialiser par défaut** t'y ramène. Pour séparer des QSO, reste dans
> la section **Journal**, en dessous.

## Journal MySQL partagé (multi-opérateur)

Fais pointer le journal d'un profil vers une base **MySQL** pour que plusieurs
opérateurs tiennent **un seul log** — un indicatif spécial multi-opérateur, par
exemple. Configure l'hôte, la base et les identifiants dans les réglages de base
de données du profil.

- La base et les tables sont converties en **utf8mb4** à la connexion, pour que
  les caractères cyrilliques ou polonais venus d'une recherche QRZ soient
  stockés correctement, même si le panneau d'hébergement a créé la base en
  latin1.
- Basculer sur un profil dont le MySQL est injoignable affiche un avertissement
  clair au lieu de rester silencieusement sur le journal précédent.

### Quand la base partagée disparaît

Un MySQL distant peut disparaître en pleine session — le NAS redémarre, la ligne
tombe, l'hébergeur bride. **Aucun QSO n'est perdu, et rien n'est à ressaisir.**

Un contact qui n'atteint pas la base est écrit dans un fichier de secours local,
et le bandeau de saisie le dit : *base injoignable — QSO enregistré en local*.
Une petite boîte indique combien attendent, avec **Réessayer maintenant** si tu
ne veux pas attendre. Cela couvre aussi bien un QSO saisi à la main qu'un QSO
arrivé en UDP depuis WSJT-X, JTDX ou MSHV.

Quand la base répond de nouveau, les contacts en attente sont **rejoués
automatiquement**, et le rejeu se relance sans danger : un QSO déjà présent dans
le journal n'est pas dupliqué. La boîte se vide et annonce combien ont été ajoutés.

C'est un filet de sécurité pour une coupure, pas une couche de synchronisation :
deux stations qui journalisent hors ligne vers la même base gardent chacune sa
file, et les deux arrivent au retour.

C'est aussi ce qui alimente le
[multi-opérateur en direct](Multi-Operator-Live-Status-fr).

### Le chat entre opérateurs

Sur un journal MySQL partagé, un bouton de **chat** (une bulle) apparaît dans la
barre du haut, avec le nombre de messages non lus. Il ouvre un panneau **Chat**
où chaque opérateur du même journal peut écrire aux autres, et une liste
**En ligne** de ceux qui ont OpsLog ouvert dessus. C'est la base elle-même qui
transporte les messages — chaque OpsLog y cherche les nouveaux toutes les
quelques secondes — donc aucun serveur en plus à installer. Un opérateur muet
depuis deux minutes sort de la liste en ligne.

Le chat n'existe que sur un journal MySQL : sur un journal SQLite local il n'y a
personne d'autre à qui parler, et le bouton ne s'affiche pas.

## Quand la base n’est pas joignable

Sur un MySQL partagé, le réseau est sur le chemin critique de chaque écriture :
perds-le et tu ne peux plus journaliser du tout. Il y a un filet dessous, et
il est volontairement petit.

Un contact dont l’écriture échoue **parce que la base est injoignable** est mis
de côté dans un ADIF local, `opslog-pending.adi`, dans ton dossier de données.
La saisie continue normalement — le champ se vide, le contact est sauvé, et le
bandeau dit combien attendent. Toutes les quinze secondes OpsLog réessaie la
base ; quand elle répond, l’ADIF est rejoué dans le journal et le fichier est
**archivé avec un horodatage** plutôt que supprimé : il reste toujours quelque
chose vers quoi revenir.

Le rejeu est **idempotent** : chaque contact mis de côté porte un identifiant de
file, donc un rejeu interrompu en cours de route puis relancé n’enregistre rien
deux fois.

**Il ne fait que pousser tes propres contacts.** Pas de miroir, pas de
récupération, pas de fusion — c’est ce qui le garde assez petit pour qu’on lui
fasse confiance. Pendant ce temps tu ne vois pas les contacts des autres
opérateurs, et le *déjà travaillé* ignore les tiens qui attendent ; ils sont
listés à part.

Une écriture qui échoue pour une AUTRE raison — un doublon, un champ invalide —
est signalée comme l’erreur qu’elle est. Le filet est pour le réseau, et faire
croire qu’un contact refusé a été sauvé serait pire que de le perdre.

> C’est une affaire MySQL. Un journal SQLite local ne peut pas être hors ligne,
> donc rien de tout cela ne s’applique.

### Une base de réglages sur un disque pas encore prêt

Si tu as mis la **base de réglages** sur un dossier synchronisé, un partage
réseau ou un disque USB, ce disque peut ne pas être encore là dans les premières
secondes après le démarrage de Windows — et OpsLog lancé à l'ouverture de session
peut arriver avant lui. OpsLog **attend désormais jusqu'à 20 secondes** que le
fichier apparaisse. S'il reste injoignable, OpsLog tourne **pour cette seule
session** sur sa base par défaut et le dit à l'écran ; il **n'oublie jamais** où
est ta base, donc rien n'est perdu et le lancement suivant réessaie ton fichier.
Redémarre OpsLog une fois le disque disponible.

## Sauvegardes

**Sauvegarde base + ADIF à la fermeture**, en option (Réglages → Sauvegarde).
Dans tous les cas, copier le dossier `data/` sauvegarde tes réglages et ton
journal local. Voir [Réglages et données](Settings-and-Data-fr).

Par défaut, chaque fermeture **écrase le fichier du jour**. **Tout garder**
écrit au contraire un `opslog-AAAA-MM-JJ-HHMMSS.db` distinct à chaque fois :
plusieurs fermetures dans la journée font plusieurs fichiers. La rotation ne
garde toujours que les N plus récents — augmente ce nombre si tu veux plus
d'historique.

## Ce qui suit le profil actif

Chaque réglage est par profil, matériel de station compris. Changer de profil
reconnecte la **liaison CAT**, les **amplis**, l'**antenne motorisée**,
l'**Antenna Genius** et le **coupleur** avec les réglages du nouveau profil — si
bien qu'un opérateur avec, disons, un SPE sur COM9 pour l'HF et un autre sur
COM10 pour le 6 m obtient le bon en changeant de profil, sans passer par les
réglages.

Le WinKeyer est volontairement laissé tranquille : tu le connectes
explicitement.
