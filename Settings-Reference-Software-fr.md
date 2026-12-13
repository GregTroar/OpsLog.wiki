# Référence des réglages — Logiciel

> 🇬🇧 [Settings reference — Software](Settings-Reference-Software)

Tous les réglages du groupe **Configuration logicielle** de la fenêtre des
réglages, dans l'ordre de l'arborescence : Général, Apparence, E-mail, Recherche
d'indicatif, Listes → Bandes, Listes → Modes, DX Cluster, DXHunter et Connexions
(les intégrations UDP).

Les sections ADIF, Synchronisation, Publication web, Base de données et
Démarrage auto du même groupe sont décrites dans
[Référence des réglages — Données, synchro et maintenance](Settings-Reference-Data-fr).

---

## Général

**Langue** — La langue de l'interface : English, Français, Deutsch, Español,
Nederlands, Русский, Italiano ou Português. Le changement est immédiat. Un texte
pas encore traduit s'affiche en anglais.

**Affichage des dates** — **Standard** (2026-07-30 14:25), **Français**
(30-07-2026) ou **US** (07-30-2026). Affichage seulement : le log stocke toujours
les dates au format ADIF, donc changer ce réglage ne modifie aucun QSO et ne
casse aucun export.

**Affichage fréquence** — **Hz** (14.025.350) ou **kHz** (14.025). Affichage
seulement ; le log garde la fréquence au hertz dans tous les cas. Choisis kHz si
la forme longue te gêne et que les trois derniers chiffres ne te servent pas.

**Région IARU** — Région 1 (Europe, Afrique, Moyen-Orient), Région 2 (Amériques)
ou Région 3 (Asie-Pacifique). Elle fixe les limites de bande et les segments de
mode dessinés sur les band maps — le 40 m de la Région 2 va jusqu'à 7.300, celui
de la Région 1 s'arrête à 7.200. Elle ne filtre pas les spots et ne change pas ce
que tu peux loguer. Mets celle où tu trafiques.

**Thème** — Le thème de couleurs de toute l'interface : Auto (suit le système)
ou l'un des thèmes clairs, sombres et à contraste élevé. Une nouvelle
installation démarre en Sombre graphite.

**Focus auto sur « Déjà contacté » pour les stations connues** — Quand
l'indicatif saisi a déjà été contacté, l'onglet Déjà contactés passe devant tout
seul. Désactivé par défaut, car changer d'onglet pendant la frappe dérange ;
active-le si la première chose que tu regardes est toujours les QSO précédents.

**Cliquer un QSO récent remplit le champ indicatif vide** — Un clic sur une ligne
des QSO récents met cet indicatif dans le champ de saisie, à condition que le
champ soit vide. Pratique pour refaire la même station sur une autre bande.
Désactivé par défaut.

**« Déjà contacté » regroupe les indicatifs portables** — RK3DWA trouve aussi
RK3DWA/3, /P, /MM, et inversement, dans la liste des déjà contactés et la
matrice des bandes. Activé par défaut. Désactive-le si tu veux qu'une activité en
portable apparaisse comme nouvelle. Le contrôle de doublon en concours reste
toujours strict.

**Afficher le cap de l'antenne sur la carte principale** — Dessine le cap du
rotor sous forme de lobe sur la carte principale. Activé par défaut. Les bandes
qui le dessinent se règlent dans [Listes → Bandes](#listes--bandes) (colonne
Rotor).

**Ouvrir l'onglet États US sur un indicatif américain** — Fait passer l'onglet
États US devant quand tu saisis un indicatif américain. L'onglet existe dans
tous les cas ; ce réglage décide seulement s'il s'ouvre tout seul. Désactivé par
défaut ; utile si tu chasses le WAS.

**Assistant indicatifs Super Check Partial / N+1** — Affiche deux colonnes
pendant la frappe d'un indicatif : les indicatifs connus qui contiennent ce que
tu tapes (Partiel) et ceux à un caractère près (N+1). Le cocher télécharge la
liste communautaire MASTER.SCP. À activer en concours et dans les pile-ups, où un
indicatif erroné coûte des points. Voir
[Super Check Partial / N+1](Logging-Basics-fr#super-check-partial--n1).

**Utiliser aussi la liste Club Log (~180k indicatifs, hebdo)** — Visible une
fois le SCP activé. Fusionne la liste Club Log des indicatifs actifs sur l'air
ces trois dernières années avec MASTER.SCP, qui contient surtout des stations de
concours. Active-la si tu travailles beaucoup de DX hors concours et veux qu'ils
soient aussi proposés.

**Mettre à jour la liste SCP** — Retélécharge les listes tout de suite. La ligne
à côté indique combien d'indicatifs sont chargés et la date.

**Heure de début du QSO = heure de fin** — Logue l'heure de début égale au moment
où le QSO se termine. Utile quand tu appelles une station longtemps : sinon
l'heure de début est celle de la première saisie de l'indicatif, plusieurs
minutes trop tôt, et LoTW risque de ne pas apparier. Désactivé par défaut.

**Afficher le rythme QSO dans la barre du haut** — Ajoute un compteur de QSO par
heure dans la barre du haut, projeté sur les 10 et 60 dernières minutes. Utile en
concours et en run. Désactivé par défaut.

**Rechercher l'indicatif seulement après avoir quitté le champ** — La recherche
dans l'annuaire attend que tu quittes le champ indicatif au lieu de partir
pendant la frappe, et l'heure de début attend aussi. Active-le si les recherches
partielles consomment ton quota ou ralentissent une connexion faible. Désactivé
par défaut.

**Regrouper les modes digitaux en un seul (style DXCC)** — FT8, FT4, RTTY…
comptent comme un seul mode Digital dans la matrice des bandes et le cluster,
comme le DXCC les compte. Décoché, chaque mode numérique est un slot à part, donc
du FT4 après du FT8 est un nouveau mode. Active-le si tu ne chasses que les
catégories de mode du diplôme.

**Ligne numérique de la matrice** / **Lignes** — La ligne numérique sur laquelle
s'ouvre la matrice des bandes (DIGI = tous les modes numériques ensemble, ou un
mode précis comme FT8), et combien de lignes numériques elle affiche (1 à 3,
chacune avec son mode). La ligne tourne toujours parmi tes modes quand tu
cliques ; ce réglage dit seulement où elle commence. Choisis ton mode principal
si tu ne fais que du FT8 et en as assez de passer DIGI.

**Colonne SAT dans la matrice des bandes** — Ajoute une colonne satellite à la
matrice. À activer si tu trafiques en satellite. Désactivé par défaut.

**Chat OpsLog avec tous les utilisateurs (indicatif et nom)** — Rejoint le salon
partagé par tous les utilisateurs d'OpsLog ; un bouton globe apparaît dans la
barre du haut. Tu y apparais avec l'indicatif et le nom d'opérateur du profil
actif. Désactivé par défaut. Voir [Chat OpsLog](OpsLog-On-Air-fr#chat-opslog).

**Distances en miles** — Affiche toutes les distances en miles au lieu des
kilomètres. Affichage seulement.

**Vérifier les mises à jour au démarrage** — Cherche une nouvelle version au
lancement d'OpsLog. Activé par défaut. Ne le désactive que sur une station sans
internet ou dont les mises à jour sont gérées à la main.

**Envoyer des statistiques d'usage anonymes** — Un signal une fois par jour : ID
d'installation, version et système. Aucun indicatif, aucune donnée de QSO. Activé
par défaut ; décoche pour refuser.

**Dessiner la fenêtre avec la carte graphique** — Linux uniquement. Activé par
défaut. Désactive-le si les petits caractères sont flous ; redémarre OpsLog pour
appliquer.

**Code beta** — Un code donné par l'auteur propose les versions de test dans la
mise à jour. Laisse-le vide (canal normal) sauf si on t'a demandé de tester une
version. Le champ affiche **actif** ou **code inconnu** pendant la frappe.

### Vue principale

Ce que l'onglet Principal affiche, enregistré par profil. Détails :
[Réglages et données](Settings-and-Data-fr).

**Colonnes** — Le nombre de colonnes de volets de l'onglet Principal (1 à 5).

**Lignes** (une par colonne) — Le nombre de volets de chaque colonne (1 à 3) :
la colonne 1 peut avoir deux volets et la colonne 2 un seul.

**Séparation des volets** — Comment les volets se distinguent à l'écran :
**Aucune**, **Contour**, **Contour + titres** ou **Couleur + titres**. Par
ordinateur.

**Choix des volets** — Une liste par case, par exemple les deux cartes, QSO
récents, Spots cluster, Digital, Déjà contactés, Contrôle station, Watchlist,
Wattmètre, Globe, Qui m'entend, Gestion de net, et les consoles radio
disponibles avec ton backend CAT (Flex, Icom, Yaesu, Elecraft, SunSDR, distante).
Toutes les cases sauf la première peuvent être **— aucun —**. Les cases vides se
referment ; le panneau le signale quand la forme affichée diffère de celle
demandée.

### Chiffrement des mots de passe

**Phrase secrète** / **Confirmer** / **Chiffrer** — Chiffre tous les mots de
passe enregistrés (annuaire, cluster, e-mail, carnets en ligne…) avec une phrase
secrète qu'OpsLog demande à chaque lancement. Les valeurs chiffrées voyagent avec
ton dossier de données ; sur un autre PC, il suffit de retaper la phrase. À
utiliser si d'autres personnes ont accès à ton dossier de données. En cas
d'oubli de la phrase, les mots de passe sont irrécupérables et doivent être
ressaisis. Voir [Sécurité](Security-fr).

**Nouvelle phrase secrète** / **Changer** — Visible une fois le chiffrement actif
et déverrouillé : remplace la phrase.

**Retirer le chiffrement (stocker les mots de passe en clair)** — Revient au
stockage en clair.

### Exceptions ClubLog (overrides DXpédition)

**Utiliser le Country File ClubLog pour la résolution d'indicatif** — Ajoute les
exceptions d'indicatif datées de Club Log, que cty.dat n'a pas : un indicatif de
DXpédition ou réattribué est alors rattaché à la bonne entité pour la date du
QSO. Conseillé aux chasseurs de DXCC. La première fois que tu le coches, les
données sont téléchargées.

**Télécharger / Mettre à jour les données ClubLog** — Retélécharge le fichier
tout de suite. La ligne à côté indique le nombre d'exceptions chargées et la
date.

### ClubLog Most Wanted

**Afficher le rang « Most Wanted » de ClubLog dans la matrice de saisie** —
Ajoute une pastille `MW #rang` à côté du nom de l'entité, personnalisée pour ton
indicatif. Active-le pour voir d'un coup d'œil la rareté d'une entité. La liste
est téléchargée la première fois.

**Télécharger / Mettre à jour Most Wanted** — Retélécharge la liste tout de
suite.

---

## Apparence

**Bande de saisie et widgets en bas** — Échange toute la bande du haut (bande de
saisie, panneau F1-F5, widgets) avec la zone à onglets, pour que le champ de
saisie soit en bas. Pour un écran placé en hauteur. Désactivé par défaut.

**Taille de la saisie et des détails** — 100 % à 200 %. N'agrandit que la bande
de saisie et le panneau de détails, ce qu'on lit pendant un QSO, et laisse le
log et les cartes à leur densité. Pensé pour les opérateurs qui voient mal.

**Police** — La police de toute l'interface, choisie parmi celles installées sur
cet ordinateur. **Par défaut** garde celle d'OpsLog.

**Taille** — La taille de base du texte, de 11 à 16 (13 par défaut).

**Zoom** — 100 % à 175 %. Agrandit tout, texte et cadres. Utile sur un écran à
haute résolution où tout paraît minuscule. Ctrl+0 revient à 100 %.

**Marquer les utilisateurs LoTW sur la band map** — Affiche sur les spots de la
band map le même badge **L** que la liste du cluster pour les stations qui
utilisent LoTW.

**Marquer les membres eQSL sur les band maps** — **E** pour un membre, **AG**
pour Authenticity Guaranteed. Activé par défaut ; décoche si eQSL ne t'intéresse
pas.

**Alterner la couleur des lignes dans QSO récents** — Une ligne sur deux sur un
fond légèrement différent, pour ne pas perdre la ligne dans un tableau large.
Activé par défaut. **Ligne alternée** choisit la couleur ; **Suivre le thème**
revient à celle du thème.

**Colorer les lignes entières selon le statut QSL** — Colore les lignes du
tableau du log selon le statut QSL, comme Logger32. Une fois coché :

- **Style** — **Barre à gauche**, **Ligne remplie**, **Les deux** ou **Texte**.
  Avec une ligne remplie, **Intensité** règle la force de la teinte.
- **Les règles**, par ordre de priorité — **À envoyer**, **Confirmé**,
  **QSL envoyée**, **Contacté, rien envoyé**. Un contact est souvent plusieurs à
  la fois ; la première règle qui correspond décide de la couleur. Chaque règle
  s'active ou se désactive, reçoit une couleur (palette ou **Choisir une
  couleur**) et peut être limitée à certains canaux : QSL papier, LoTW, eQSL,
  QRZ.com, HAMLOG.online. Aucun coché = tous.

**Choisir les couleurs de la matrice bandes/modes** — Recolore la grille
PH/CW/DIG des Stats (F1) : indicatif confirmé, indicatif contacté, entité
confirmée, entité contactée, jamais contacté, saisie en cours, et les deux points
« cet indicatif contacté / confirmé ». Une ligne d'aperçu montre le résultat en
direct. Décoché, chaque thème garde ses couleurs. **Revenir aux couleurs du
thème** les réinitialise.

**Ordre des widgets** — L'ordre de toute la bande à côté de la saisie : saisie du
QSO, panneau F1-F5 et chaque widget. Glisse une ligne pour la déplacer ; un
widget désactivé garde sa place. **Rétablir l'ordre par défaut** le restaure.
Voir [La bande de widgets, dans ton ordre](Logging-Basics-fr#la-bande-de-widgets-dans-ton-ordre).

---

## E-mail

Le compte de messagerie qu'OpsLog utilise pour envoyer : enregistrements audio
des QSO, cartes QSL OpsLog et **Aide → Envoyer le journal à F4BPO**. Plus de détails
dans [eQSL par e-mail](QSL-Management-fr#eqsl-par-e-mail).

**Enable e-mail sending** (activer l'envoi d'e-mails) — L'interrupteur général.
Décoché, rien n'est jamais envoyé.

**SMTP server** — Le serveur de courrier sortant de ton fournisseur, par exemple
`smtp.gmail.com`.

**Port / encryption** — **STARTTLS (587)**, **SSL/TLS (465)** ou **Aucun**.
Prends ce que ton fournisseur indique ; 587 en STARTTLS est le cas courant.
Aucun ne sert que pour un relais local.

**Le SMTP requiert une authentification** — Coché pour presque tous les
fournisseurs. Ne décoche que pour un relais qui accepte le courrier sans
identifiant.

**Utilisateur** / **Mot de passe** — L'identifiant du compte de messagerie. Avec
Gmail ou Microsoft, utilise un **mot de passe d'application** : le mot de passe
normal est refusé.

**Adresse expéditeur** — L'adresse d'où part le courrier.

**Adresse de réponse** — Facultative. Où vont les réponses de tes
correspondants, par exemple ta boîte perso. Vide = l'adresse expéditeur.

**Envoyer un e-mail test** — Enregistre les réglages et envoie un message de test
pour les vérifier.

**E-mail d'enregistrement QSO** — **Objet** et **Corps** du message qui
accompagne l'enregistrement audio d'un QSO. Variables : `{CALL}` `{DATE}`
`{BAND}` `{MODE}` `{MYCALL}`.

**E-mail de carte QSL OpsLog** — **Objet** et **Corps** du message qui
accompagne une carte QSL OpsLog, avec les mêmes variables.

**Envoyer auto la QSL OpsLog à l'enregistrement d'un QSO** — Envoie la carte dès
que le QSO est enregistré, mais seulement si le contact a une adresse e-mail
(trouvée dans l'annuaire) et qu'un modèle QSL par défaut existe. Désactivé par
défaut ; laisse-le décoché si tu préfères choisir qui reçoit une carte.

**Choisir un de mes modèles au hasard** — Chaque carte utilise l'un de tes
modèles QSL au hasard au lieu du modèle par défaut. Coche les modèles parmi
lesquels tirer (visible à partir de deux modèles) ; aucun coché = tous.

**Message QSL par défaut (sur la carte)** — Imprimé sur la carte quand le QSO n'a
pas son propre Message QSL, par ex. « Merci pour le QSO ». Le Message QSL d'un
QSO l'emporte toujours.

---

## Recherche d'indicatif

Un fournisseur **Principal** et un **Secours** facultatif, consulté seulement si
le Principal ne trouve rien ou échoue. Plus de détails dans
[Options de la recherche d'indicatif](Logging-Basics-fr#options-de-la-recherche-dindicatif).

**QRZ.com** / **HamQTH** — **Utilisateur** et **Mot de passe** de chaque service.
QRZ.com demande un abonnement XML pour les données complètes ; HamQTH est
gratuit.

**Principal** / **Secours** — Quel service est interrogé d'abord et lequel sert
de secours. Un fournisseur ne peut être choisi qu'une fois ses identifiants
remplis. Laisse les deux vides pendant un concours pour ne pas toucher au réseau.

**Test** — Lance une recherche d'essai avec les identifiants saisis, sans les
enregistrer. **Résultat** affiche la réponse.

**Afficher les photos de profil QRZ** — Affiche la photo de l'opérateur. Peut
ralentir nettement les recherches un jour de concours chargé ; désactive-le
alors.

**QRZ.com : utiliser le surnom comme nom** — Remplit Nom avec le prénom sous
lequel l'opérateur se présente à l'air plutôt que son nom officiel. QRZ.com
seulement ; HamQTH le fait déjà.

**Prénom seulement** — Le champ Nom ne reçoit que le prénom (QRZ.com et HamQTH),
comme dans Logger32. Les indicatifs déjà dans le cache gardent leur nom complet
jusqu'à expiration de leur entrée.

**TTL (jours, 0 = pas de cache)** — Combien de temps une recherche réussie est
gardée avant qu'OpsLog ne redemande au service. 0 désactive le cache : chaque
indicatif est redemandé à chaque fois et compte dans le quota QRZ.com.

**Vider le cache** — Oublie toutes les recherches en cache, par exemple quand une
station a mis à jour sa page d'annuaire.

---

## Listes → Bandes

Les bandes proposées par l'interface : la bande de saisie, la grille des slots et
le sélecteur de band map n'affichent que ce qui est dans la colonne de droite.
Plus de détails dans
[Bandes et modes : tes listes, partout](Settings-and-Data-fr#bandes-et-modes--tes-listes-partout).

**Disponibles** — Le catalogue des bandes. Clique une bande pour l'ajouter.

**Bande perso (ex. 4m)** + **+** — Ajoute une bande absente du catalogue.

**Sélectionnés** — Tes bandes. Les flèches règlent l'ordre d'affichage ; la
corbeille retire une bande.

**Rotor** — Coche les bandes qui sont sur une antenne orientable : le cap de la
beam n'est dessiné sur la carte que sur ces bandes. Décoche une bande sur une
verticale ou un dipôle, où un lobe en travers de la carte serait trompeur. Rien
de coché = toutes les bandes le dessinent.

---

## Listes → Modes

**Disponibles** — Le catalogue des modes, chacun avec son RST par défaut. Clique
un mode pour l'ajouter.

**Mode perso** + **+** — Ajoute un mode absent du catalogue.

**Sélectionnés** — Tes modes, ceux qu'affiche chaque sélecteur de mode. Les
flèches règlent l'ordre ; **Mode** peut être renommé ; **RST env** et **RST reç**
sont les reports remplis quand tu choisis ce mode dans la saisie, sauf si tu en
as déjà tapé un ; la corbeille retire un mode. **Ajouter une ligne** ajoute une
ligne vide à remplir.

**Listes de report RST** — Les choix proposés dans les listes RST de la saisie,
par famille de modes : **Phonie (SSB/AM/FM)**, **CW / RTTY / PSK**,
**Numérique (FT8/FT4/JT…) — dB** et **SSTV — RSV**. Une valeur par ligne ; la
première est en haut de la liste.

---

## DX Cluster

Un ou plusieurs nœuds telnet. Le premier activé est le **maître**, celui qui
envoie les commandes et les spots. Plus de détails dans
[Cluster DX et spots](DX-Cluster-and-Spots-fr).

**La liste des nœuds** :

- **Case (activé)** — Le nœud est utilisé. Décoché, il est gardé mais jamais
  connecté.
- **Auto** — Le nœud est connecté au démarrage (avec la *Connexion auto*
  ci-dessous). Décoche-le pour un nœud que tu veux ouvrir seulement à la main.
- **Statut** — Connecté, en connexion, en reconnexion (avec le nombre
  d'essais), erreur ou déconnecté.
- **Actions** — Connecter / déconnecter ce nœud, **Monter** / **Descendre** (le
  premier activé est le maître), **Éditer**, **Supprimer**.

**Ajouter cluster** — Ouvre l'éditeur de nœud (ses libellés sont en anglais) :

- **Partir d'un cluster connu** — Remplit l'adresse et le port d'un nœud connu.
  Tout reste modifiable.
- **Display name** (nom affiché) — Le nom du nœud dans les listes.
- **Host** / **Port** — L'adresse telnet (7300 est courant).
- **Login callsign (optional)** — Vide = connexion avec l'indicatif du profil
  actif. Remplis-le pour te connecter sous un autre indicatif, par ex. avec un
  SSID.
- **Password (optional)** — Seulement pour les nœuds qui en demandent un.
- **Init commands** — Envoyées une par ligne, à 0,5 s d'intervalle, juste après
  la connexion, par ex. `set/needsdxcc` ou `sh/dx 30`. Les lignes commençant par
  `//` sont des commentaires.
- **Couleur de l'heure des spots** — L'heure de chaque spot venant de ce nœud
  s'affiche dans cette couleur. Pratique pour reconnaître ton propre skimmer
  d'un coup d'œil. Vide = pas de couleur.
- **Enabled** — Identique à la case de la liste.

**Tout connecter** / **Tout déconnecter** — Agissent sur tous les nœuds activés
à la fois.

**Connexion auto de tous les activés au démarrage** — Connecte les nœuds activés
(ceux où **Auto** est coché) au lancement d'OpsLog. Désactivé par défaut.

**Boutons de commande** — Douze boutons pour l'onglet Cluster, chacun avec un
libellé (**Bouton**) et la **Commande** qu'il envoie au nœud maître, par exemple
un filtre que tu utilises souvent.

**Déjà contacté seulement sur le même slot** — Un spot n'est « contacté » que si
cet indicatif a été fait sur la même bande et le même mode, pas n'importe où.
Active-le si tu chasses les slots bande-mode. Désactivé par défaut.

**Atténuer les spots qui n'apportent rien** — Les spots déjà contactés sur cette
bande et ce mode, sans marqueur, sont estompés. Activé par défaut ; désactive-le
quand tu lis la liste comme une liste (concours, net, surveillance de bande).

**Durée de vie des spots** — Minutes avant qu'un spot soit retiré de la liste du
cluster et de toutes les band maps : Garder (0, par défaut), 5, 10, 15, 30, 60,
ou toute valeur jusqu'à 720. Plus court garde les band maps à jour ; Garder s'en
remet au seul *Nombre de spots conservés*.

**Nombre de spots conservés** — Combien de spots la liste garde : 500, 1000 (par
défaut), 2500, 5000, ou toute valeur jusqu'à 10 000. Le premier des deux, ce
nombre ou la durée de vie, qui est atteint retire le spot. Baisse-le sur un vieux
PC si la liste du cluster rame.

**Marquer la station que l'on quitte** — Si tu laisses un indicatif dans le champ
de saisie et bouges le VFO de plus de 400 Hz, la station est marquée là où tu
l'as entendue, sur la band map et le panadapter. Jamais envoyé à un cluster.
Désactivé par défaut. Voir
[Marquer une station là où tu l'as entendue](DX-Cluster-and-Spots-fr#marquer-une-station-là-où-tu-las-entendue).

**Mettre le commentaire du spot dans le champ Commentaire** — Quand tu cliques
un spot (liste, band map ou panadapter), son commentaire va dans le Commentaire
du QSO. Désactivé par défaut ; active-le si les commentaires des spots contiennent
ce que tu veux garder (un parc, un IOTA, une route QSL).

**Surveiller les ouvertures de bande** — Sur 10, 6, 4 et 2 m, OpsLog guette une
ouverture ; le cocher ajoute les deux nœuds RBN et démarre le flux PSK Reporter.
Une fois coché :

- **Boutons de bande** — Les bandes surveillées.
- **Compter les récepteurs à moins de … km** — À quelle distance un récepteur
  doit être pour que son report prouve quelque chose sur ton trajet (300 km par
  défaut ; 100 km convient au 2 m, 1000-2000 km là où les stations sont rares).
  Partagé avec Chase new.
- La ligne en dessous indique si le flux PSK Reporter est actif ; il a besoin de
  ton locator.

Voir [Ouvertures de bande](DX-Cluster-and-Spots-fr#ouvertures-de-bande).

---

## DXHunter

Ce que tu chasses. Cela commande les badges du DX Cluster, des décodages FT et de
Chase new.

**Chasse** — **Nouveau — jamais contacté** (par défaut) ne signale que ce que tu
n'as jamais contacté ; **Nouveau et non confirmé** garde une catégorie signalée
jusqu'à sa confirmation.

**Confirmé par** — LoTW, Carte QSL, eQSL, QRZ.com : les confirmations qui
comptent. La matrice bandes/modes se colore d'après elles quel que soit le mode
de chasse. LoTW, carte et eQSL sont cochés par défaut ; décoche eQSL s'il ne
compte pas pour les diplômes que tu chasses.

**Chasser le POTA** — Décoché : plus de badge ni de filtre NOUVEAU POTA, et la
colonne POTA reste vide. Activé par défaut.

**Chasser le SOTA** — Décoché : la colonne SOTA reste vide. Activé par défaut.

**Chasser les comtés US** — Décoché : plus de badge ni de filtre NOUVEAU COMTÉ
dans le cluster. Activé par défaut.

**Chasser les nouveaux préfixes** — Décoché : plus de badge ni de filtre
NOUVEAU PFX. Activé par défaut.

**Chasser les états US** — Décoché : plus de badge ni de filtre NOUVEL ÉTAT.
Activé par défaut.

**Chasser les zones CQ (WAZ)** — Signale les nouvelles zones CQ par bande,
d'après la zone CQ enregistrée sur tes QSO. Activé par défaut. **Une fois sur une
bande suffit** — coché, une zone contactée sur n'importe quelle bande n'est plus
nouvelle.

**Chasser les nouveaux locators** — Signale les carrés locator qu'il te manque.
Désactivé par défaut ; pour le VUCC ou les chasseurs de carrés. En dessous :

- **Carré déjà fait selon** — Quand un carré compte comme déjà contacté : cette
  bande + ce mode exact, cette bande + tout mode FT, cette bande + tout mode
  numérique, ou toutes bandes avec les trois mêmes choix. Plus étroit = plus de
  carrés à chasser. Voir
  [Quand un carré est-il encore NEW ?](Digital-Modes-and-GridTracker-fr#quand-un-carré-est-il-encore-new-).
- **Enregistrer les locators des décodages FTx** — Garde les carrés entendus
  dans les décodages d'un lancement à l'autre. Toujours actif quand la chasse aux
  locators l'est. La ligne en dessous compte les locators connus et ceux en
  attente d'écriture.

**Chasse au nouveau (PSK Reporter)** — Un panneau des stations décodées près de
chez toi qui sont nouvelles pour ton log. Modes numériques seulement. Désactivé
par défaut. Une fois coché :

- **Compter les récepteurs à moins de … km** — Distance maximale d'un récepteur
  pour compter comme proche de toi. Partagé avec la veille d'ouvertures.
- **Bandes à lister** — Les bandes que le panneau liste (**Toutes** les coche
  toutes). Cela ne change pas ce que ta station peut travailler.

Voir [Chase New](Digital-Modes-and-GridTracker-fr#chase-new--ce-qui-est-à-lantenne-près-de-chez-toi).

**Analyser la station appelée** — Un panneau à côté des décodages : t'a-t-il
décodé, et où son passe-bande est libre. Désactivé par défaut. **Flux auquel
s'abonner** : **Cette station seulement (léger)**, par défaut, ou **Toute la
bande (instantané, lourd)** pour un opérateur qui change sans cesse de cible sur
un PC puissant. Voir
[Modes numériques : WSJT-X, GridTracker et OpsLog ensemble](Digital-Modes-and-GridTracker-fr).

**Décodages gardés dans le panneau** — 250, 500 (par défaut), 1000, 2000, 5000,
ou toute valeur jusqu'à 20 000. Tout ce qui a plus d'une demi-heure est jeté de
toute façon. Baisse-le si la liste des décodages rame.

**Durée de vie des spots dans la watchlist** — Minutes pendant lesquelles un spot
reste dans la vue watchlist : 0 (les affiche tous), 15, 30, 60, 120, 240, ou
toute valeur. Elle ne peut que masquer : un spot déjà retiré par la durée de vie
du cluster ne revient pas.

**Nettoyer la liste de veille automatiquement** + **jours sans spot** — Un
indicatif déjà spotté qui reste silencieux ce nombre de jours est retiré. Un
indicatif jamais spotté est conservé. Désactivé par défaut.

**Contest** — Comment une flotte d'indicatifs spéciaux rejoint la watchlist toute
seule :

- **Ajout auto sur** — Tout indicatif spotté *contenant* ce texte rejoint la
  watchlist comme entrée contest (WWA attrape TM29WWA, HB9WWA, F4WWA/P). Vide =
  désactivé.
- **Et ces indicatifs, un par ligne** — Indicatifs ajoutés comme entrées contest
  même s'ils ne contiennent pas le texte.

**Appel automatique** — OpsLog répond à la meilleure station sur l'air sans que tu
cliques. **Cela met ton émetteur en émission tout seul** : laisse-le décoché sauf
si c'est voulu. Toutes les règles dans
[L'appel automatique](Digital-Modes-and-GridTracker-fr#lappel-automatique). Une
fois coché :

- **Chasser uniquement** — Un ou plusieurs indicatifs (espace ou virgule) ; rien
  d'autre n'est appelé. Vide = appeler ce dont le log a besoin.
- **Appels avant abandon** (7) et **si surveillé** (15) — Combien de fois une
  station est appelée avant abandon, normalement et pour un indicatif surveillé.
- **Périodes manquées** (3) — Tes propres périodes d'émission sans décodage de la
  station avant de la laisser tomber.
- **Séries par station** (3) et **Repos (tours)** (1) — Combien de séries
  d'appels une station reçoit, et combien de ses tours attendre entre deux.
- **N'appeler que ce qu'affiche la liste des décodages** — Activé par défaut :
  les filtres de la liste des décodages pilotent aussi l'émetteur.
- **Répondre à une station qui en travaille une autre** — MSHV et OpsLog
  uniquement ; WSJT-X et JTDX jettent cette réponse sans l'émettre. En dessous,
  **autres appelants avant de laisser une station tranquille** (5) : une station
  déjà appelée par autant d'autres est dans un pile-up et est ignorée ; 0
  désactive le frein.
- **Répondre aux stations qui m'appellent, même si le log n'en a pas besoin** —
  Activé par défaut. Décoché, l'appel auto ne contacte que les stations
  recherchées, puis se tait. Un indicatif surveillé reçoit toujours une réponse.
- **Journaliser chaque décision** — Écrit une ligne par période dans le journal
  de l'application. À utiliser quand rien n'est appelé et que tu veux savoir
  pourquoi ; laisse-le décoché le reste du temps.

---

## Connexions (intégrations UDP)

Comment OpsLog dialogue avec WSJT-X, JTDX, MSHV, JTAlert, GridTracker, N1MM,
PstRotator et d'autres logiciels. Chaque service, les ports et les pièges sont
décrits dans [Connexions](Connections-fr) et
[Modes numériques : WSJT-X, GridTracker et OpsLog ensemble](Digital-Modes-and-GridTracker-fr).

**Surligner les décodages dans WSJT-X / JTDX** — Colore les indicatifs dans la
fenêtre Band Activity du décodeur d'après ton journal. Une fois coché :

- **Couleurs** — Une couleur de fond chacune pour Watchlist, Nouveau DXCC,
  Nouvelle bande, Nouvel état et Contactée ; la couleur du texte en découle.
  **Rétablir les couleurs d'origine** les restaure.
- **Marquer les stations déjà contactées** — Colore aussi les stations déjà
  contactées, pas seulement celles qu'il te manque.

**Changer le mode du décodeur depuis les spots** — Cliquer un spot FT4 pendant
que WSJT-X / JTDX est en FT8 change aussi son mode. Activé par défaut.

**Entrant — OpsLog écoute**, **Sortant — OpsLog envoie**, **Entrant TCP —
OpsLog écoute** — Trois listes de connexions. Chaque ligne a une case
d'activation, **Modifier** et **Supprimer** ; **Ajouter** en crée une. Les lignes
inutiles peuvent simplement rester décochées.

**L'éditeur de connexion** :

- **Nom** — Ton libellé pour la ligne.
- **Type de service** — En choisir un remplit des valeurs par défaut sensées.
  Entrant : WSJT-X / JTDX / MSHV (logue les QSO FT8/FT4 et remplit l'indicatif en
  direct), Message ADIF (JTAlert, GridTracker), N1MM Logger+ (XML contest),
  Indicatif distant (DXHunter, personnalisé). Entrant TCP : Protocole WSJT-X en
  TCP (YONIQ). Sortant : ADIF Message (chaque QSO enregistré), QSO enregistré
  WSJT-X, Relayer le flux WSJT-X, Message personnalisé, Fréquence PstRotator,
  N1MM RadioInfo (fréq + mode), Ampli RF2K-S (suivi de bande).
- **Port** — Le port UDP ou TCP. Doit correspondre à l'autre logiciel.
- **Multicast** + **Groupe multicast** — Écoute un groupe multicast au lieu d'une
  adresse unique, pour que plusieurs logiciels reçoivent le même flux WSJT-X.
  Utilise le même groupe que le logiciel émetteur (WSJT-X / MSHV : 239.255.0.1).
- **IP de destination** — Sortant seulement : où partent les paquets. 127.0.0.1
  pour un logiciel sur le même PC ; pour le RF2K-S, l'adresse de diffusion de son
  réseau (par ex. 192.168.1.255).
- **Envoyer aux carnets en ligne** — Lignes entrantes qui loguent des QSO :
  **Sauf concours** (par défaut), **Toujours** ou **Jamais** envoyer les QSO reçus
  par ce chemin.
- **Activé** — Identique à la case de la ligne.

Les lignes **Message personnalisé** ont en plus :

- **Déclencheur** — Changement de bande (radio), QSO enregistré, Commande de
  rotor, Recherche d'indicatif, Alerte de spot.
- **Envoi** — **Message UDP** ou **URL (HTTP GET)**.
- **URL** — Pour HTTP ; les identifiants peuvent s'écrire
  `http://user:pass@hôte/…` et sont stockés tels quels.
- **IP de destination**, **Fin de ligne** (Aucune, LF, CRLF) et **Message** —
  Pour UDP.
- **Champs de ce déclencheur** — Les `{champs}` que le déclencheur choisi sait
  remplir ; tout autre champ sort vide.

Pour un commutateur d'antennes, les relais de Station Control conviennent mieux
qu'une URL au changement de bande : ils tiennent l'état.

**Tout recharger** — Redémarre chaque écouteur activé, après une modification
manuelle ou quand un port était occupé.
