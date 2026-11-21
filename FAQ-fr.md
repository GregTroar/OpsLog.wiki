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

## OpsLog peut-il utiliser plusieurs écrans ?

Non. OpsLog est une seule fenêtre : ses panneaux ne se détachent pas pour aller
sur un autre écran.
