# Référence des réglages — Utilisateur

> 🇬🇧 [Settings reference — User](Settings-Reference-User)

Le premier groupe de la barre latérale des Réglages : qui tu es, avec quoi tu
trafiques, et où partent tes contacts une fois enregistrés. Retour à la
[Référence des réglages](Settings-Reference-fr).

Presque tout ici appartient au **profil actif**. Une note bleue en haut de
plusieurs panneaux (« Enregistré pour le profil … ») rappelle lequel tu édites ;
change de profil pour éditer une autre identité. Voir
[Profils et bases de données](Profiles-and-Databases-fr).

---

## Informations station

Ta propre station, apposée sur chaque QSO enregistré (les champs ADIF `MY_*`). Le
panneau édite toujours le profil **actif**. Une valeur n'est écrite dans un QSO
que si ce QSO n'en porte pas déjà une : un contact importé garde ses propres
données.

**Indicatif station** — L'indicatif que tu émets (ADIF `STATION_CALLSIGN`). C'est
celui qui compte pour les envois, LoTW et les diplômes. À remplir toujours.

**Indicatif opérateur** — Qui est au micro ou au manipulateur (ADIF `OPERATOR`).
À remplir quand tu trafiques sous l'indicatif d'un autre (radio-club, indicatif
spécial) ; à la maison, laisse-le égal à l'indicatif station.

**Indicatif propriétaire** — Le propriétaire légal de la station (ADIF
`STATION_OWNER`). Ne diffère que pour une station de club ou une installation
distante ; laisse vide s'il est identique à l'indicatif station.

**Mon nom** — Ton prénom. Il est apposé sur chaque QSO et sert de signature sur
les cartes QSL. Facultatif.

Les champs suivants sont **auto-remplis depuis l'indicatif** et restent
modifiables — corrige-les quand la déduction automatique est fausse pour toi
(indicatif portable, préfixe partagé par deux entités, zone coupée par une
frontière).

**Mon locator** — Ton locator Maidenhead. Sert à la distance et à l'azimut vers
l'autre station, aux cartes, aux prévisions de passages satellite, et il est
apposé sur chaque QSO. Donne au moins six caractères (p. ex. `JN18BU`) pour une
carte utile.

**Mon pays** — Le nom de l'entité DXCC de ta station. Normalement rempli pour toi.

**DXCC #** — Le numéro DXCC de ton entité. Garde la valeur automatique sauf si elle
est fausse.

**Zone CQ** / **Zone ITU** — Tes zones. Vérifie-les si ton pays s'étend sur
plusieurs zones : une zone fausse est une raison classique pour laquelle TQSL
refuse tout un lot (voir [Gestion des QSL](QSL-Management-fr)).

**Latitude** / **Longitude** — Ta position exacte en degrés décimaux. Laissées
vides, elles sont déduites de ton locator (ou de l'entité s'il n'y a pas de
locator) ; ne les remplis que si tu veux une position plus précise que le
locator.

**État / préf** — Ton état, ta province ou ta préfecture (état US, province
canadienne, préfecture japonaise…). Nécessaire pour les diplômes américains,
canadiens ou japonais et demandé par TQSL dans ces pays ; laisse vide ailleurs.

**Comté** — Ton comté (comtés US, ou l'équivalent dans ton pays). Laisse vide si
cela ne s'applique pas.

**Adresse**, **Code postal**, **Ville** — Ton adresse postale, apposée sur chaque
QSO. Facultatif ; remplis-les si tu veux que ton adresse figure dans le journal et
dans les exports ADIF.

**Réf SOTA** — Le sommet que tu actives (p. ex. `F/AB-001`). Ne le remplis que le
temps de l'activation, puis efface-le — sinon chaque QSO suivant revendique le
sommet.

**Réf POTA** — Le parc que tu actives (p. ex. `FF-1234`). Même règle que SOTA :
pour l'activation, puis effacé. Un profil dédié à l'activation évite l'oubli.

**IOTA (mon île)** — La référence IOTA de l'île d'où tu trafiques (p. ex.
`EU-005`). Vide sur le continent.

**WWFF (la mienne)** — La zone WWFF que tu actives (p. ex. `FFF-0123`). Comme SOTA
et POTA, seulement pendant une activation.

**SIG** / **Info SIG** — Un programme d'intérêt particulier et ta référence dans
ce programme (p. ex. SIG `WWFF`, info `FFF-0123`), pour les programmes qui n'ont
pas de champ dédié. Laisse vide si tu n'y participes pas.

---

## Profils

Un profil est une identité de trafic complète : indicatif, détails de la station,
matériel, envois et journal. Crées-en un par indicatif, lieu ou événement.
Explication complète dans [Profils et bases de données](Profiles-and-Databases-fr).

**ID de configuration** — Le profil que tu consultes. Le choisir ici **ne
l'active pas** ; il est seulement sélectionné pour les boutons ci-dessous. Le
profil actif est marqué « (actif) ».

**Description** — Le nom du profil, affiché dans le sélecteur de station de la
barre du haut. Renomme-le ici ; la modification est enregistrée quand tu quittes
le champ. Donne à chaque profil un nom qui les distingue (« Maison », « Distant »,
« Concours ») — ils partagent souvent le même indicatif.

**Nouveau** — Crée un profil vierge. À utiliser pour une station vraiment
différente ; tout est à configurer depuis zéro.

**Dupliquer** — Copie le profil sélectionné avec tous ses réglages. Le moyen le
plus rapide de faire un profil portable ou concours à partir de celui de la
maison, puis de ne changer que ce qui diffère.

**Activer** — Rend le profil sélectionné actif. Les nouveaux QSO prennent ses
détails de station, et les liaisons radio, amplificateur, antenne et boîte
d'accord se reconnectent avec ses réglages.

**Supprimer** — Supprime le profil sélectionné et tous ses réglages (demande
confirmation). Le dernier profil ne peut pas être supprimé.

---

## Conditions d'opération

Tes stations (radios) et les antennes de chacune, par bande. L'antenne par défaut
d'une bande remplit **MY_RIG**, **MY_ANTENNA** et la puissance d'émission de
chaque QSO enregistré sur cette bande, y compris les contacts importés qui ne les
ont pas. Laisse vide et rien n'est apposé (sauf si la radio connectée se nomme
elle-même). Voir aussi [Prise en main](Getting-Started-fr).

**Ajouter station** — Crée une nouvelle station. Ajoutes-en une par transceiver,
ou par combinaison transceiver + amplificateur avec laquelle tu trafiques.

**Nom de la station** (crayon pour éditer) — Le nom écrit en MY_RIG sur chaque
QSO, p. ex. « IC-7610 » ou « K3 + KPA500 ».

**Puissance (W)** — La puissance d'émission apposée sur les QSO faits avec cette
station. Laisse vide si tu préfères la saisir toi-même ou si elle varie.

**Antenne** (bouton sur une station) — Ajoute une antenne à cette station.

**Nom de l'antenne** (crayon pour éditer) — Le nom écrit en MY_ANTENNA, p. ex.
« Hexbeam » ou « Dipôle 80 m ».

**Cases des bandes** — Coche les bandes que couvre chaque antenne. Seules les
bandes de ta liste de bandes sont proposées.

**Définir / Défaut** (étoile) — Fait de cette antenne celle par défaut pour cette
bande. Il y a une seule antenne par défaut par bande pour toutes les stations du
profil : la définir ici la retire ailleurs. C'est elle qui décide quelle station,
quelle antenne et quelle puissance remplissent le QSO.

**Supprimer** (corbeille) — Retire une station avec toutes ses antennes, ou une
seule antenne (demande confirmation).

---

## Plan de bande

Le tableau qui décide à quel mode appartient une fréquence : la coloration des
cartes de bande, le mode affiché pour un spot du cluster, et le mode dans lequel
la radio passe quand tu cliques dessus. Le tableau édité est celui de ta **région
IARU**, choisie dans Réglages → Général. Explication complète dans
[Pilotage CAT](CAT-Control-fr).

**Le mode suit la fréquence — OpsLog et la radio** — Activé, entrer dans un segment
change le mode dans OpsLog **et sur la radio**. **Désactivé par défaut.**
Active-le si tu aimes que le vernier choisisse CW/SSB/numérique pour toi ;
laisse-le désactivé en concours, où les stations débordent largement de leurs
segments. Un mode choisi à la main l'emporte toujours.

**Sauf sur :** — Apparaît quand l'option ci-dessus est cochée. Clique des bandes
pour les exclure du suivi du mode, p. ex. une bande où tu trafiques surtout hors
des segments habituels.

**Boutons de bande** — Choisissent la bande à éditer.

**mes bandes / toutes les bandes** — Par défaut, seules les bandes de ta liste
sont affichées ; ceci fait apparaître les autres. Le plan lui-même couvre
toujours toutes les bandes, puisque des spots arrivent de bandes que tu n'as pas.

**Bords de bande** — Les limites basse et haute de la bande, en kHz. Ajuste-les à
ta licence.

**Mode** — Le mode d'un segment. Propose les modes du plan standard plus tous les
modes de ta propre liste. « — aucun — » laisse ce tronçon sans mode.

**De (kHz)** — Le début du segment. Un segment court jusqu'au début du suivant :
changer un « de » déplace exactement une limite. Les lignes se retrient quand tu
quittes le champ.

**Jusqu'à (kHz)** — En lecture seule sauf sur la dernière ligne, où c'est le haut
de la bande (le même chiffre que la case de droite de « Bords de bande »).

**↑ / ↓** — Échangent le mode de ce segment avec celui du dessus ou du dessous, sans
toucher aux limites. Sert à corriger deux modes inversés.

**×** — Supprime le segment.

**Ajouter un segment** — Ajoute une ligne au milieu du dernier segment, prête à
être déplacée en tapant sa fréquence de début.

**Enregistrer** — Enregistre le plan. Rien ne change ailleurs tant que tu n'as pas
enregistré ; « non enregistré » signale des modifications en attente.

**Réinitialiser la région N** — Remet cette région au plan livré avec OpsLog. Les
deux autres régions ne sont pas touchées. À utiliser si tes modifications ont mal
tourné.

---

## Satellites

Où se trouve ton antenne satellite, les satellites qui t'intéressent, et le rotor
qui suit un passage. Explication complète dans [Satellites](Satellites-fr).

### Éléments orbitaux

**Récupérer** — Télécharge des éléments orbitaux frais (liste amateur de
Celestrak). La ligne à côté indique combien de satellites sont connus et l'âge des
éléments. Ils sont conservés sur disque : l'onglet fonctionne sans internet.

**Récupérer des éléments frais au démarrage quand ils ont plus de trois jours** —
Garde les éléments à jour sans y penser. Laisse coché sauf si le PC est hors
ligne ou si tu préfères mettre à jour à la main.

**Coller des éléments…** / **Ajouter** — Ajoute les éléments d'un satellite
qu'aucun flux ne diffuse encore (un lancement récent). Ils sont conservés à part
et survivent à chaque mise à jour.

### Satellites à suivre

**Disponibles / Suivis** — Clique un satellite pour le passer d'une colonne à
l'autre. Les satellites suivis sont ceux affichés dans l'onglet Satellites et la
liste des passages. N'en suis aucun et tous les satellites ayant éléments et plan
de fréquences sont affichés.

**Tout ajouter** / **Vider** — Tout suivre, ou rien.

**Rechercher…** — Filtre la colonne « Disponibles » par nom.

**Seulement ceux avec un plan de fréquences** — Masque les satellites pour
lesquels OpsLog n'a pas de fréquences. Coché par défaut ; décoche pour voir tous
les satellites ayant des éléments.

### Site et prévisions

**Altitude (m)** — La hauteur de l'antenne au-dessus du niveau de la mer. Elle
déplace l'horizon, donc le début et la fin d'un passage rasant. Par défaut 0.

**Passage minimal (°)** — Masque les passages dont le point culminant reste sous
cette élévation. Par défaut 10° ; baisse-le si ton horizon est dégagé.

**Prévoir sur (heures)** — Jusqu'où les passages sont listés. Par défaut 24.

**L'antenne satellite est sur un autre site…** — Un locator pour une station
satellite située ailleurs que le locator de ton journal. Laisse vide pour prévoir
depuis le locator des Informations station.

### Rotor azimut / élévation

**Pointer un rotor vers le satellite pendant le suivi** — Active le pointage
automatique. Les options suivantes n'apparaissent que si elle est cochée.

**Rotor** — Lequel de tes rotors suit le satellite (rafraîchir avec ↻). Les rotors
se configurent dans Réglages → Rotator ; ici on en choisit seulement un, en
général pas celui de l'HF. Voir [Cartes et antennes](Maps-and-Antennas-fr).

**Suivre l'azimut seulement** — Pour un rotor d'azimut simple sans moteur
d'élévation : le cap seul. Fonctionne bien pour les passages bas ; les passages
hauts sont perdus. Coché, n'importe quel rotor peut être choisi.

**Démarrer au-dessus de (°)** — Le mât ne bouge pas tant que le satellite n'a pas
dépassé cette élévation. Par défaut 0.

**Déplacer par (°)** — Le plus petit changement qui vaut une commande. Garde-le
dans ton ouverture de faisceau, sinon le rotor tourne en permanence. Par défaut 5°.

**Anticiper (s)** — Pointe là où sera le satellite dans ce nombre de secondes —
environ le temps que met ton rotor pour y arriver. Par défaut 0.

**Se tourner vers le prochain passage avant qu'il commence** — Dans la demi-heure
avant un lever, le mât est mis sur l'azimut où le satellite va se lever : les
premières minutes ne sont pas perdues à tourner. Coché par défaut.

**Ranger au nord, élévation zéro, à l'arrêt du suivi** — Range l'antenne après le
suivi. Décoché par défaut ; coche-le si tu veux une position de repos connue.

**Tester le rotor** — Enregistre les réglages et demande sa position au
contrôleur, pour prouver que la liaison marche avant un passage.

---

## Confirmations

Le statut QSL / eQSL / LoTW / envoi **apposé sur chaque nouveau QSO**, par service
— pour les contacts saisis à la main comme pour ceux enregistrés automatiquement
depuis WSJT-X, JTDX ou MSHV. Cette page n'envoie rien ; elle fixe la valeur de
départ sur laquelle les envois et le gestionnaire QSL agissent ensuite. Elle ne
s'applique qu'aux QSO enregistrés à partir de maintenant. Explication complète
dans [Gestion des QSL](QSL-Management-fr).

> ⚠ **Y en Envoyée veut dire déjà envoyé** : ces QSO ne sont jamais envoyés à ce
> service. Si un service ne reçoit plus tes contacts, regarde ici en premier.

Chaque liste propose : **— laisser vide —**, **Y (oui)**, **N (non)**,
**R (demandée)**, **Q (en file)**, **I (ignorer)**. R, N et Q sont envoyés ; Y et I
sont sautés ; vide laisse la colonne vide.

| Ligne | Envoyée | Reçue | Par défaut |
|---|---|---|---|
| **QSL papier** | ✔ | ✔ | Envoyée N (une carte n'est demandée que quand quelqu'un en veut une), Reçue N |
| **eQSL** | ✔ | ✔ | Envoyée R, Reçue N |
| **LoTW** | ✔ | ✔ | Envoyée R, Reçue N |
| **Clublog** | ✔ | ✔ | Envoyée R, Reçue N |
| **HRDLog** | ✔ | — | Envoyée R |
| **QRZ.com** | ✔ | ✔ | Envoyée R, Reçue N |
| **HamQTH** | ✔ | — | Envoyée R (le site ne publie pas de confirmations) |
| **HAMLOG.online** | ✔ | ✔ | Envoyée R, Reçue N |

**Envoyée** — Le statut d'envoi avec lequel démarre un nouveau QSO. Garde **R**
pour les services vers lesquels tu envoies automatiquement. Mets **N** si tu veux
choisir toi-même, dans le gestionnaire QSL, les contacts qui partent. Mets **I**
pour un service que tu n'utilises jamais.

**Reçue** — Le statut de confirmation avec lequel démarre un nouveau QSO. Garde
**N** : il passe à Y quand une confirmation est téléchargée ou saisie.

---

## Diplômes

Les diplômes que tu suis, la façon dont ils sont recalculés, la période du DX
Marathon, et les outils des districts russes. Explication complète dans
[Diplômes](Awards-fr).

**Rescanner les diplômes à la main** — Coché, enregistrer un QSO ne rescanne plus
tout le journal pour les diplômes ; tu appuies sur **Rescan** dans l'onglet
Awards quand tu veux des chiffres à jour. À cocher pour un très gros journal ou une
base partagée distante, où un rescan automatique après chaque QSO est lent.
Décoché par défaut.

**Tous les diplômes / Suivis** — Clique un diplôme pour le passer d'une colonne à
l'autre. Les diplômes suivis sont ceux affichés dans l'onglet Awards. Laisse la
colonne de droite vide pour tous les afficher.

**Tout ajouter** / **Vider** — Suivre tous les diplômes, ou aucun (ce qui les
affiche tous).

**Filtrer…** — Restreint la colonne de gauche par code ou par nom.

### DX Marathon

**Je fais le DX Marathon (année)** — Coché, toute l'application juge « nouveau »
sur l'année en cours : une entité ou une zone contactée les années précédentes mais
pas depuis le 1er janvier apparaît NOUVEAU sur les spots et dans la matrice de
saisie, avec une pastille MARATHON qui dit pourquoi. Ne le coche que si tu y
participes ; décoché par défaut, le DXCC étant sinon un total sur toute une vie.

**du / au** — Apparaissent quand la case est cochée. Mets des dates pour un
événement plus court (un « sprint » Marathon de quelques jours) ; laisse les deux
vides pour toute l'année civile.

**année entière** — Efface les dates et revient à l'année complète.

### Districts russes (RDA)

**Base des districts** — Indique combien d'indicatifs russes contient la base
intégrée. Rien à régler.

**Utiliser aussi le district actuel pour les stations sans historique connu** —
Lors du remplissage, un indicatif sans historique daté reçoit son district
actuel. Vrai pour la plupart des stations, mais c'est une supposition et non un
fait daté : décoché tant que tu ne le coches pas.

**Renseigner les districts** — Parcourt chaque QSO russe et lui attribue sa
référence RDA d'après le district où était la station le jour du contact. Une
référence attribuée à la main n'est jamais écrasée.

**Comparer** — Compare le district écrit dans ton journal avec la base et liste
les divergences. Ne modifie rien par lui-même. Clique un indicatif pour ouvrir le
QSO.

**Garder** (deux boutons par ligne) — Choisis, pour chaque divergence, la valeur du
journal ou celle de la base.

**garder la base partout** / **garder le log partout** / **effacer les
décisions** — Choisir pour toutes les lignes d'un coup, ou recommencer.

**Appliquer N décisions** — Écrit les districts choisis dans les contacts (champ
comté et référence de diplôme). Les lignes réglées quittent la liste.

---

## Services externes

Les carnets en ligne vers lesquels tes QSO sont envoyés, chacun dans son onglet.
Tout est par profil : un indicatif de concours peut envoyer vers d'autres services
que celui de la maison. Explication complète dans [Gestion des QSL](QSL-Management-fr).

**Supprimer aussi de QRZ.com, Club Log, HamQTH et CRX Cloud** — Au-dessus des
onglets, pour tous les services. Quand tu supprimes un QSO dans OpsLog, il est
aussi retiré de ces services. QRZ.com et CRX ne peuvent supprimer que les
enregistrements envoyés par OpsLog lui-même. Laisse décoché si tu veux que tes
carnets en ligne gardent tout, quel que soit le ménage fait en local.

### Commandes communes à la plupart des onglets

**Envoi automatique à chaque nouveau QSO** — Envoie chaque nouveau QSO au service
au moment où tu l'enregistres. Laisse décoché pour envoyer par lots depuis le
gestionnaire QSL.

**Moment de l'envoi** — Quand l'envoi automatique a lieu :
- **Immédiat** — dès que le QSO est enregistré.
- **Différé (1–2 min, permet de corriger les erreurs)** — te laisse le temps de
  corriger un indicatif mal tapé avant qu'il parte. Un bon choix par défaut.
- **À la fermeture (par lot)** — tout part en un lot à la fermeture d'OpsLog.
  Proposé seulement pour QRZ.com, Club Log, HRDLog.net, eQSL et DXNode.

**Tester la connexion** — Enregistre l'onglet et vérifie les identifiants auprès
du service.

### QRZ.com

**Clé API** — La clé API de ton logbook QRZ.com, dans les réglages de ton logbook
sur QRZ.com.

**Forcer l'indicatif de station** — Envoie cet indicatif comme indicatif de
station à chaque envoi, quoi que dise le QSO. À utiliser quand le logbook QRZ est
sous un autre indicatif que celui que tu enregistres ; laisse vide normalement.

**Par indicatif** — Une clé API par indicatif de station : F4XYZ, F4XYZ/P et un
indicatif spécial vont chacun dans leur propre logbook QRZ depuis un seul profil.
**Ajouter** crée une ligne ; des boutons portant les indicatifs trouvés dans ton
journal les ajoutent en un clic ; **Tester** vérifie la clé d'une ligne. Un
indicatif sans ligne utilise la ligne de son indicatif de base, puis la clé par
défaut ci-dessus.

### Club Log

**E-mail du compte** / **Mot de passe** — Tes identifiants Club Log.

**Indicatif du carnet** — Le carnet Club Log dans lequel envoyer. Laisse vide pour
utiliser l'indicatif du profil actif.

### HRDLog.net

**Indicatif de station** — L'indicatif du carnet HRDLog. Laisse vide pour utiliser
l'indicatif du profil actif.

**Code d'upload** — Se trouve sur HRDLog.net dans « My Account » ; il autorise les
envois pour cet indicatif.

**Annoncer ON AIR sur hrdlog.net** — Publie sur le site ta fréquence, ton mode et
ta radio en direct, toutes les deux minutes, tant que la radio est lisible.
Indépendant de l'envoi des QSO ; laisse décoché si tu ne veux pas afficher ton
activité.

### eQSL

**Identifiant (indicatif)** / **Mot de passe** — Tes identifiants eQSL.cc.

**Surnom QTH** — Sous quel profil de lieu eQSL classer les QSO. Requis seulement
si ton compte eQSL a plusieurs QTH ; laisse vide sinon.

### LoTW

**Utilisateur LoTW** / **Mot de passe LoTW** — Tes identifiants du site LoTW,
utilisés pour **télécharger** les confirmations. L'envoi passe, lui, par TQSL.

**Chemin TQSL** + **Parcourir** — Où est installé le programme TQSL de l'ARRL.
Utilise Parcourir plutôt que de taper le chemin.

**Station location** (+ recharger) — La Station Location TQSL utilisée pour
signer. Elle doit appartenir au certificat de l'indicatif que tu enregistres.
Recharger relit la liste depuis TQSL après en avoir créé une.

**Forcer l'indicatif de station** — Signe chaque QSO sous cet indicatif, à la place
de l'indicatif de station enregistré sur le QSO. Choisis la Station Location
correspondante. Laisse vide pour utiliser l'indicatif de chaque QSO.

**Par indicatif** — Une Station Location par indicatif de station, pour envoyer
plusieurs indicatifs depuis un seul profil. **Tester** vérifie qu'une location
fonctionne.

**Mot de passe de la clé** — Seulement si la clé privée de ton certificat est
protégée par un mot de passe dans TQSL.

**Considérer comme non envoyé** — **Non (N)** et/ou **Demandé (R)** : quels statuts
d'envoi comptent comme « encore à envoyer ». Doit inclure ton statut LoTW
« Envoyée » par défaut de la page Confirmations, sinon rien n'est jamais pris.

**Envoi automatique à la fermeture de l'application** — À la fermeture d'OpsLog,
signe et envoie tous les QSO non envoyés en un seul lot TQSL. LoTW n'a pas d'envoi
QSO par QSO.

**Écrire le journal de diagnostic TQSL (-t)** — Demande à TQSL d'écrire un journal
de diagnostic. À cocher seulement pour enquêter sur un problème d'envoi.

**Télécharger la liste LoTW** — Télécharge la liste publique ARRL des
utilisateurs LoTW, qui alimente le badge LoTW coloré à côté d'un indicatif. Le
badge reste caché tant que la liste n'a pas été téléchargée.

### Cloudlog (Cloudlog / Wavelog)

**Adresse de l'instance** — L'adresse de **ton** serveur Cloudlog ou Wavelog (une
IP du réseau local convient).

**Clé API** — Une clé en **lecture/écriture** créée sur ton instance dans
Account → API Keys.

**ID de station** — Le numéro de la Station Location sous laquelle les QSO sont
classés, depuis la page Station Locations de l'instance.

### CRX Cloud

**Clé API** — Ta clé, dans ton compte sur crx.cloud.

**Carnet** + **Lister mes carnets** — Le carnet CRX dans lequel les contacts sont
classés. Appuie sur « Lister mes carnets » pour le choisir par son nom, ou tape son
numéro. Envoie au fil du log : CRX date un contact à son arrivée, c'est pourquoi
« à la fermeture » n'est pas proposé.

### DXNode

**Clé du carnet** — La clé (commençant par `dxl_`) créée sur ta page carnet
dxnode.dev. Elle n'y est montrée qu'une fois ; une clé, un carnet. Les envois
partent par lots de 2000 au plus et gardent la date de chaque QSO : « à la
fermeture » convient donc ici.

### HAMLOG.online

**Connecter à HAMLOG.online** — OpsLog affiche un code ; approuve-le sur
HAMLOG.online (connecté avec WWPass) et choisis les indicatifs qu'OpsLog peut
utiliser. Une fois connecté, le panneau liste ces indicatifs, et **Déconnecter**
supprime le lien.

### HamQTH

**Identifiant** / **Mot de passe** — Ton compte HamQTH (le même que pour la
recherche d'indicatifs HamQTH).

**Indicatif du log** — Laisse vide sauf si ton compte héberge plusieurs journaux.

### POTA

**Jeton de session** + **Enregistrer le jeton** — Ton jeton de session pota.app
(l'en-tête « Authorization » d'une requête faite par pota.app dans ton
navigateur). Sert à synchroniser les références de parc depuis ton hunter log
POTA ; lance ensuite la synchro depuis le gestionnaire QSL. Le jeton expire ;
colle-en un nouveau quand la synchro échoue.

### OpsLog On Air

Un badge « on air » pour ta biographie QRZ.com, hébergé par OpsLog. Voir
[OpsLog On Air](OpsLog-On-Air-fr). Cet onglet s'enregistre avec ses propres
boutons.

**Publier mon statut on air** — Active la publication.

**Clé d'abonné** — Ta clé pour le service (bouton œil pour l'afficher).

**Adresse du service** — Laisse telle quelle sauf indication contraire.

**À coller dans ta bio QRZ.com** — Apparaît une fois le service configuré : copie
ce bout de code dans ta biographie QRZ.com.

**Enregistrer** / **Enregistrer et tester** — Enregistre, et vérifie au besoin que
le service a bien reçu ton statut.
