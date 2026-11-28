# FAQ

> 🇬🇧 This page in English: **[FAQ](FAQ)**

## Mes QSO ne partent pas vers QRZ.com, Club Log, LoTW… (services externes)

Trois causes, dans l’ordre où les vérifier :

1. **L’envoi automatique n’est pas coché pour ce service.**
   **Préférences → Services externes →** onglet du service **→ Envoi
   automatique à chaque nouveau QSO.** Chaque service a sa propre case : la
   cocher pour QRZ.com ne fait rien pour Club Log.

2. **Le mode contest est activé.**
   Rien ne sort de la station pendant un contest : un log de contest s’envoie
   en une fois, vérifié et corrigé, pas QSO par QSO. Les QSO enregistrés en
   mode contest portent un `CONTEST_ID` et ne sont pas envoyés au fil de l’eau.
   Désactiver le mode contest en trafic normal ; pour envoyer un contest après
   coup, sélectionner ses QSO dans la liste → clic droit → **Envoyer aux services externes**.

3. **Confirmations met le statut « Envoyée » des nouveaux QSO à Y ou I.**
   **Préférences → Confirmations** donne à chaque nouveau QSO un statut QSL /
   eQSL / LoTW par défaut. **Envoyée = Y** veut dire « déjà envoyée » et **I**
   « ignorer » : dans les deux cas le service n’a rien à faire. Laisser
   **Envoyée** vide (ou **N**) pour les services vers lesquels on envoie.

Toujours rien ? Chaque tentative d’envoi est écrite dans le journal d’OpsLog
avec la réponse du service — **Aide → Envoyer le journal à F4BPO**.

Voir aussi [Gestion des QSL](QSL-Management-fr).

## Exporter une partie du log seulement (ADIF)

**Fichier → Exporter ADIF** exporte tout le journal. Pour n'en sortir qu'une
partie (une période, une bande, un indicatif, un contest…), passer par la liste
des **QSO récents** :

1. Ouvrir le **Filtre QSO** au-dessus de la liste et poser ses conditions
   (champ, opérateur, valeur ; plusieurs conditions en ET / OU).
2. Clic droit dans la liste → **Exporter** :
   - **Exporter la vue filtrée en ADIF (sans limite)** : tous les QSO du
     filtre, même ceux que la liste n'affiche pas ;
   - ou **Ctrl+A** pour tout sélectionner, puis clic droit →
     **Exporter la sélection en ADIF**.

Les variantes « avec les champs OpsLog » ajoutent les références de diplômes ;
Cabrillo et Excel sont dans le même menu.

## La radio passe en émission en FT8 mais ne sort aucune puissance (Yaesu FTX-1…)

Passe en 0.51.55 ou plus récente : OpsLog commute désormais un Yaesu avec `TX1`
pour les modes numériques, comme WSJT-X. Les versions précédentes envoyaient
`MX1` (MOX), qui sur un FTX-1 ouvre le micro. Sur une version plus ancienne,
règle les deux PTT :

1. **Réglages → Audio → Messages du manipulateur vocal → Méthode PTT** :
   **CAT**, case **L'audio du keyer arrive sur l'entrée DATA / USB** décochée.
2. **Réglages → Modes numériques → PTT** : **Comme le manipulateur vocal**.

Voir [Yaesu](Yaesu-fr) (*FT8 / modes numériques : émission sans audio*) et
[Audio et manipulateurs](Audio-and-Keyers-fr) (*Quel PTT pour les modes numériques*).

## Plus d'audio en FT8 / RTTY depuis une mise à jour, ça marche en VOX (Kenwood TS-890…)

Depuis la 0.51.52, OpsLog commute un Kenwood avec `TX1` (DATA SEND) pour les
modes numériques, quel que soit le PTT du manipulateur vocal. Les versions
précédentes pouvaient envoyer `TX0` (SEND), la commande du micro. `TX1` prend
son audio sur l'entrée choisie dans le menu de la radio pour les
**communications de données** : règle cette entrée sur **USB** (sur un TS-890 :
*Audio Input Line Selection for Data Communication* → USB).

Voir [Audio et manipulateurs](Audio-and-Keyers-fr) (*Quel PTT pour les modes numériques*).

## OpsLog peut-il utiliser plusieurs écrans ?

Non. OpsLog est une seule fenêtre : ses panneaux ne se détachent pas pour aller
sur un autre écran.

## QO-100 : sur quelle bande un contact est-il enregistré ?

**13 cm, la montée** — pas 3 cm, où on l'entend. C'est la convention ADIF :
`FREQ` est là où on émet, `FREQ_RX` là où on écoute, et la bande suit `FREQ`.
C'est ce qu'attendent LoTW et les logs QO-100, et c'est pourquoi une entité
QO-100 déjà contactée ne doit pas ressortir en nouvelle bande.

Deux façons de configurer la station. Au choix.

**Le panneau satellites.** QO-100 figure dans la liste des satellites d'OpsLog
avec ses deux transpondeurs — le linéaire à bande étroite et le DATV à large
bande. Le contact est enregistré avec `SAT_NAME`, la montée comme fréquence et
la descente comme fréquence de réception, sans aucun offset à saisir.

**Les deux offsets de transverter.** **Réglages → CAT → Décalage transverter**,
puis *Offset TX* et *Offset RX*. Un offset unique convient à un transverter qui
émet et reçoit sur la même bande ; QO-100 est le cas où les deux diffèrent, d'où
un champ RX distinct. Le laisser à **0** signifie *comme l'offset TX*, ce qui
sur QO-100 enregistre le contact en 13 cm des deux côtés.

Dans les deux cas le poste affiche 2400,xxx MHz en émission et 10489,xxx MHz en
réception, et les contrôles « déjà contacté » — fenêtre des décodages
numériques, file d'attente, bandmap — jugent tous le contact sur 13 cm.

## FlexRadio : pas de mètres en se connectant par l'IP publique de la radio

La radio est trouvée, le CAT marche, mais la barre des mètres reste sur
*No meters yet — waiting for the radio's UDP stream…*. En **SmartLink**, tout
fonctionne.

**Pourquoi.** Les mètres ne passent pas par la liaison TCP : la radio les
envoie en UDP vers un port qu'OpsLog lui indique d'avance. Depuis un hôtel, un
camping ou un partage 4G, le routeur devant ton PC réécrit ce port. OpsLog
demande à un serveur STUN quel port public il a obtenu et c'est celui-là qu'il
donne à la radio, ce qui suffit derrière la plupart des routeurs. Certains
réseaux sont pourtant en **NAT symétrique** : ils tirent un nouveau port au
hasard pour chaque destination, et le flux de la radio arrive sur un port où
personne n'écoute. Rien côté PC ni côté station ne peut y remédier ; le log
d'OpsLog écrit alors *symmetric NAT* en toutes lettres. SmartLink fonctionne
parce que la radio répond là d'où vient le paquet au lieu d'un port annoncé
d'avance.

**Que faire, dans l'ordre :**

1. **Passer par SmartLink** depuis ce genre de réseau.
2. **Ou un VPN vers la station** (WireGuard sur le routeur, Tailscale…) : on se
   connecte à l'adresse locale de la radio comme à la maison, avec
   **Réglages → CAT → FlexRadio → MTU réseau** à **1200**. Plus aucun NAT entre
   les deux, et les redirections de ports vers la radio peuvent être fermées.

Côté station, un pfSense/OPNsense devant la radio a aussi besoin d'une règle
NAT sortante en *port statique* pour l'UDP 4991 de la radio, sinon le flux part
d'un port réécrit.
