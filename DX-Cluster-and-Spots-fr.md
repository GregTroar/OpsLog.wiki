# Cluster DX et spots

> 🇬🇧 [DX Cluster and Spots](DX-Cluster-and-Spots)

## Les serveurs

Ajoute plusieurs serveurs cluster (Réglages). Ils se reconnectent tout seuls ;
l'un est le **maître**, utilisé pour envoyer les commandes. Un nœud silencieux
n'est pas traité comme un nœud mort — le silence conserve sa session, son
identification et ses filtres. L'onglet Cluster et le volet cluster de la vue
principale partagent le même flux en direct.

### Une couleur par nœud

**Autant de serveurs que tu veux** peuvent recevoir une **couleur pour l'heure
des spots** — chaque nœud a le champ dans sa propre fenêtre d'édition (Réglages
→ Cluster). L'heure de chaque spot qu'un nœud envoie s'affiche alors dans cette
couleur dans la grille.

Ça répond vite à une question : *est-ce mon propre skimmer qui l'a entendu ?*
Une station que ton skimmer local a copiée est une station que tu peux
travailler maintenant ; le même indicatif relayé par un nœud à trois continents
de là, souvent pas. La colonne source dit la même chose, mais elle est masquée
par défaut parce que c'est le même mot sur quatre cents lignes de suite — la
couleur, elle, ne coûte aucune largeur.

Laisse vide pour aucune couleur, ce que tous les nœuds ont au départ. Donner
une couleur à un nœud repeint les spots déjà à l'écran, pas seulement les
suivants. Un spot venu d'un nœud que tu as depuis supprimé garde la couleur
avec laquelle il est arrivé.

### Connecter et déconnecter

Au-dessus des spots, **Tout connecter** et **Tout déconnecter** agissent sur
tous les serveurs d'un coup, et chaque serveur a sa **pastille** : sa couleur dit
s'il est connecté, et un clic coupe ou rouvre cette seule session sans ouvrir les
Réglages (l'info-bulle donne son état, ses tentatives, son adresse et sa dernière
erreur). Un serveur déconnecté garde sa pastille, pour pouvoir le reconnecter.
Les boutons et les pastilles sont dans l'onglet Cluster et dans le volet cluster
de la vue principale.

## La barre latérale de filtres

Une **barre latérale de filtres** qui s'affiche ou se masque (partagée par
l'onglet Cluster et le volet principal) :

- Recherche par **indicatif**, **masquer les travaillés**, **grouper les
  doublons**.
- Filtrage par **bande / mode / statut / source**, plus les pastilles **NOUVEAU
  POTA** et **NOUVEAU COMTÉ**.

## Statut par spot et accord

Chaque spot est coloré selon son **statut** par rapport à ton journal :

- **nouveau** (entité jamais travaillée), **nouvelle bande**, **nouveau mode**,
  **nouveau créneau**, **travaillé**.
- Réglages → Général → **Grouper les modes numériques en un seul (façon DXCC)**
  fait compter FT8/FT4/RTTY/PSK comme un unique mode Digital pour la couleur et
  les badges de la matrice, comme le DXCC les compte.

Clique un spot pour **accorder la radio** (l'indicatif est mis dans le bandeau
de saisie). Une **carte de bande** multi-bande montre des bandeaux façon
panadapter par bande — voir *La carte de bande* plus bas.

**NOUVELLE ZONE** signale une zone CQ (WAZ) encore manquante. La pastille
porte le numéro de zone, et affiche `ZONE BANDE` quand la zone est travaillée
ailleurs mais pas sur cette bande — un créneau 5BWAZ. Elle se lit dans le champ
`CQZ` de tes QSO : un contact importé sans zone ne compte pas, la Maintenance
les complète. Réglages → DXHunter coupe la chasse, comme pour les parcs, les
comtés et les carrés.

Les spots **POTA** sont étiquetés avec leur référence de parc (via
`api.pota.app`).

La matrice de bandes du bandeau de saisie peut aussi afficher le **rang ClubLog
Most Wanted** (Réglages → Général) : une pastille `MW #rang` à côté du nom de
l'entité, personnalisée pour ton indicatif, rafraîchie chaque jour.

## La carte de bande

Des bandeaux façon panadapter, un par bande, dans l'onglet **Bandmap** et en
carte ancrée à côté du journal. Ses sous-bandes CW / data / phonie utilisent
leurs propres teintes vérifiées pour le daltonisme, et **Ctrl+↑ / Ctrl+↓** saute
au spot suivant au-dessus ou en dessous de la fréquence courante et l'accorde.

| Commande | Ce qu'elle fait |
|---|---|
| **CHASSE** | N'affiche que les spots qu'il y a une raison de travailler : nouvelle entité, bande, mode ou créneau, nouveau préfixe, carré, comté ou state que tu chasses, et ta liste de veille. Les autres sont comptés en pied de carte. Actif par défaut ; un clic affiche tous les spots. |
| **FIT** / **Ajuster à la bande** | Dimensionne la carte pour afficher toute la bande d'un bord à l'autre. |
| **Masquer FTx** | Masque tous les spots numériques (FT8/FT4/JS8/…) sur toutes les cartes. |

**CHASSE** et **FIT** se règlent séparément pour l'onglet Bandmap et pour la
carte ancrée : tu peux ajuster toutes les colonnes de l'onglet et garder la carte
ancrée zoomée. Les deux sont mémorisés.

Les stations de la liste de veille portent un badge **WL** vif sur la carte, en
plus de leur propre couleur de statut.

Par défaut, les filtres du cluster réduisent aussi la carte de bande. Décoche
**Filtrer aussi le bandmap** dans le panneau de filtres du cluster pour réduire
la liste pendant que la carte continue de montrer toute la bande.

## Envoyer un spot

Utilise la fenêtre **Envoyer un spot** pour annoncer un spot DX sur le cluster
maître : indicatif + fréquence + un message. La fréquence prend par défaut la
**fréquence CAT en direct** (pleine résolution, y compris sous le kHz).

## Alertes sur les spots

**Outils — Gestion des alertes.** Une règle dit ce qui mérite de t’interrompre,
et chaque spot qui arrive est jugé contre les règles activées.

Chaque filtre d’une règle est facultatif, et un filtre vide accepte tout. Ce qui
est rempli est combiné par **ET** : une règle avec *France* et *20 m* ne se
déclenche que pour les stations françaises sur 20 m.

| Filtre | |
|---|---|
| **Indicatifs** | jokers — `IW3*`, `*/P` |
| **Pays** | entités DXCC |
| **Continents** | AF AN AS EU NA OC SA |
| **Bande et mode** | une MATRICE, on coche les cases |
| **Spotteur** | indicatif (jokers), continent, pays |

> La bande et le mode forment une grille et non deux listes, volontairement.
> Deux listes ne savent dire que *ces bandes ET ces modes* : demande le
> numérique sur 20 m et la phonie sur 40, et tu obtiens aussi la phonie sur
> 20 — ce que personne n’entend par cette phrase. Une case cochée, c’est une
> bande **et** son mode. Les règles écrites avant la matrice continuent de
> fonctionner sur leurs anciennes listes.

### Ce que fait une règle qui se déclenche

**Son**, **visuel**, **courriel** et **lampe**, dans n’importe quelle
combinaison. Le courriel part par le compte SMTP des réglages.

Sous la liste des règles, deux réglages communs à toutes les règles :

- **Son des alertes** — ton propre fichier WAV, MP3 ou OGG et son volume ; sans
  fichier, le carillon à deux tons intégré. **Tester** joue exactement ce
  qu’une alerte jouera.
- **Blynclight** — une lampe USB Embrava Blynclight, pour les règles où
  **Lampe** est cochée : sa couleur, si elle clignote, et combien de secondes
  elle reste allumée. La ligne dit si une lampe est branchée ; **Tester**
  l’allume. Sous Linux, la lampe demande une règle udev avant qu’OpsLog puisse
  lui écrire :

  ```
  # /etc/udev/rules.d/99-blynclight.rules
  SUBSYSTEM=="hidraw", ATTRS{idVendor}=="2c0d", MODE="0666"
  SUBSYSTEM=="hidraw", ATTRS{idVendor}=="0e53", MODE="0666"
  ```

  puis `sudo udevadm control --reload` et rebrancher la lampe. Indisponible
  sous macOS.

Deux choses empêchent une règle de devenir du bruit :

- **Redéclencher après** — les minutes à attendre avant que le même indicatif
  alerte à nouveau. **0** = une fois par session, **-1** = à chaque spot.
- **Ignorer une station déjà travaillée** sur cette bande et ce mode.

Les alertes actives sont une **cloche discrète** dans le bandeau de saisie ;
un clic ouvre la liste des **Alertes récentes**. Clique une alerte pour accorder
la radio sur ce spot (fréquence et mode) et remplir l'indicatif ; **Effacer**
vide la liste. Les règles sont gardées par machine, pas dans le
journal : elles disent comment tu veux être interrompu, ce qui n’est pas une
propriété du carnet.

## La watchlist

**Outils → Watchlist…** l'ouvre en onglet. Les indicatifs que tu chasses, avec
les spots de chacun en dessous et ce que chaque spot vaut pour toi — les mêmes
badges NOUVEAU que le cluster, et **Manquant !** ou **Contacté** par créneau. Une
station en train d'être spottée porte **ON AIR**.

- Une entrée nue correspond **exactement** à cet indicatif.
- Termine-la par `*` pour une **famille** : `VK9*` attrape tous les VK9…,
  `RI0SP*` les formes portables de l'expédition.
- Commence-la par `*` pour toutes les **formes préfixées** : `*F4BPO` attrape
  TM/F4BPO et FM/F4BPO.
- **Clic droit sur un spot** du cluster → **Ajouter à la liste de veille**. Une
  station déjà suivie affiche **Déjà dans la liste de veille**.
- La cloche d'une entrée (**M'alerter quand cette station est spottée**) la fait
  passer par le circuit d'alerte normal.
- **Ajout auto comme contest** : tout indicatif spotté *contenant* un texte que
  tu donnes rejoint la watchlist tout seul, en entrée contest. Vide la désactive,
  et les entrées déjà collectées restent.
- Une **station contest** est jugée sur la **journée UTC** courante — à 00:00
  UTC chaque créneau redevient à faire.

### Filtres

À côté de la recherche et des pastilles **Tous / DX / Contest**, deux
sélecteurs, **Bandes** et modes, acceptent chacun plusieurs valeurs : coche 15, 20
et 30 m et CW et FT8 ensemble. Les bandes proposées sont les tiennes. Tout se
combine : un spot doit passer la famille, la recherche, les modes et les bandes.

### Nettoyage automatique

**Réglages → DXHunter → Nettoyer la liste de veille automatiquement** : un
indicatif déjà spotté qui reste silencieux pendant le nombre de **jours sans
spot** que tu fixes est retiré. Un indicatif jamais spotté est conservé.
Désactivé par défaut.

### Le widget ancré et les badges

Le bouton cloche de la barre du haut affiche un panneau **Watchlist — en l'air et
à faire** à côté du formulaire de saisie. Il suit les filtres de la watchlist et
ceux du cluster (son en-tête affiche **filtré** quand ils masquent quelque
chose). Clique une station pour t'y caler.

Les stations suivies sont aussi marquées partout où elles apparaissent : un badge
**VEILLE** dans la liste du cluster, un badge **WL** sur la carte de bande, et
leur propre couleur sur le panadapter Flex.

## DXpéditions

**Outils → DXpéditions** ouvre deux flux côte à côte :

- **Opérations annoncées** — la liste ADXO de NG3K, chaque opération jugée
  contre ton journal avec le badge que le cluster lui donnerait (nouveau DXCC,
  nouvelle bande, …). **Seulement ce qu'il me manque** masque le reste. Une
  opération en cours porte **EN COURS**.
- **Actualités DX** — les titres de DX-World ; les indicatifs d'un titre en sont
  extraits.

**Surveiller** ajoute les indicatifs d'une opération à la watchlist
(**Surveillé** une fois fait). **Actualiser** recharge les flux.

## Ouvertures de bande

Sur 10, 12, 6, 4 et 2 m, OpsLog peut guetter une ouverture. L'activer ajoute les
deux nœuds **RBN** et souscrit au flux **PSK Reporter** : la détection a besoin
de bien plus d'oreilles qu'un cluster seul ne peut en fournir.

La **distance de proximité** est le réglage qui compte. Un report ne prouve
*ton* trajet que s'il a été collecté près de chez toi, donc :

- Plus petit est plus local, mais laisse moins de récepteurs à l'écoute — trop
  petit, la veille n'a plus rien à observer.
- **300 km** emprunte les oreilles de toute une région, et convient à l'HF.
- **100 km** convient au 2 m, où un conduit est étroit.
- Là où les stations sont très dispersées — VK, ZL, une bonne partie de
  l'Amérique du Nord — **1000 à 2000 km** sont parfois nécessaires pour trouver
  le moindre récepteur.

Une ouverture détectée reste à l'écran sous forme de badge clignotant dans la
barre d'état, au lieu de passer dans une notification fugace, et s'éteint
d'elle-même quand les spots cessent d'arriver.

## Marquer une station là où tu l'as entendue

Si tu laisses un indicatif dans le champ de saisie et que tu bouges ensuite le
VFO de plus de 400 Hz, OpsLog marque cette station **là où tu l'as entendue** —
sur la carte de bande et sur le panadapter, dans sa propre couleur — et vide le
champ. Ce n'est **jamais envoyé à un cluster** : c'est une note pour toi-même à
propos d'une station devant laquelle tu es passé.

## Références POTA sur les spots

Les spots sont étiquetés avec la référence de parc venue de pota.app, dans une
colonne POTA verte, avec un badge **NOUVEAU POTA** pour un parc que tu n'as pas
travaillé. Désactive-le et le badge, le filtre et la colonne disparaissent — un
spot qui est à la fois nouvelle bande et nouveau parc n'affiche alors que
*NOUVELLE BANDE*.

**NOUVEAU POTA** veut dire un parc jamais contacté dans ton journal, et les
décodages FT8/FT4/FT2 le montrent aussi, même quand la station n'est pas au
cluster.

## Sources de spots externes

Un paquet UDP d'indicatif distant **DXHunter** remplit l'indicatif, et quand il
porte `<FREQ>` et `<MODE>` il accorde aussi le backend CAT actif. Voir
[Réglages et données](Settings-and-Data-fr) pour la configuration UDP.

Voir aussi : [Cartes et antennes](Maps-and-Antennas-fr) pour tourner la beam
vers un spot.

## Quand la liste paraît vide

Si des spots arrivent et qu'aucun ne s'affiche, le panneau le dit, nomme les
filtres responsables et propose un bouton pour les effacer tous. Les deux plus
faciles à oublier sont les **verrous de bande et de mode** (🔒), parce qu'ils
suivent la radio plutôt qu'un clic — avec la radio sur 20 m SSB et les deux
verrouillés, cent spots sur d'autres bandes n'affichent rien.

Les sélections de filtres sont mémorisées entre les sessions ; une installation
neuve démarre sans aucun.

## Spotter

Quand tu envoies un spot, le commentaire porte le mode puis les **références de
diplômes que tu as attribuées** à ce contact — celles qui sont sur le QSO, pas
celles qu'OpsLog calculerait pour lui.
