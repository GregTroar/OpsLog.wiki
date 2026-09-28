# Icom

> 🇬🇧 [Icom](Icom)

Quand le backend CAT est **Icom CI-V** (USB ou réseau), OpsLog affiche une
console complète dans le style RS-BA1 — le même panneau que tu sois en USB ou à
distance.

Pour la configuration, voir [Pilotage CAT](CAT-Control-fr) ; pour la liaison par
internet, voir
[Icom distant par internet](Remote-Icom-over-the-Internet-fr).

## Choisir son modèle

Choisis ton modèle dans la liste **Modèle de radio** de Réglages → CAT — elle
règle l'adresse CI-V et adapte la console à la radio (les pas d'atténuateur, par
exemple). Le modèle est aussi détecté automatiquement depuis l'identifiant CI-V
de la radio.

## La console

- **Double affichage VFO** (MAIN / SUB) : grande fréquence tabulaire, badge de
  mode, bande, et décalage RIT/ΔTX, avec une **rangée de boutons de mode**
  (SSB / CW / RTTY / PSK / AM / FM).
- **Scope spectral et waterfall** : ON/OFF, CTR/FIX, double-clic pour accorder,
  et **◀ ⊙ ▶** pour centrer le scope sur la fréquence courante (±50 kHz) et se
  déplacer.
- **Mesures en direct** toujours visibles : S-mètre (clic → remplit le RST),
  puissance en watts, ROS.
- **DSP de réception :** gain AF / HF, squelch, AGC, préampli, **atténuateur**
  (les pas suivent le modèle — 20 dB sur un IC-7300, 6/12/18 dB sur un IC-7610),
  filtre (FIL1/2/3), NB, NR, ANF, et — **en CW seulement** — l'**APF** (filtre de
  crête audio).
- **Bande passante / notch :** Twin PBT (intérieur / extérieur) et notch manuel
  avec sa position.
- **Émission :** puissance HF, MOX, TUNE, **split avec décalage automatique**
  (+5 kHz en SSB / +1 kHz en CW), monitor. **En modes phonie seulement** : gain
  micro, compresseur, VOX (+ gain + anti-VOX). Les contrôles qui ne s'appliquent
  pas au mode courant sont masqués.
- **Bandes et antenne :** boutons de bande en un geste, ANT1/ANT2.
- **Clarificateurs :** RIT et ΔTX, accord à la molette ou par ± (Ctrl + ← / →
  déplace le RIT d'un cran).

## Allumage / extinction

- **Réseau :** les boutons ON et OFF sont affichés — le serveur LAN de la radio
  répond même en veille, donc ON fonctionne.
- **USB :** les boutons sont **masqués**. En USB, l'interface CI-V n'est pas
  alimentée quand le poste est éteint, donc une commande d'allumage ne peut pas
  l'atteindre — allume la radio physiquement.

L'application ne réveille jamais la radio à la connexion (c'est manuel par
choix).

## Manipulation CW

La CW peut passer par le **keyer interne de la radio** en CI-V — sans matériel
supplémentaire, et cela fonctionne aussi sur la liaison distante. Voir
[Audio et manipulateurs](Audio-and-Keyers-fr).

## Notes par modèle

- **IC-7300 / IC-705 / IC-9100 :** un seul récepteur, atténuateur à un seul pas
  (20 dB) ; l'IC-9100 est USB seulement (pas de serveur LAN).
- **IC-7610 / IC-9700 :** double scope (main/sub) ; atténuateur à paliers ;
  serveur LAN pour le distant.
- Si le **scope est vide sur une radio à scope simple utilisée à une adresse
  CI-V non standard**, OpsLog détecte désormais le modèle depuis l'identifiant
  CI-V, pas depuis l'adresse configurée, et décode donc correctement les trames
  à scope simple.

## Registres de bande

Un bouton de bande rappelle **où tu étais la dernière fois sur cette bande, avec
son mode** — exactement comme la touche de bande de la radio. Réappuie sur la
même bande pour parcourir ses trois registres.
