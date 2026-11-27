# Contest

> 🇬🇧 [Contest Logging](Contest-Logging)

**Onglet Contest.** Active-le depuis **Outils → Mode contest**, choisis un
contest et un échange, OpsLog s'occupe du reste.

## Configuration

- **Contest** — toute la liste ADIF `CONTEST_ID`, les plus courants en tête
  (**Les plus courants** / **Tous (ADIF)**), avec une case **Filtrer…** pour en
  trouver un par nom ou par code. Le **DX Marathon** y est aussi : il compte la
  période et n'écrit aucun `CONTEST_ID`.
- **Échange** — un **Numéro de série** (qui s'incrémente, **Prochain numéro**
  affiche le suivant) ou un **Échange fixe**. Choisir un autre contest remet le
  numéro à 1.
- **Fenêtre** — **Début (UTC)** / **Fin (UTC)**. Une fin vide veut dire ouvert ;
  la fenêtre décide des contacts qui entrent dans le journal du concours. Une fin
  avant le début est signalée au lieu d'afficher un journal vide.
- **Chiffres abrégés** — un interrupteur par chiffre : **0 en T** et **9 en N**
  (actifs par défaut), **1 en A** (inactif par défaut). Ils s'appliquent aux
  numéros envoyés par tes macros CW.
- **Ralentir pour le numéro** — le numéro part quelques **mots/min en moins** que
  la vitesse en cours (tu choisis combien), et la vitesse revient juste après.
- **Spotter chaque station au moment où elle est journalisée** — en **S&P**
  seulement ; le commentaire est le mode, puis le code du concours
  (`CW CQ-WPX-CW`).

Clique **Démarrer le contest**. Une fois lancé, la carte de réglages se replie et
le nom du contest reste dans l'en-tête.

## Pendant le trafic

- OpsLog remplit tout seul `CONTEST_ID` et les échanges **envoyé / reçu**
  (`STX` / `SRX`). Dans le bandeau de saisie, le QTH est remplacé par **Env**
  (lecture seule) et **Reçu** ; **Tab** va de l'indicatif directement à
  **Reçu**, **Maj+Tab** revient.
- Détection de **doublon** : un indicatif déjà contacté sur la même bande et la
  même famille de mode fait rougir le champ indicatif et affiche un badge
  **DUPE**.
- **RUN / S&P** — deux pastilles à côté des statistiques. **F1** (macro CW ou
  manipulateur vocal) passe en **RUN** ; éloigner le VFO de plus de 1 kHz de la
  fréquence de run te remet en **S&P**.
- **Spots travaillés en rouge** — dans le cluster DX, le spot d'une station déjà
  contactée dans ce concours sur cette bande, dans le mode en cours, s'écrit en
  rouge.
- Des **statistiques** à la place d'un score : cette heure, les 60 dernières
  minutes, la cadence sur les **10 derniers** et les **100 derniers** contacts,
  **Temps actif** / **Temps off** (un trou de plus de 30 minutes compte comme
  off), et le temps écoulé depuis le **Dernier QSO** et le dernier
  **Chgt de bande**.

## Le journal du concours

Pendant une session, l'onglet liste les contacts du concours — ceux qui portent
son identifiant dans sa fenêtre — du plus récent au plus ancien, avec l'échange
envoyé et reçu. Une station déjà contactée sur la même bande et la même famille
de mode est marquée **dupe**.

**Clique un contact pour le corriger** : l'éditeur de QSO s'ouvre sur son onglet
**Concours**, sur l'échange.

## Rien ne quitte la station pendant un concours

Un contact journalisé en mode contest n'est **pas envoyé** aux services externes
et **pas QSLé** au fil de l'eau : un numéro peut encore être faux, et personne ne
veut quarante e-mails QSL par heure. Envoie le log une fois le concours terminé —
sélectionne les contacts dans les QSO récents, clic droit,
**Envoyer aux services externes**. Les contacts du DX Marathon ne portent pas
d'identifiant de concours et partent comme d'habitude.

## Le volet concours et sa disposition

- Le panneau concours peut occuper un volet de la **vue principale**
  (**Concours**) : le journal reste à côté du reste de la station au lieu d'être
  sur son propre onglet.
- Une **disposition de la vue principale** peut être liée à **Contest** (avec
  **Suivre le mode de la radio, et les contests** coché) : elle s'affiche tant que
  le mode contest tourne et prime sur la disposition du mode ; celle du mode
  revient à l'arrêt du contest.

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
