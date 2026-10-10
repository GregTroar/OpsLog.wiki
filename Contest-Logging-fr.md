# Contest

> 🇬🇧 [Contest Logging](Contest-Logging)

**Onglet Contest.** Choisis un contest et un échange, OpsLog s'occupe du reste.

## Configuration

- **Contest** — depuis la liste ADIF `CONTEST_ID` intégrée.
- **Échange** — un **numéro qui s'incrémente** ou un **échange fixe**.
- **Fenêtre** — heures de début et de fin ; les QSO en dehors sont signalés.

## Pendant le trafic

- OpsLog remplit tout seul `CONTEST_ID` et les **numéros envoyé / reçu**
  (`STX` / `SRX`).
- La détection de **doublon** signale un indicatif déjà travaillé dans le
  contest.
- Un **tableau de bord** en direct suit ta progression.

## Export

Exporte le log du contest en **Cabrillo** pour l'envoyer (QSO récents → export),
ou en ADIF. Voir [Import et export ADIF](Import-and-Export-ADIF-fr).

## Astuce

Utilise **Modifier un champ en masse** (clic droit dans les QSO récents) pour
corriger un champ de contest sur beaucoup de QSO d'un coup — par exemple poser
`CONTEST_ID` ou une chaîne d'échange sur un lot importé.

## Le plan de bande en contest

Un contest ne respecte pas le plan de bande : un week-end RTTY remplit les
segments phonie. C'est pour ça que « le mode suit la fréquence » est désactivé
par défaut : activé, OpsLog te ramènerait sans cesse en SSB à chaque tour de VFO.
Si tu l'as activé, décoche-le pour le week-end, dans
**Réglages → Plan de bande**. Voir [Pilotage CAT](CAT-Control-fr).

## Tes macros CW changent toutes seules

Chaque touche F porte un second message pour les concours, et c'est lui qui
part pendant que la session ci-dessus est **Active** : « CQ TEST » au lieu d'un
CQ tranquille, un numéro de série au lieu d'un nom et d'un QTH. Rien à ressaisir le
samedi matin, rien à remettre le dimanche soir. Une case concours vide garde le
message normal de la touche : seules les deux ou trois qui changent sont à
remplir. Voir [Audio et manipulateurs](Audio-and-Keyers-fr).
