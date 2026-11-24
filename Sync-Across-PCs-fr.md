# Synchro entre PC

Un seul opérateur, deux machines — un PC de shack et un portable, par exemple —
et un log qui te suit de l'une à l'autre.

**Réglages → Synchro entre PC.** Chaque OpsLog écrit ce qu'il enregistre dans un
dossier que tes PC synchronisent déjà, et lit ce que les autres y ont écrit. Les
contacts circulent ; les bases de données, elles, ne quittent jamais leur
machine.

> Plusieurs *opérateurs* sur un même carnet en même temps, c'est un autre
> problème avec une autre réponse : un logbook MySQL partagé, décrit dans
> [Profils et bases de données](Profiles-and-Databases-fr).

## Dans cet ordre

L'ordre compte. Configurer la synchro avant la station, c'est faire toute la
configuration deux fois.

### 1. Configurer complètement un OpsLog

Prends le PC dont tu te sers le plus et va au bout : profil et indicatif, radio
et CAT, antennes, manipulateur, cluster, services en ligne, listes de
diplômes, disposition des colonnes, macros. Enregistre quelques contacts et
vérifie que tout se comporte bien.

Tout ce qui suit recopie ce travail sur la deuxième machine : ce qui manque
encore ici, tu le referas deux fois.

### 2. Copier le répertoire sur le deuxième PC

Copie **tout le répertoire OpsLog** — `OpsLog.exe` *et* le dossier `data/` qui
est à côté — sur le deuxième PC. Clé USB, partage réseau, peu importe.

C'est toute l'installation : les chemins sont enregistrés relativement au
répertoire, donc la copie démarre sur l'autre machine déjà configurée, avec le
même profil, les mêmes réglages radio et le même log.

Ferme OpsLog sur le premier PC avant de copier, pour ne pas copier les bases en
pleine écriture.

### 3. Donner au deuxième PC sa propre identité

**C'est l'étape que la copie rend nécessaire.** La base de réglages porte
l'identité de la machine : la copie arrive donc sous le nom du premier PC, et
deux machines qui écrivent dans le dossier de synchro sous une seule identité
ne peuvent pas distinguer leurs contacts.

Sur le deuxième PC : **Réglages → Synchro entre PC → Nouvelle identité pour ce
PC**. La ligne *Ce PC* change, et à partir de là les deux machines sont
distinctes.

OpsLog repère le conflit tout seul et le dit — *Un autre PC écrit avec cette
même identité — la base de réglages a été copiée. Donne une nouvelle identité à
ce PC.* Si tu vois cette ligne, c'est cette étape qui a été sautée.

### 4. Pointer les deux vers le même dossier

Sur chaque PC : coche **Garder mes contacts à jour sur tous mes PC**, puis
**Choisir…** le dossier. Le même dossier des deux côtés, un que tes PC
synchronisent déjà — Seafile, OneDrive, Dropbox, un partage NAS.

**Synchroniser maintenant** force une vérification ; le panneau affiche la
dernière vérification, ce qui a été envoyé, ce qui a été reçu, et les autres PC
qui ont écrit là.

## Ne jamais synchroniser le répertoire OpsLog lui-même

> Mets le **dossier de synchro** dans OneDrive / Dropbox / Seafile.
> Jamais le **répertoire OpsLog**.

C'est l'erreur qui coûte un carnet, et elle a toutes les apparences du raccourci
malin : si tout le répertoire OpsLog était synchronisé, est-ce que tout ne
suivrait pas d'un coup ?

Non, pour deux raisons :

- **Les bases sont des fichiers ouverts.** OpsLog garde ses fichiers SQLite
  ouverts et y écrit en permanence, avec un journal d'écriture (`.db-wal`) et un
  index partagé (`.db-shm`) à côté de chacun. Un client de synchro copie ces
  trois fichiers quand ça lui chante, et une copie prise en pleine écriture
  n'est pas une base de données : ce sont trois fichiers qui ne s'accordent
  plus.
- **Deux PC écriraient le même fichier.** Le client de synchro n'a aucune idée
  de ce qu'est une transaction. Il voit deux versions plus récentes du même
  fichier et règle le conflit comme il règle un conflit de tableur : l'un gagne,
  ou tu récupères `logbook (copie en conflit).db`. Dans les deux cas, des
  contacts ont disparu.

Le dossier de synchro, lui, n'a rien de tout ça : OpsLog y écrit de petits
fichiers de changements complets, un par machine, et ne modifie jamais un
fichier qui appartient à un autre PC. C'est exactement ce qu'un client de
synchro sait bien faire.

Garde donc le répertoire OpsLog sur un disque local — `C:\OpsLog`, ou ailleurs —
et ne laisse que le dossier de synchro dans le nuage.

## Ce qui circule et ce qui ne circule pas

| | |
|---|---|
| **Les contacts que tu enregistres** | oui — c'est à ça que ça sert |
| **Les bases de données** | non, chaque PC garde les siennes |
| **Réglages, profils, macros, dispositions** | non — ils sont arrivés avec la copie de l'étape 2, et ensuite chaque PC vit sa vie |

Change un réglage sur une machine et il y reste. Là où tu veux que les deux
changent, change les deux — ou refais l'étape 2 quand l'écart devient pénible,
après avoir fermé OpsLog des deux côtés.

## Quand quelque chose cloche

| Ce que tu vois | Ce que ça veut dire |
|---|---|
| *Un autre PC écrit avec cette même identité* | L'étape 3 a été sautée sur la machine copiée. Donne-lui une nouvelle identité. |
| *Aucun autre PC n'a encore écrit dans ce dossier* | L'autre PC n'atteint pas le dossier : la synchro n'y est pas activée, il pointe ailleurs, ou ton client de synchro n'a encore rien poussé. |
| Des contacts en attente | Le dossier contient des changements que ce PC n'a pas encore pris. **Synchroniser maintenant**, ou attends la prochaine vérification. |

Voir aussi [Réglages et données](Settings-and-Data-fr) (où vivent les données) et
[Profils et bases de données](Profiles-and-Databases-fr) (le logbook MySQL
partagé).
