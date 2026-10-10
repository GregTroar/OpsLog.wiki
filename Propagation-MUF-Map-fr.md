# Propagation (carte MUF)

> 🇬🇧 [Propagation (MUF Map)](Propagation-MUF-Map)

Une carte mondiale de la **MUF** — la fréquence maximale utilisable —
construite depuis le réseau d'ionosondes, avec un verdict par bande sur le
trajet entre chez toi et n'importe quel point que tu cliques.

## Ce que sont ces chiffres, et ce qu'ils ne sont pas

La MUF est une **médiane** : la fréquence que le trajet supporte environ un jour
sur deux, pas une garantie pour aujourd'hui. C'est pour ça que la bande
qu'OpsLog *affiche* est la plus haute sous **85 %** de la MUF, et non la MUF
elle-même.

Et c'est l'**ionosphère seule**. Ni antenne, ni puissance, ni bruit. Un trajet
peut être ouvert en 10 m et rester impraticable avec un dipôle bas, parce que
5000 km exigent un angle de départ de quelques degrés.

Les **zones pâles** de la carte sont celles où aucune ionosonde n'a reporté à
proximité : la valeur y est extrapolée.

## La fenêtre sur un trajet

Deux couches la décident :

- la **couche F2** fixe le **haut** — la fréquence la plus haute qui revient au
  lieu de traverser ;
- l'**absorption de la couche D** fixe le **bas** — la fréquence la plus basse
  qui survive au voyage.

Un pourcentage est affiché là où le haut est réellement incertain. Sous la MUF,
une bande est jugée **ouverte**, **limite** ou **absorbée**, et ce verdict tient
compte de la bande *et* de la distance : un trajet court encaisse bien plus de
perte qu'un long, et une bande haute bien plus qu'une basse. Il suppose une
station ordinaire — cent watts et un fil. Survole une bande pour les chiffres.

L'affichage d'absorption est une comparaison, pas un seuil : *tant de dB
d'absorption couche D sur ce trajet, contre les dB qu'une station ordinaire
encaisse sur cette bande à cette distance*.

## La zone de silence

Quand une bande haute s'affiche en zone de silence, c'est une affirmation sur la
**géométrie, pas sur le contact**. La couche F2 porte la bande — elle la
renverrait pour une station plus lointaine — mais pas sous l'angle qu'exige un
trajet aussi court : le signal traverse la couche au lieu de revenir.

Les contacts courts sur les bandes hautes se font pourtant tous les jours : E
sporadique, diffusion latérale, et simplement parce que le FT8 entend bien en
dessous de ce qu'exige un contact en phonie. Rien de cela n'est modélisé ici,
donc rien n'en est affirmé.

## Voir aussi

- [Prédiction Voacap](Voacap-Prediction-fr) — l'autre moitié de la question. La
  carte répond *où la bande est ouverte* ; le graphe Voacap prend UN trajet et
  une station — ta puissance, tes antennes, ton bruit — et donne la bande
  contre l'heure, avec un SNR et un S-mètre.
- [Cartes et antennes](Maps-and-Antennas-fr) — la carte grand-cercle et le lobe
  d'antenne.
- [Cluster DX et spots](DX-Cluster-and-Spots-fr) — les ouvertures de bande
  détectées depuis de vrais reports, et non prédites.
