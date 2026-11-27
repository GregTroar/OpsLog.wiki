# Import et export ADIF

> 🇬🇧 [Import and Export ADIF](Import-and-Export-ADIF)

OpsLog est **conforme ADIF 3.1.8** : dictionnaire de champs complet, 30 colonnes
promues, un éditeur générique de « champs supplémentaires » pour tout ce qui ne
l'est pas, et des modes d'export standard / complet.

## Import

**Fichier → Importer** (`Ctrl+O`) → choisis un fichier `.adi` / `.adif` → le
dialogue **Importer ADIF** s'ouvre avec les options ci-dessous. L'import se fait
dans le journal du **profil actif**. Un fichier **sans en-tête** (des
enregistrements collés depuis un autre log) s'importe très bien. La progression
s'affiche en direct ; un résumé suit — importés / mis à jour / doublons /
ignorés / total — avec les listes d'**erreurs** et de **doublons** dépliables.

### Traitement des doublons

Un **doublon** est un enregistrement portant les mêmes **indicatif + bande +
mode** qu'un QSO déjà présent dans le journal, fait **à moins de deux minutes**
de celui-ci.

Les deux minutes comptent : un autre logiciel horodate avec sa propre horloge, et
peut marquer la FIN du contact là où OpsLog marque le début. À la minute exacte,
un journal exporté de l'un et importé ici revenait en double, chaque ligne à une
minute d'écart. C'est la fenêtre qu'utilise déjà l'enregistrement automatique par
UDP — une station travaillée deux fois sur une bande et un mode en moins de deux
minutes est un doublon pour n'importe quel règlement de concours.

Choisis leur sort :

| Mode | Effet |
|------|-------|
| **Ignorer les doublons** *(défaut)* | N'ajoute que les nouveaux QSO ; les existants ne sont pas touchés. Choix sûr. |
| **Mettre à jour les doublons** | Fusionne les champs non vides du fichier (statuts et dates QSL / LoTW / eQSL / QRZ, etc.) sur le QSO correspondant — les champs absents du fichier sont conservés. À utiliser pour se resynchroniser depuis Log4OM ou LoTW. |
| **Tout importer** | Insère chaque enregistrement, doublons compris. Pour fusionner volontairement deux logs qui se recouvrent. |

### Options d'enrichissement

- **Corriger pays et zones (cty.dat + ClubLog)** *(activé par défaut)* —
  recalcule Pays, DXCC et zones CQ/ITU depuis `cty.dat`, en écrasant le fichier.
  Corrige ce que les logiciels de contest exportent mal (par exemple RG2Y
  étiqueté Russie asiatique au lieu d'européenne). Les exceptions DXpédition
  datées de ClubLog s'appliquent par-dessus selon la date du QSO (TO2A en 2012 →
  Guyane française) dès que les données ClubLog sont téléchargées. Tout le reste
  de l'ADIF est conservé tel quel. *Astuce : combine avec **Mettre à jour les
  doublons** pour re-corriger des QSO déjà dans ton log.*
- **Remplir mes champs station depuis mon profil** *(désactivé par défaut)* —
  complète les champs `MY_*` vides (locator, radio, antenne, adresse, ville,
  état, comté, référence SOTA/POTA, puissance…) plus Opérateur et Indicatif
  propriétaire depuis le profil actif. Les valeurs existantes sont conservées.
  `STATION_CALLSIGN` est rempli lui aussi, mais **seulement là où
  l'enregistrement n'en porte aucun** — celui qui nomme déjà sa station le
  garde, donc un log multi-opérateur n'est pas réorienté. Elle applique
  **aussi** tes statuts de confirmation par défaut (QSL papier, LoTW, eQSL, Club
  Log, HRDLog, QRZ.com — envoyé et reçu) sur les QSO que le fichier laisse
  vides. À activer quand tu importes **ton propre** log ; à laisser coupé pour
  celui de quelqu'un d'autre.

- **Envoyer aux services externes** *(désactivé par défaut)* — envoie les
  contacts importés à tous les services que tu as configurés : QRZ, Club Log,
  HRDLog, eQSL, Cloudlog/Wavelog, HamQTH. **Jamais LoTW**, qui reste manuel
  depuis le gestionnaire de QSL. C'est la seule option ici qui sorte de la
  machine, d'où son état désactivé et la couleur de sa description.

  Une fois cochée, OpsLog montre ce qu'elle va coûter pour *ce* fichier : les
  services qui n'acceptent qu'**un contact par requête** sont nommés avec une
  durée approximative — plusieurs milliers de contacts, c'est une heure, pas une
  minute — et ceux qui envoient par lots sont listés à part. Ça tourne en
  arrière-plan et la progression va dans le journal.

### Déplacer des champs à l'import

Les logiciels de concours rangent l'échange là où leur propre module le garde.
Le contest IOTA de la RSGB, par exemple, exporte la référence d'île dans
`STATE` — importée telle quelle, elle devient un état américain et le diplôme
IOTA reste vide. Clique sur **« Le fichier met un champ au mauvais
endroit… »**, puis ajoute une ligne `STATE → IOTA` (autant de lignes que
nécessaire). La destination n'est remplie **que là où le fichier l'a laissée
vide**.

### Champs inconnus

Tout champ ADIF valide qu'OpsLog ne promeut pas en colonne est conservé dans un
magasin de **champs supplémentaires** propre au QSO — modifiable ensuite et
réexporté intact. Rien de valide n'est jeté.

### Une balise donnée deux fois

Quand un enregistrement porte deux fois la même balise et qu'une valeur est
l'autre en plus court, la plus précise est gardée. Swisslog écrit `GRIDSQUARE`
deux fois — le locator à 6 caractères, puis le même carré en 4 — et c'est celui à
6 caractères que tu obtiens. Les contacts importés avant ce correctif ont reçu le
locator à 4 caractères : réimporte le même fichier avec **Mettre à jour les
doublons** et les locators complets y sont réécrits.

## Moniteur ADIF

**Réglages → Moniteur ADIF** importe les contacts faits dans un autre programme —
fldigi, N1MM, VarAC — comme s'ils avaient été journalisés ici : même
enrichissement, même contrôle de doublon. Coche **Activer le moniteur ADIF**,
puis :

- **Ajouter un fichier ADIF…** — un fichier que ce programme complète au fil de
  l'eau. Un fichier ajouté démarre à sa fin actuelle : ce qu'il contient déjà
  n'est **pas** importé, seulement les contacts écrits ensuite.
- **Dossiers de dépôt** (**Ajouter un dossier…**) — tout fichier ADIF déposé
  dans le dossier est importé en entier, puis déplacé dans son dossier
  **Archive** (**Changer** en choisit un autre). Pour les logiciels qui écrivent
  un nouveau nom de fichier à chaque fois. Chaque dossier a sa propre case
  **Envoyer aux services externes (pas LoTW)**.

Un contact qui arrive sans fréquence prend celle de la radio — mais seulement
quand la radio est sur la bande que l'enregistrement indique. fldigi, par
exemple, n'écrit pas de fréquence quand il ne pilote pas la radio.

## ADIF POST

**Réglages → ADIF POST** envoie chaque QSO enregistré à des adresses web à toi —
la page d'un club, un serveur de diplôme, ton site — comme l'ADIF POST de
Log4OM, donc les réglages écrits pour Log4OM se reprennent tels quels.
**Ajouter** une connexion, puis remplis :

| Champ | |
|---|---|
| **Nom de la connexion** / **Activée** | son nom, et si elle sert |
| **URL cible** | l'adresse |
| **Méthode** | POST ou GET |
| **Paramètres** | des paires **Clé** / **Valeur** ; `<ADIF>` dans une valeur représente le QSO en ADIF |
| **Réponse attendue si OK** | le texte que le serveur répond quand il a pris le contact (`OK`) ; vide : toute réussite |

**Tester avec le dernier QSO** l'essaie. Un refus est journalisé et affiché dans
la barre de notifications, pour qu'un mot de passe erroné n'échoue pas en
silence toute la soirée.

## Export

- **Tout le journal**, les **lignes sélectionnées**, ou la **vue filtrée** (sans
  limite) — voir [QSO récents et filtres](Recent-QSOs-and-Filters-fr).
- Le mode **Standard** exporte les champs promus courants ; le mode **Tout**
  exporte en plus chaque champ supplémentaire ; **Choisir les champs…** ouvre un
  sélecteur qui sépare les champs ADIF 3.1.8 officiels (par catégorie) des
  balises OpsLog / non standard réellement présentes dans ton log, avec
  Tout/Aucun par groupe. Ta sélection est mémorisée.
- Export **Cabrillo** pour l'envoi d'un contest.

### Excel (.xlsx)

**Fichier → Exporter en Excel (.xlsx)…** écrit tout le journal ; clic droit dans
les QSO récents pour **Exporter la sélection en Excel** ou **Exporter la vue
filtrée en Excel (sans limite)**. Sur la page d'un diplôme, le bouton **Excel**
exporte les contacts de ce diplôme, avec la référence pour laquelle chacun
compte, sous les filtres de la page. Un tableur sert à lire — trier, imprimer une
liste pour un club — pas à déplacer un journal : l'ADIF reste le chemin entre
logiciels.

## Aller-retour sans perte

Les références de diplômes que tu attribues à la main sont enregistrées dans un
champ ADIF supplémentaire (`APP_OPSLOG_AWARDREFS`), donc exporter tout ton log
puis le réimporter ne perd pas tes attributions.

## Astuces

- Pour déplacer un lot de QSO d'un log à l'autre : exporter la sélection →
  importer dans l'autre profil.
- Tu resynchronises des statuts depuis un autre logiciel (Log4OM, LoTW, QRZ) ?
  Importe le fichier avec **Mettre à jour les doublons** — il fusionne les
  nouvelles confirmations sur tes QSO existants sans créer de copies.
- Utilise **Trouver les doublons** (Outils) après un import pour repérer les
  recouvrements.
