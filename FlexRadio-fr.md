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

**Sans skimmer :** le mode *Pile-up* du décodeur CW décode le pile-up depuis
l'IQ de la radio et envoie ses reports au même bouton — voir
[Audio et manipulateurs](Audio-and-Keyers-fr) (*Décodeur CW*). L'offset se tape
à côté du bouton et se valide avec Entrée.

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

## Une radio ancienne : le trafic réduit

**Réglages → CAT → FlexRadio → Trafic réduit.** Décoché par défaut, et sur la
plupart des stations il doit le rester.

Rien de ce qu’OpsLog envoie à un Flex n’est périodique — il n’y a aucune boucle
de scrutation. Ce qu’OpsLog coûte à la radio, c’est presque uniquement ce à quoi
il **s’abonne**, et un seul de ces abonnements est continu : les mesures. Chaque
mesure demandée emprunte le flux VITA-49 que l’audio de SmartSDR utilise aussi,
et c’est pour cela que les demander toutes — un 6600 en annonce plus de cent —
a fait crépiter un 6300.

OpsLog ne demande déjà que les mesures qu’un cadran lit. Cocher ceci en demande
moins encore : celles qu’un opérateur regarde vraiment.

| Gardé | Abandonné |
|---|---|
| S-mètre, par slice | niveau micro et crête |
| puissance directe et réfléchie | compression |
| ROS | température du PA |
| toutes les mesures de l’ampli | tension d’alimentation |

Les barres abandonnées restent **vides** — dans la section Émission de la
console et dans l’en-tête. C’est le marché passé, pas un défaut.

L’amplificateur garde toutes ses mesures quel que soit le réglage. Un PA sans
puissance directe ni ROS se pilote en aveugle, et c’est la seule boîte ici que la
casse peut atteindre ; quelques paquets par seconde ne valent pas ça.

Le réglage est lu à l’établissement du lien : l’enregistrer reconnecte la radio.

### Mesurer avant de changer

Quel flux coûte le plus à *ta* station, aucun réglage ne peut le savoir : un flux
cluster complet et quatre slices, ce n’est pas la même radio qu’un cluster calme
et un seul récepteur. OpsLog écrit donc une ligne par minute dans le journal
tant qu’un Flex est connecté :

    cat: Flex: last minute - 3 commands out, 412 status lines in, 2437 meter
    datagrams in; 7 meters subscribed, 183 spots on the panadapter (full set)

Lis-la avant et après avoir coché la case. Si le grand nombre, ce sont les
**spots**, le soulagement est là et pas dans les mesures.

### Les spots : seulement les bandes que tu reçois

La même case s’en charge, et sur les stations qui ont signalé une radio qui rame
c’est la moitié qui compte.

Un flux cluster couvre toutes les bandes. Un panadapter en montre une. Un spot
porte une durée de vie de trente minutes. La radio se voyait donc demander de
tenir — et, puisqu’OpsLog s’abonne à sa liste de spots, de renvoyer — des
milliers de marqueurs qu’elle ne pouvait jamais dessiner : c’est pour ça
qu’activer les spots était ce qui faisait ramer une radio ancienne.

Cochée, un spot ne part que si la radio a un **récepteur** sur sa bande. Chaque
slice compte, donc un second panadapter sur une autre bande garde ses spots. Et
au changement de bande, les spots déjà entendus pour la nouvelle sont posés
immédiatement, depuis une mémoire du flux profonde d’une durée de vie de spot.

**Ce sur quoi tu atterris est le même dans les deux cas.** La radio tient une
durée de vie de spot par bande ; la mémoire qui la remplit tient la même
fenêtre, et chaque spot repart avec ce qui lui RESTE à vivre, donc rien ne
traîne à l’écran plus longtemps qu’il ne l’aurait fait. Ce que l’option coûte,
c’est que le remplissage arrive jusqu’à deux secondes après le changement de
bande et d’un seul coup, et que sur un flux de la taille du RBN le plafond de
sécurité de la mémoire peut tronquer ce que la radio aurait simplement gardé.
Un 6600, un 8400 ou un 8600 n’a aucune raison de prendre ça pour un problème
qu’il n’a pas.

Deux leviers restent les tiens, cochée ou non, pour la bande où tu *es* :
décoche les statuts inutiles dans *Couleurs des spots*, et raccourcis la durée
d’affichage.

## Les décodages WSJT-X sur le panadapter

Deux sortes de marqueurs peuvent être poussées sur la radio (Réglages → CAT →
FlexRadio) :

- Les **spots du cluster** d'OpsLog, qui expirent au bout de 30 minutes.
- Les **décodages WSJT-X** — chaque station FT8/FT4 que ton décodeur entend,
  depuis le flux UDP qu'OpsLog lit déjà, un marqueur par indicatif, dans sa
  propre couleur et avec une durée d'affichage que tu choisis. La bande montre
  alors qui est vraiment dessus plutôt que qui a été spotté par quelqu'un.
