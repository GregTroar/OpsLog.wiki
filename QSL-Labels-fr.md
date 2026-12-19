# Étiquettes QSL

> 🇬🇧 This page in English: **[QSL Labels](QSL-Labels)**

**Outils → Imprimer les étiquettes QSL.** Retrouver les cartes que tu dois, les
mettre en file, et imprimer les étiquettes quand il y en a assez pour que la
planche vaille le coup.

Le dessin des étiquettes est une autre page : **[Créateur de carte
QSL](QSL-Card-Designer-fr)** pour la carte, et le Créateur d'étiquettes
(**Outils → Créateur d'étiquettes**) pour les vignettes décrites ici.

---

## L'idée : une file, pas un bouton Imprimer

Répondre aux QSL n'est jamais une seule séance. Les cartes arrivent sur des
semaines, tu en traites une poignée à la fois, et les planches d'étiquettes se
vendent à la feuille — une feuille imprimée à moitié, c'est une demi-feuille à
la poubelle.

OpsLog n'imprime donc pas ce que tu as coché. Tu pousses des contacts dans une
**file d'impression**, et la file attend. Elle survit à la fermeture de la
fenêtre, à la fermeture d'OpsLog et à la nuit. C'est la pile de cartes sur ton
bureau, en logiciel.

L'écran suit le travail, de gauche à droite :

| | |
|---|---|
| **À gauche** | les contacts — chercher, cocher, pousser |
| **À droite** | la file — toutes les étiquettes qui sortiront de l'imprimante, dans l'ordre |

---

## 1. Trouver les cartes

Deux filtres, et c'est le second qui compte.

| QSL envoyée | QSL reçue | Ce que tu obtiens |
|---|---|---|
| **R** — demandée | tous | la liste de travail habituelle : quelqu'un a demandé une carte |
| **N** — non envoyée | **Y** — reçue | **les cartes que tu dois** : quelqu'un en a posté une et tu n'as pas répondu |
| tous | tous | tout, pour réimprimer quelque chose déjà envoyé |

> Un statut vide compte comme **N**. Un contact que personne n'a jamais touché
> ne porte aucun statut, et c'est la majorité d'un journal.

Le champ indicatif réduit à une station — une séance à elle seule, souvent.

### Cocher prend toute la station

Coche ZD9BV et tous ses contacts se cochent. Une carte porte les contacts que
tu as eus avec un opérateur ; choisir la station puis partir à la chasse de ses
quatre autres QSO est un travail que le logiciel ne devrait pas te demander.

Un contact déjà en file porte **un point devant son indicatif**.

---

## 2. Choisir ce qui mérite une ligne sur la carte

Le problème, c'est 348 QSO avec K3LR. Un journal de concours contient la même
station des dizaines de fois — même bande, même mode, un autre week-end — et
toutes les confirmer, c'est du papier, des timbres et un après-midi passé sur
des contacts qui n'apprennent rien.

Deux cases dans la barre, décochées par défaut :

| | |
|---|---|
| **Un par bande** | un contact par bande avec une station, quel que soit le nombre de fois |
| **Un par mode** | un contact par mode |
| **les deux** | un contact par bande *et* mode — 20 m CW une fois, 20 m BLU une fois |
| **aucune** | tout ce que tu as coché. Tu en as coché quatre, tu en voulais quatre. |

Quand plusieurs contacts se valent, **Garder le premier** ou **Garder le
dernier** tranche. Le premier par défaut : celui qui était nouveau.

> **La file compte.** Une station déjà en file sur 20 m ne gagne pas une
> deuxième étiquette 20 m parce que tu as coché un autre contact 20 m ce soir.
> La pile sur ton bureau est une seule pile, pas une par séance.

Une ligne sous la barre dit ce que la poussée a réellement fait — mis en file,
déjà en attente, écartés par les règles. Sans elle, un bouton qui prend quatre
contacts et en met un en file aurait l'air cassé.

---

## 3. La file

| | |
|---|---|
| **Direct — premier arrivé, premier sorti** | l'ordre dans lequel tu as ouvert les enveloppes |
| **Bureau — alphabétique** | trié sur l'indicatif inscrit sur la carte |

Ton choix est mémorisé : répondre au bureau, c'est ta façon de travailler, pas
une décision du soir.

> **L'alphabétique trie sur le MANAGER**, pas sur la station travaillée. Le
> bureau empile les cartes par l'indicatif écrit dessus : une carte ZD9 via un
> manager allemand se remet sous **G**. La classer sous Z serait propre à
> l'écran et fausse dans la caisse.

Survole une étiquette de la file pour faire apparaître la croix qui la retire.
L'icône corbeille vide la file — elle demande confirmation, parce qu'aucun
historique ne récupère une file et qu'elle peut représenter des semaines.

---

## 4. La lecture du champ « via »

C'est la partie qui décide de tout le reste, et c'est celle que personne ne peut
normaliser. L'ADIF ne définit rien du contenu de `QSL_VIA` : trente ans de
logiciels l'ont rempli avec ce que la station DX annonçait sur l'air.

OpsLog y cherche deux réponses : **à qui la carte est adressée**, et **par quel
chemin elle voyage**.

| Le champ dit | Manager | Acheminement |
|---|---|---|
| `N4GNR` | N4GNR | Direct *(déduit)* |
| `VIA BURO N4GNR` | N4GNR | Bureau |
| `DIRECT ONLY F4BPO` | F4BPO | Direct |
| `BURO` | — | Bureau |
| `via LoTW`, `OQRS` | — | Sans papier |
| `DIR VIA N4GNR, NO BURO` | N4GNR | Direct |
| `5US` | — | Direct |
| `Self Addressed Envelop + 3 US$…` | — | Direct |
| `see qrz` | — | Direct *(déduit)* |

Les règles derrière ce tableau, et la raison de chacune :

- **Rien de dit vaut direct.** Une carte mise au bureau alors qu'elle était
  attendue en direct n'arrive jamais ; une carte envoyée en direct qui aurait
  pu passer par le bureau coûte un timbre. Les deux erreurs ne coûtent pas
  pareil, donc la prudente gagne. Un acheminement déduit s'affiche *en italique
  et en gris* — la colonne ne doit jamais paraître plus sûre que le champ.
- **Direct bat bureau** quand les deux sont nommés, pour la même raison.
- **Avant de supposer, on interroge le QSO.** Quand le champ ne dit aucun
  acheminement, OpsLog regarde comment la carte de la station est arrivée
  (QSL reçue via), puis comment la tienne est déjà partie (QSL envoyée via) :
  `B` donne Bureau, `D` donne Direct. Ce n'est que si les deux sont vides que
  le direct est supposé. En orange normal, l'acheminement a été lu quelque
  part ; en gris italique, rien ne l'a dit.
- **Les services en ligne sont des étiquettes, pas l'acheminement.** LoTW,
  OQRS, Club Log ou eQSL cités dans le champ s'affichent en petites étiquettes
  à côté. Sans manager ni mot d'acheminement, eux seuls donnent *Sans papier*.
- **Tu as le dernier mot.** La *route par défaut* (Direct ou Bureau, au-dessus
  du tableau) sert quand rien n'est dit. Un clic sur un acheminement le passe
  de Direct à Bureau et inversement — sur toutes les lignes cochées si la
  ligne l'est — et l'affiche souligné ; un clic droit revient à ce que dit le
  champ. Le choix est gardé jusqu'à l'impression marquée envoyée, et ce n'est
  qu'alors qu'il est écrit dans QSL envoyée via.
- **Un refus n'est pas un acheminement.** « NO BURO » ne doit pas classer la
  carte dans la caisse que la station vient d'exclure.
- **Le premier indicatif est le manager.** `N4GNR (ex W1XYZ)` est une carte à
  N4GNR.
- **Une station n'est pas son propre manager.** `via W1AW` sur un contact W1AW
  ne nomme personne — tu as déjà cette adresse.
- **L'argent n'est pas un indicatif.** `5US`, ce sont cinq dollars pour le
  retour. Il a des lettres et un chiffre, il passait donc pour une station — et
  une carte est sortie adressée *Via 5US*. Ce qu'il dit, c'est « direct, et
  voilà l'affranchissement ».
- **`QRZ` ne veut pas dire « répondu en ligne ».** « see qrz » est un renvoi
  vers une adresse. Le lire comme électronique escamoterait une carte que tu
  voulais imprimer.
- **Un champ illisible le dit** et montre le texte brut en orange. Un mauvais
  manager, c'est une carte postée à un inconnu.

### Les colonnes qui en découlent

| Colonne | Ce qu'elle montre |
|---|---|
| **Via** | le manager, extrait — pas le champ brut. Survole pour le texte d'origine. |
| **Acheminement** | Direct, Bureau ou Sans papier. Gris italique = déduit, pas dit. |
| **Pays** | l'entité du **destinataire** — le pays de l'enveloppe, pas celui de la station |
| **QRZ** | ouvre la page du **destinataire**. Une carte directe a besoin de *son* adresse. |

---

## 5. Imprimer

Choisis un modèle, appuie sur **Imprimer**. OpsLog fabrique un PDF — une page
par étiquette, à la taille exacte de la planche — et l'ouvre dans ton lecteur,
d'où tu imprimes.

**Combien de contacts tiennent sur une étiquette** dépend du dessin : le nombre
de lignes de son tableau QSO. Une station qui en a plus que le tableau n'en
contient obtient une **deuxième étiquette** plutôt qu'une liste tronquée — la
carte doit montrer les contacts qu'elle confirme.

Le volet de droite dessine les soixante premières étiquettes pour vérifier la
mise en page. L'impression, elle, n'est jamais plafonnée.

---

## 6. Ce qui s'écrit dans ton journal, et quand

Rien, tant que tu ne l'as pas dit.

Le lot se termine par **une question** : *passer ces contacts en QSL envoyée et
les retirer de la file ?* Réponds oui et OpsLog écrit, pour chaque contact
imprimé :

| Champ | Valeur |
|---|---|
| `QSL_SENT` | `Y` |
| `QSL_SENT_DATE` | aujourd'hui |
| `QSL_SENT_VIA` | `B` pour bureau, `D` pour direct |

`QSL_SENT_VIA` est le code ADIF du *chemin emprunté*. Ce n'est **pas** le
manager : lui, c'est `QSL_VIA`, et il est déjà sur le contact.

> **Pourquoi à l'impression et pas à la mise en file.** Certains logiciels
> marquent le drapeau à l'entrée de la file. Un redémarrage plus tard, ton
> journal affirme « envoyée » pour des cartes encore dans un tiroir. La file
> est une intention ; l'étiquette imprimée est l'engagement.

Réponds **non** et rien ne bouge — ni le journal, ni la file. Le PDF s'est
ouvert dans un lecteur, l'imprimante peut encore refuser, manquer d'étiquettes
ou mâcher la planche : tu réimprimes.

Une ligne verte confirme ce qui a été écrit : *QSL envoyée le 20261025 — 12 par
bureau, 5 en direct.*

---

## 7. Écrire le texte de l'étiquette

Dans le Créateur d'étiquettes, un élément texte peut porter des variables :

| Variable | |
|---|---|
| `<CALL>` | la station travaillée |
| `<VIA>` | **le manager**, extrait du champ via — vide s'il n'y en a pas |
| `<VIARAW>` | le champ via tel quel, si tu y tiens |
| `<MYCALL>`, `<MYNAME>`, … | ta propre station, depuis le profil actif |

### Les crochets, et pourquoi ton ancien modèle en a besoin

Un mot qui n'existe que pour une variable doit disparaître avec elle. Écris :

```
To: <CALL>[ Via <VIA>]
```

La partie entre crochets saute en entier quand toutes les variables qu'elle
contient sont vides. Une station sans manager imprime **To: 4S7AB**, et non
*To: 4S7AB Via* avec un mot orphelin.

> Si un modèle créé avant cette règle imprime un « Via » tout seul, ouvre-le
> dans le Créateur d'étiquettes et mets les crochets. Rien ne le migre à ta
> place — c'est ton dessin, et tu as peut-être positionné des éléments autour.

---

## 8. Partager une étiquette avec un autre opérateur

Un dessin est lié au **rouleau** pour lequel il a été fait — sa taille et ses
marges non imprimables — et ce rouleau est une entrée à part, parce qu'un
rouleau porte plusieurs dessins. C'est pour ça qu'un dessin ne peut pas être
simplement copié : sur une autre machine, le rouleau qu'il désigne est un
autre, ou aucun.

Donc l'icône **Télécharger** sur un dessin du Créateur d'étiquettes écrit un
seul fichier `.oplabel` qui contient **les deux** : le dessin et le rouleau
qu'il lui faut, marges comprises — y compris tes propres corrections dessus.

Le bouton **Importer**, à côté de *Nouvelle QSO* / *Nouvelle adresse*, en
relit un, et cherche le rouleau avant de regarder le dessin :

1. un de tes rouleaux au **même nom** (c'est une référence : DK-11201 est
   DK-11201 sur tous les bureaux), sinon
2. un de **même géométrie**, pour qu'un rouleau nommé dans une autre langue
   soit reconnu au lieu d'être dupliqué, sinon
3. le rouleau est **créé** — et la ligne sous la barre d'outils te le dit.

Un import est toujours un **nouveau** dessin, jamais un écrasement : un
fichier arrive d'ailleurs, et tu ne peux pas savoir sur quoi il tomberait. Un
nom que tu utilises déjà reçoit un numéro.

> C'est comme ça que le catalogue grandit. Si tu as dessiné une étiquette pour
> une imprimante ou un rouleau qu'OpsLog ne fournit pas, exporte-la et
> envoie-la — elle pourra partir dans la version suivante pour tout le monde.

---

## Limites actuelles

- **Planches d'étiquettes (A4).** Pour une imprimante de bureau, coche
  *Planche de plusieurs étiquettes* dans l'éditeur de format et indique les
  colonnes et lignes (2 × 7 pour 14 étiquettes), la taille de la planche
  (210 × 297 pour l'A4), la distance des bords haut et gauche à la première
  étiquette, et les écarts entre étiquettes. *Taille d'étiquette depuis la
  planche* calcule la largeur et la hauteur à partir de ces valeurs. À
  l'impression, la case à côté de *Imprimer* dit sur quelle étiquette de la
  première planche commencer, pour ne pas gâcher une planche entamée. Imprime
  le PDF en **taille réelle (100 %)**, jamais « ajuster à la page », sinon les
  étiquettes glissent hors des cases.
- **Pas encore d'étiquettes adresse.** Le côté enveloppe — acheminement,
  récupération des adresses, étiquettes retour — n'est pas construit. Le badge
  QRZ est le dépannage.
- **Rien n'est téléversé.** Ici c'est du papier. LoTW, eQSL et les autres sont
  dans **[Gestion des QSL](QSL-Management-fr)**.

---

## Voir aussi

- **[Gestion des QSL](QSL-Management-fr)** — confirmations, envois et téléchargements
- **[Créateur de carte QSL](QSL-Card-Designer-fr)** — dessiner la carte elle-même
- **[QSO récents et filtres](Recent-QSOs-and-Filters-fr)** — retrouver des contacts
