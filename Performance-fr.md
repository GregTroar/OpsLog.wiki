# Si OpsLog est lent

> 🇬🇧 This page in English: **[If OpsLog feels slow](Performance)**

OpsLog dessine ce qu'on lui demande de dessiner, et les trois listes ci-dessous
font presque tout ce travail. Une station qui paraît lourde est presque toujours
une station qui garde des milliers de lignes que personne ne lira.

Rien ici n'est une réparation. Ce sont des réglages, et la bonne valeur est un
fait concernant **votre** machine — un vieux portable et un PC de contest ne
veulent pas les mêmes nombres.

## Les trois réglages, dans l'ordre où ils valent la peine

### 1. QSO récents — la case **Max**

En bas à droite de la liste des QSO récents, à côté de *Colonnes*. C'est le
nombre de QSO chargés dans la grille, **500** par défaut.

Mettez **100**.

La grille est la partie de la fenêtre qui est redessinée dès que quelque chose
bouge dans le journal — un QSO enregistré, une confirmation importée, un diplôme
recalculé. Cinq cents lignes de trente colonnes, c'est beaucoup de travail pour
une liste dont vous ne regardez que les dix premières. Rien n'est perdu : le
**filtre** cherche dans tout le journal quelle que soit cette valeur, et l'export
ADIF filtré aussi.

> L'avertissement « Limite atteinte — augmentez Max pour en voir plus » apparaît
> quand la liste est pleine et que le journal en contient davantage. C'est la
> case qui vous dit qu'elle fait son travail.

### 2. Le cluster DX — durée de vie et taille de la liste

**Réglages → DX Cluster**, deux réglages côte à côte :

| Réglage | Par défaut | À essayer |
|---|---|---|
| **Durée de vie d'un spot** | garder | **15 minutes** |
| **Spots gardés** | 1000 | **2500**, ou **500** si ça rame toujours |

Les deux décident la même chose par deux bouts : le premier qui expire retire le
spot. Un soir chargé, mille spots arrivent en deux minutes — une durée de vie
seule n'a donc jamais l'occasion de faire expirer quoi que ce soit. C'est pour ça
qu'il y en a deux.

Pourquoi ça compte plus que le nombre de lignes ne le laisse croire : **chaque
spot est confronté à votre journal** — travaillé ou non, cette bande, ce mode, ce
créneau, nouvelle entité, nouveau créneau Challenge — et à chacune de vos règles
d'alerte. Les spots que vous ne cliquerez jamais sont des spots que vous payez.

Quinze minutes, c'est aussi meilleur en **trafic** : un spot d'il y a quarante
minutes, c'est une station qui est partie.

### 3. Décodages FT — décodages gardés

**Réglages → DXHunter → « Décodages gardés dans le panneau »**, **2000** par
défaut.

Mettez **500**.

Tout ce qui a plus d'une demi-heure est déjà jeté : il s'agit donc de la
*hauteur* d'une demi-heure chargée, pas de perdre de l'historique. Un soir dense
avec deux ou trois décodeurs, le nombre dans cette case est le nombre de lignes
que le panneau met en page, dont il résout l'état et dont il calcule la distance
— toutes les quinze secondes, à chaque nouvelle période.

**Celui-là est honnête sur son cas :** la table des décodages dessine toutes les
lignes qu'elle garde, donc un grand nombre coûte vraiment cher *sur n'importe
quelle machine*. Voir [Ce qui est lourd, et c'est su](#ce-qui-est-lourd-et-cest-su).

## Ensuite, à peu près par ordre de gain

- **Fermez les volets que vous ne regardez pas.** La vue principale peut
  afficher jusqu'à dix panneaux, et chacun continue de travailler tant qu'il est
  à l'écran — une carte se redessine, un globe se repeint, une band map se
  remet en page. Deux ou trois volets font une fenêtre rapide ; dix, non.
- **Servez-vous des filtres du cluster.** Ils ne servent pas qu'à choisir ce que
  vous voyez : un spot filtré est une ligne qui n'est pas dessinée. Bandes,
  modes, continents et *Que ce que je chasse* coupent la même liste.
- **Sur la band map, les deux pastilles : _Masquer FTx_ et _Que ce que je
  chasse_.** Les segments numériques portent plus de spots que tout le reste de
  la bande réuni.
- **Coupez le cap d'antenne sur la carte** — *Réglages → Général → « Afficher le
  cap de l'antenne sur la carte principale »*. Le lobe est repeint à chaque
  mouvement de la carte ; sur un circuit graphique modeste, c'est ce qu'il y a
  de plus cher dessus.
- **La ligne grise** (le terminateur jour/nuit, dans le menu de chaque carte)
  est recalculée pendant qu'on déplace et qu'on zoome. Joli, et pas gratuit.
- **Un journal local bat un journal distant.** Avec les QSO dans un MySQL
  partagé à travers internet, les pauses viennent du *réseau*, pas de
  l'interface : enregistrer un QSO, ouvrir la page des diplômes et enrichir les
  spots attendent tous des allers-retours. Un fichier SQLite local répond en
  microsecondes. Voir [Profils et bases de données](Profiles-and-Databases-fr).
- **Réglages → Général** contient les aides optionnelles — Super Check Partial,
  le panneau PSK Reporter, la chasse POTA et SOTA. Chacune est utile et chacune
  coûte ; coupez celles dont vous ne vous servez pas.

## Ce qui est lourd, et c'est su

Dit franchement, parce qu'une page de wiki qui se contente de dire « baissez
tout » cache quelque chose.

**La table des décodages FT n'a pas de virtualisation des lignes.** Elle
construit dans la page chaque ligne qu'elle garde, contrairement à la grille des
QSO qui ne construit que les lignes visibles. À 2000 décodages, cela fait des
dizaines de milliers d'éléments remis en page à chaque période — c'est pourquoi
une machine très rapide rame quand même là, et pourquoi la valeur par défaut
mérite d'être baissée même quand rien d'autre ne le mérite.

Si vous tombez sur autre chose de lent, le fichier journal vaut la peine d'être
envoyé (**Aide → Envoyer le journal à F4BPO**, ou son chemin dans les réglages) :
un *démarrage* lent et une *fenêtre* lente n'ont rien à voir, et le journal les
sépare.

## À lire aussi

[QSO récents et filtres](Recent-QSOs-and-Filters-fr) ·
[Cluster DX et spots](DX-Cluster-and-Spots-fr) ·
[Modes numériques et GridTracker](Digital-Modes-and-GridTracker-fr) ·
[Profils et bases de données](Profiles-and-Databases-fr) ·
[Dépannage](Troubleshooting-fr)
