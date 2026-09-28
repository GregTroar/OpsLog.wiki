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
segments phonie. Si le mode suit la fréquence, OpsLog te ramènerait sans cesse
en SSB à chaque tour de VFO — il y a une case à décocher pour ça dans
**Réglages → Plan de bande**. Voir [Pilotage CAT](CAT-Control-fr).
