# FlexRadio

> 🇬🇧 [FlexRadio](FlexRadio)

Quand le backend CAT est un **FlexRadio (SmartSDR)**, OpsLog affiche un panneau
de contrôle complet dans le style SmartSDR (comme volet de la vue principale ou
comme onglet FlexRadio). Il parle directement l'API TCP de la radio et diffuse
les mesures en direct en UDP (VITA-49).

## Les slices (multi-slice)

Un FlexRadio peut faire tourner plusieurs slices de réception (A/B/C/D…).
OpsLog montre **chaque slice utilisée** en rangée de boutons sous l'en-tête :

- Clique une slice pour en faire la slice **active** — la fréquence principale,
  le mode, le DSP et les clics sur les spots la suivent tous.
- Clique le badge **TX** d'une slice pour y déplacer l'émetteur.
- Le **split** n'est détecté que quand la slice d'émission et une slice de
  réception de la même bande forment un vrai split ; des slices indépendantes
  sur d'autres bandes ne sont pas montrées comme du split.

Tout ce que tu fais vise la slice **active**, si bien qu'une seconde slice qui
surveille une autre bande ne détourne jamais ta fréquence principale.

**Bande croisée (QO-100, satellites).** Quand la slice d’émission et une slice
d’une autre bande forment une **paire de transpondeur** — les deux fréquences
sont confrontées aux plans satellites — cette slice est lue comme la
**descendante** : le QSO est enregistré sur la montante et la slice écoutée
remplit la fréquence et la bande RX. Tout autre couple de bandes reste deux
récepteurs indépendants : le SO2R logue sur une bande comme avant.

## En-tête

Modèle et état RX/TX, plus les affichages compacts de **tension PA** et de
**température PA** (la température passe à l'ambre puis au rouge quand elle
monte).

## Émission

Puissance HF, puissance d'accord, **TUNE**, **MOX**, **SPLIT**, processeur de
parole (NOR / DX / DX+), VOX (+ niveau + délai), monitor (+ niveau), gain micro,
coupures basse/haute du **filtre d'émission**, et le sélecteur de **profil
micro**. En CW le panneau bascule sur les contrôles du manipulateur (vitesse /
tonalité / break-in / sidetone / filtre).

## Réception (slice active)

Antenne RX/TX, mode AGC et seuil, niveau audio, et les filtres de bruit et de
notch : **NB**, **WNB** (noise blanker large bande), **NR**, **ANF**, et **APF**
en CW — chacun avec son interrupteur et son niveau. Des largeurs de filtre
prédéfinies par mode.

## Amplificateur (PowerGenius XL)

Si un PowerGenius XL est détecté, ses **OPERATE / STANDBY**, son **mode de
ventilation** et ses **défauts** s'affichent dans une carte Amplificateur, avec
les mesures FWD / ID / TEMP de l'ampli en ligne. Voir
[Amplis et commutateurs](Amplifiers-and-Switches-fr).

## Mesures

Mesures UDP en direct sous les slices : **S-mètre** (points S, clic → remplit le
RST), **puissance directe** (W), **ROS**, niveau **micro** (−40…+10 dB, rouge =
surmodulation) et **compression**. Tension et température PA sont dans
l'en-tête.

## Antennes et puissance, par bande

Configure les **antennes RX/TX Flex par bande** (Réglages → FlexRadio), et un
niveau de puissance avec elles. OpsLog applique les **antennes au changement de
bande**, et la **puissance au changement de bande ou de mode** — laisse une case
de puissance vide et il ne touche pas à la puissance de cette bande.

## RIT et XIT

Le **RIT** décale ta fréquence de **réception** seule ; le **XIT** décale ta
fréquence d'**émission** seule. Molette, boutons plus/moins ou flèches pour
ajuster, avec Ctrl pour des pas de 100 Hz, et le décalage est mémorisé quand tu
l'éteins.

## Chasser le pile-up depuis le panadapter

Quand le skimmer CW écrit un report sur le panadapter — `599`, `5NN`, ce que ton
skimmer envoie — c'est là que le DX écoutait il y a une seconde. La **chasse au
RST** y déplace ta fréquence d'**émission** en un clic. Le récepteur ne bouge
jamais.

Le texte du marqueur est configurable, et on peut en donner plusieurs séparés
par des virgules ; ajoute le marqueur des reports anciens pour les chasser
aussi. Clic droit sur le marqueur pour le changer. Fonctionne sur un FlexRadio
et sur une radio TCI.

## Joindre la radio de loin : SmartLink

**Réglages → CAT → FlexRadio → Joindre la radio par SmartLink.** Pour une radio
qui n'est pas sur ce réseau : pas de VPN, pas de redirection de ports, rien à
ouvrir sur le routeur. C'est le mécanisme qu'utilise SmartSDR lui-même.

SmartLink **remplace l'adresse IP** au lieu de s'y ajouter. On demande au service
où est la radio et il rend un jeton ; tout ce qui suit — slices, spots, CWX,
mètres — c'est le même code sur le même protocole. Décoche-le pour revenir au
réseau local.

Deux façons de se connecter :

- **E-mail et mot de passe** directement dans le panneau. Le mot de passe part
  chez FlexRadio pour obtenir un jeton puis il est oublié — OpsLog ne garde que
  le jeton.
- **Ouvrir le navigateur…** si FlexRadio refuse la première. Connecte-toi sur
  leur page, puis copie **toute l'adresse** sur laquelle ton navigateur a fini
  et recolle-la. Leur page de connexion ne sait répondre qu'à elle-même : la
  réponse doit donc être rapportée à la main, une fois.

Puis choisis ta radio dans la liste — un compte avec trois Flex en montre trois.

Le panneau dit par quel chemin la radio a été joignée : **en direct**, quand son
routeur a redirigé les ports, ou **par le relais de FlexRadio** quand il n'a rien
redirigé. Les deux marchent ; le relais ajoute un peu de latence.

> **La connexion se renouvelle toute seule**, mais seulement depuis une
> connexion qui a demandé un jeton renouvelable. Si OpsLog était connecté avant
> la 0.51.0, déconnecte-toi et reconnecte-toi une fois — sinon la session meurt
> à l'expiration de l'ancien jeton et il ne reste que le navigateur. Le panneau
> indique aussi si le service est joignable **à cet instant**, ce que
> « connecté » n'a jamais dit.

## À travers un tunnel : le MTU réseau

**Réglages → CAT → FlexRadio → MTU réseau.** Laisse **vide sur un LAN**. À ne
renseigner que pour une radio joignée par un tunnel — Tailscale, WireGuard, un
VPN d'entreprise.

Le symptôme ne trompe pas quand on le connaît : **toutes les commandes marchent
et les mètres ne bougent jamais.** Un Flex dimensionne ses datagrammes VITA-49
de mètres et de panadapter pour un réseau local ; trop gros pour le tunnel, ils
sont jetés, tandis que la liaison de commande — petits paquets, TCP — passe
parfaitement.

**1200** convient à Tailscale. Vide veut dire LAN, et rien n'est dit à la radio.

Le même réglage vu de l'autre côté, avec les valeurs de chaque sorte de tunnel,
est dans [Station distante](Remote-Station-fr).

## Les décodages WSJT-X sur le panadapter

Deux sortes de marqueurs peuvent être poussées sur la radio (Réglages → CAT →
FlexRadio) :

- Les **spots du cluster** d'OpsLog, qui expirent au bout de 30 minutes.
- Les **décodages WSJT-X** — chaque station FT8/FT4 que ton décodeur entend,
  depuis le flux UDP qu'OpsLog lit déjà, un marqueur par indicatif, dans sa
  propre couleur et avec une durée d'affichage que tu choisis. La bande montre
  alors qui est vraiment dessus plutôt que qui a été spotté par quelqu'un.
