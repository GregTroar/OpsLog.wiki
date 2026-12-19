# Bases du log

> 🇬🇧 [Logging Basics](Logging-Basics)

## Le bandeau de saisie

Le bandeau enregistre un QSO depuis n'importe quel champ qu'il contient —
appuie sur **Entrée**. Champs : indicatif, RST envoyé/reçu, nom, QTH, locator,
bande, mode, fréquence émission/réception (split), heure de début et de fin,
commentaire et note.

- L'**indicatif** commande tout : le **drapeau**, la résolution DXCC hors ligne
  (pays, zones CQ/ITU, continent) depuis `cty.dat`, y compris `/MM` `/AM` `/B`
  et le traitement des zones d'appel (`/8`, `/W6`), plus les exceptions datées
  de DXpédition **ClubLog**.
- La **recherche d'indicatif** (QRZ.com / HamQTH) remplit nom / QTH / locator et
  affiche la photo et un onglet QRZ.com. À configurer dans Réglages →
  Recherche. Les indicatifs portables (`/M`, `/P`) sont aussi cherchés sur
  l'indicatif de base.
- **Pas de compte de recherche ?** Le nom, le QTH et le locator sont récupérés de
  la **dernière fois que tu as travaillé la station**, et pour les indicatifs US
  la base **FCC (ULS)** hors ligne remplit l'état, le comté et un locator de
  6 caractères pendant la frappe. Un vrai résultat QRZ/HamQTH l'emporte quand
  même.
- Pour les indicatifs **japonais**, le **registre des licences** hors ligne
  remplit la préfecture et le numéro JCC/JCG quand ces champs sont vides, à la
  date du contact. Télécharge-le dans **Réglages → Maintenance → Licences
  japonaises (JCC / JCG)** ; **Compléter les QSO japonais** y complète les
  contacts déjà dans le journal. Un badge **ULS** ou **JA REG** signale qu'un
  registre de licences connaît l'indicatif.
- Un badge vert **NEW** apparaît sur le champ Comté (Info / F2) quand le comté
  US n'a jamais été travaillé.
- **ÉCHAP** efface l'indicatif (et arrête la CW).
- Le petit **cadenas** à côté de **Commentaire** et **Note** conserve ce champ
  d'un QSO à l'autre au lieu de le vider — un commentaire qui dit SSTV, une note
  qui dit « alimentation solaire », vrais pour toute la session. Seul le cadenas
  est mémorisé d'un lancement à l'autre, jamais le texte.
- Un bouton de la barre du haut (**Masquer la saisie QSO et les widgets**) range
  toute la rangée de saisie pour laisser la place au journal ; le même bouton la
  fait revenir.
- **F1–F5** choisissent les cinq onglets du panneau de détails — Stats, Info,
  Diplômes, Moi, Étendu — comme l'indiquent les libellés. **Quand le
  manipulateur CW ou le manipulateur vocal tourne**, F1–F12 envoient tes macros
  à la place, et les onglets passent sur **Ctrl+F1 … Ctrl+F5**. Les libellés
  continuent d'afficher F1–F5 dans les deux cas, pour que le panneau ne change
  pas de taille quand tu actives un manipulateur.
- L'affichage de fréquence s'**accorde à la molette** : roule sur le chiffre des
  centaines / dizaines / unités de kHz et la radio suit.

### Options de la recherche d'indicatif

Réglages → Recherche prend un fournisseur **Principal** et un **Secours**
optionnel, consulté seulement si le Principal ne trouve rien ou échoue. *Test*
vérifie les identifiants sans les enregistrer.

- Mets les **deux sur aucun** en contest pour éviter tout accès réseau.
- Les **recherches réussies sont mises en cache** localement, pour ne pas
  interroger deux fois le même indicatif ; le TTL dit au bout de combien de temps
  on redemande. Cache désactivé, chaque indicatif est redemandé à chaque saisie —
  plus lent, et cela compte dans le quota quotidien QRZ.com.
- Le **surnom** enregistre le nom sous lequel l'opérateur se présente à l'air
  plutôt que ses prénom et nom déclarés, avec repli sur le nom complet si aucun
  n'est publié. QRZ.com seulement : HamQTH le fait déjà.
- **Afficher la photo** à côté de la matrice « déjà contacté » peut ralentir
  nettement les recherches un jour de contest chargé.

## La matrice bande/mode (Stats, F1)

Saisis un indicatif et l'onglet Stats répond à une seule question : **que me
manque-t-il avec cette station et avec son entité ?**

L'en-tête tient sur deux lignes. La première porte les pastilles — l'entité,
son rang [ClubLog Most Wanted](DX-Cluster-and-Spots-fr), DX MARATHON, NEW BAND
/ NEW MODE / NEW SLOT — et la seconde les décomptes : *tant de QSO avec cette
entité, tant avec cet indicatif*. Deux lignes parce que les pastilles vont et
viennent, et que les décomptes ne doivent pas se faire pousser hors de la ligne
par elles.

La grille en dessous, c'est tes bandes en colonnes et trois lignes de mode :
**PH** (phonie), **CW**, **DIG** (numérique). Clique une case pour lister les
contacts qu'il y a derrière.

### Ce que veut dire une couleur

Survole n'importe quelle case et elle te le dit en toutes lettres. La clé :

| Case | Signification |
|------|---------------|
| **Vert vif** | cet **indicatif** est confirmé sur cette bande et ce mode |
| **Vert doux** | cet **indicatif** est contacté ici, pas confirmé |
| **Bleu/violet vif** | l'**entité** est confirmée ici, par une autre station |
| **Bleu/violet doux** | l'**entité** est contactée ici, pas confirmée |
| **Vide** | rien de contacté sur cette bande et ce mode |
| **Encadrée** | la bande et le mode sur lesquels est la saisie en ce moment |

Deux petites marques se posent sur une case : un **point** veut dire que cet
indicatif-là a été contacté ici, et le **L** que la confirmation est sur LoTW.

« Confirmé » veut dire les sources que tu as cochées dans **Réglages → Cluster
DX → sources de confirmation** : un opérateur qui ne compte pas eQSL le dit là,
et la matrice suit.

Les couleurs elles-mêmes sont les tiennes : **Réglages → Apparence**.

### Quand un préfixe vaut deux entités

La matrice répond pour l’entité de l’indicatif **qui est dans le bandeau de
saisie à cet instant**, et quelques préfixes ne sont pas toujours la même entité.
3Y0, c’est l’**Antarctique** — sauf pendant les semaines d’une expédition à Bouvet,
que les [exceptions ClubLog](Settings-and-Data-fr#exceptions-clublog) placent sur
**Bouvet** selon la date. Taper 3Y0 dans la saisie montre donc l’Antarctique : c’est
juste pour le préfixe, et ce n’est pas ce que tu voulais vérifier.

Pour voir l’entité sous laquelle un CONTACT a été classé, pars du contact :

1. Vide le bandeau de saisie.
2. Va dans **QSO récents** et cherche l’indicatif (`3Y0K`).
3. Clique sur un de ses contacts.

La matrice répond alors pour ce QSO — Bouvet — parce qu’elle lit l’entité
**enregistrée sur la ligne** au lieu de résoudre le préfixe à nouveau. Le même
chemin marche pour tout indicatif dont l’entité a été corrigée à la main : le
journal se souvient de ce que tu as décidé, et cliquer le contact, c’est
interroger le journal plutôt que la table des préfixes.
### DX MARATHON

Avec l'interrupteur [DX Marathon](Awards-fr#le-cq-dx-marathon) activé (Réglages
→ Diplômes), la moitié *entité* de ce panneau répond sur l'**année en cours**
au lieu de tout le journal. Un pays dans ton log depuis 2019 et plus contacté
depuis apparaît comme un **nouveau**, parce que c'est ce qu'il est pour un
diplôme qui redémarre chaque 1er janvier — et la pastille MARATHON dit pourquoi
le verdict a changé.

Le décompte par indicatif, lui, n'est pas touché : *je l'ai déjà travaillé*
reste vrai quoi que tu chasses, et c'est ce qu'on veut savoir avant d'appeler
un doublon.

## Super Check Partial / N+1

À activer dans Réglages → Général (télécharge la liste communautaire
MASTER.SCP). Pendant que tu tapes un indicatif, un widget ancré en deux colonnes
montre les indicatifs connus qui **contiennent** ce que tu as tapé (Partiel) et
ceux à **une lettre près** (N+1) — clique pour corriger un indicatif busté.

## Modifier un QSO

Double-clique n'importe quelle ligne des **QSO récents** (ou de « déjà
contacté ») pour ouvrir l'éditeur complet : tous les champs ADIF répartis en
onglets — infos QSO, détails de la station contactée, références de diplômes,
infos QSL, contest, satellite et propagation, ma station, plus un éditeur
générique de **champs supplémentaires** pour tout champ ADIF qui n'a pas de
colonne dédiée.

### QSO invalide

Dans l'onglet **Infos QSL** de l'éditeur, **QSO invalide — ne compte pour rien**
garde le contact dans le journal mais le sort de tous les diplômes, de la
matrice bande/mode et du « déjà contacté » (il écrit `QSO_COMPLETE = N` en
ADIF). Le contact reste listé, barré, dans les QSO récents et le « déjà
contacté » — c'est sur cette ligne qu'on décoche la case. Seule cette case retire
un contact : un statut QSL *Ignorer ou invalide* (le `I` que Log4OM écrit pour un
service qu'il n'utilise pas) ne le fait pas.

## Opérations en masse

Sélectionne des lignes dans les QSO récents (un bouton **Tout sélectionner**
prend toutes les lignes affichées), puis clic droit :

- **Corriger pays et zones** depuis `cty.dat`, ou **mettre à jour depuis les
  bases d'indicatifs** (QRZ / ClubLog), avec une barre de progression.
- **Modifier un champ en masse** — poser un champ sur beaucoup de QSO : statuts
  de QSL et de confirmation *et leurs dates*, ma station, contest, propagation,
  références de la station contactée, commentaire, **locator**, et même la
  **fréquence** (la bande est recalculée, les valeurs hors bande refusées).
- **Envoyer vers** un service QSL, **exporter** la sélection ou le filtre en
  ADIF ou Cabrillo, **supprimer** (en retirant éventuellement le QSO de QRZ.com
  et Club Log — Réglages → Services externes, désactivé par défaut).

## Trouver les doublons

**Outils → Trouver les doublons** regroupe les QSO par même **indicatif + bande
+ mode** (éventuellement même jour ou même minute) et te laisse choisir lesquels
supprimer.

La colonne **Confirmé** indique une QSL, un LoTW ou un eQSL reçu. Le QSO gardé
dans chaque groupe est le confirmé, sinon le plus ancien. Avec **Protéger les
QSO confirmés** (coché par défaut), un exemplaire confirmé est verrouillé et
jamais supprimé.

## Notes

- La **matrice « déjà contacté »** montre les contacts précédents avec l'entité,
  par créneau bande/mode, pendant que tu tapes.
- Les références de diplômes sont détectées **en direct** à la saisie d'un
  indicatif — y compris depuis le QTH, le nom, le commentaire ou le locator que
  tu as tapés (voir [Diplômes](Awards-fr)).
- La pastille dans la barre du haut est le **sélecteur de station** : clique
  dessus pour changer de profil. Elle porte le **nom** du profil actif, parce que
  tous les profils d'un même opérateur ont le même indicatif ; l'indicatif et le
  locator sont dans son infobulle.
- La bande des **8 m** (40 MHz) est connue d'OpsLog et figure dans le plan de
  bande.

## Saisie manuelle — journaliser depuis du papier

La **saisie manuelle** fige la fréquence, la bande, le mode et les deux heures,
pour que tu puisses taper un contact depuis une feuille pendant que la radio
reste où elle est. Désactive-la et tout suit à nouveau la radio.

## Le menu Programmes

Le menu **Programmes** liste les programmes réglés dans **Réglages → Démarrage
auto** pour le profil actif : clique-en un pour le lancer (▶) ou l'arrêter (■) à
la main. **Tout lancer** et **Tout arrêter** agissent sur toute la liste,
**Configurer…** ouvre les réglages.

## La bande de widgets, dans ton ordre

La rangée de widgets à côté du formulaire de saisie — rotor, manipulateurs,
commutateur d'antennes, ampli, watchlist et les autres — se réorganise : glisse
pour la réarranger.

Un widget que tu as **désactivé garde sa place** et revient là où tu l'avais
laissé. Les widgets se déplacent **en bloc** : la saisie du QSO et le panneau
F1-F5 se placent donc avant ou après eux, pas au milieu.

## Saisie en lot — un carnet papier tapé en lignes

**Outils — Saisie en lot.** Pour une feuille de concours, le compte rendu d’un
copain, une activation notée sur un bloc : ce qui ne change pas d’un contact à
l’autre se pose **une fois** et se reporte, et chaque ligne ensuite, c’est un
indicatif et ce qui était différent.

```
d 20200110
stationcall F4BPO
tx 20m USB
h 1933
+2 auto
G4POP
IW3HLI #JN65ER <559
```

Sept lignes, deux contacts, rien tapé deux fois. La syntaxe est celle du Lazy
Log de Log4OM, commande pour commande, et la liste complète est à droite de la
fenêtre — cliquer une commande met son exemple dans la boîte.

La colonne de gauche montre ce que la prochaine ligne va hériter, et chaque
case se **corrige à la main** : la commande est une façon rapide de les remplir,
pas la seule. Une ligne non comprise est dite sous la boîte en rouge au lieu
d’être avalée.

Rien n’entre au journal tant qu’**Entrée** n’a pas mis les contacts en file et que
le bouton d’enregistrement ne les a pas envoyés. Chacun passe alors par le
chemin de log normal : entité, distance, comté, exception ClubLog, références de
diplômes et envois, exactement comme un contact enregistré en direct.

| Touche | |
|---|---|
| Entrée | met la ligne en file |
| Ctrl+S | enregistre la file |
| Ctrl+R | recommence la session |
## La barre de notifications

La bande entre le formulaire de saisie et les onglets, c’est là que la station
dit ce qu’elle vient de faire : un **spot de ton propre indicatif** (avec la
fréquence sur laquelle le skimmer t’a entendu, et le commentaire), un **fichier
ADIF ramassé** par la surveillance, un envoi accepté, un échec.

La barre est en deux moitiés : à **gauche**, ce que la station a fait — un
fichier écrit, un envoi accepté, un échec ; à **droite**, ce que l’air a dit —
un spot de ton indicatif, une entité confirmée. Une de chaque peut être devant à
la fois, donc un export ADIF n’attend pas derrière trois spots de skimmer.

Chacune s’affiche **cinq secondes** puis s’efface ; la suivante de ce côté-là la
remplace. Rien à fermer à la main. Le compteur à droite ouvre les **cent
dernières** de la session, avec le texte entier — c’est là qu’on lit vraiment
un long échec de TQSL ou de Club Log.

Ce que vaut un contact est dit **au moment où il est enregistré** — nouveau
DXCC, nouvelle bande, nouveau mode, nouveau créneau — jugé sur le journal un
battement avant que le contact n’y entre, donc la notification et la bandmap
ne peuvent pas se contredire. Le compte du jour est marqué à **10, 25, 50,
100** et au-delà.
Elle se range : le chevron à droite de la barre la ferme, le porte-voix de la
rangée de widgets la rappelle. Le choix voyage avec le dossier `data/` comme
les autres interrupteurs de panneaux.
Avant la 0.51.15, tout cela tenait sur une ligne de la barre d’état, trois
secondes chacune : deux arrivant ensemble, l’une passait inaperçue, et rien ne
permettait de redemander ce qu’elle disait.
Un **nouveau DXCC confirmé** allume la barre en or et clignote une minute :
*Nouveau DXCC confirmé : VP6WR — Pitcairn I.* Il est repéré en comparant les
entités créditées avant et après chaque import de confirmations — un
téléchargement LoTW ou QRZ, un fichier Club Log ou HAMLOG.online — donc il
nomme l'entité quelle que soit la source du crédit. Confirmé veut dire ce que le
décompte DXCC entend par là : LoTW ou une carte.
## Quand le journal partagé ne répond plus

Sur un journal MySQL, un contact enregistré alors que la base est inaccessible
est **sauvé dans un fichier local**, et rien n'est perdu : il rejoint le journal
automatiquement dès que la base répond à nouveau, qu'il vienne du formulaire de
saisie ou d'UDP.

Une chose à savoir pendant ce temps : le **« déjà contacté » ne comprend pas ces
QSO**. Ils ne sont pas encore dans le journal, donc une station que tu viens de
travailler peut encore s'afficher comme nouvelle.

Voir aussi : [QSO récents et filtres](Recent-QSOs-and-Filters-fr) ·
[Import et export ADIF](Import-and-Export-ADIF-fr)
