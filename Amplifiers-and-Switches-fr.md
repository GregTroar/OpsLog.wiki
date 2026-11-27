# Amplis et commutateurs

> 🇬🇧 [Amplifiers and Switches](Amplifiers-and-Switches)

## Les amplificateurs

Réglages → **Amplificateur** est une **liste** : configure plusieurs amplis
(deux SPE en parallèle, par exemple), chacun avec son nom et sa connexion.
Marques :

- **SPE Expert** (1.3K / 1.5K / 2K) — série USB ou pont RS232-Ethernet.
  OPERATE/STANDBY, ON/OFF, niveau de puissance bas/moyen/haut, état en direct.
  Allumer et éteindre l'amplificateur passe par les lignes de télécommande, donc
  cela demande la connexion **USB (ou RS-232)**, pas un pont réseau — le bouton
  ON fonctionne même quand l'ampli est éteint et n'annonce rien.

  L'ancien **Expert 1K-FA** est dans la même liste, à 9600 bauds. Il parle un
  autre dialecte et reste **expérimental** : sa prise en charge est écrite
  d'après le document de protocole de SPE, donc un retour d'un possesseur est
  bienvenu.
- **ACOM** (500S / 600S / 700S / 1200S / 2020S) — série ou pont.
  OPERATE/STANDBY/OFF, puissance / ROS / température PA / bande / ventilation en
  direct. L'allumage, lui, dépend entièrement du **câble** : les entrées de
  mise sous tension de l'ampli sont les **broches 6 et 8** de sa prise RS-232
  (son manuel, table 2-2), et les broches 4 et 7 n'y sont pas connectées — donc
  les broches que le PC pilote vraiment, DTR sur 4 et RTS sur 7, ne font face à
  rien. Un câble droit ordinaire transporte parfaitement la télémétrie, OPERATE,
  STANDBY et OFF, et **ne peut pas** allumer l'ampli. Il faut un câble avec deux
  fils en plus, **4 vers 6 et 7 vers 8**, ce que fournissent le câble de
  télécommande ACOM et l'eBox. (Un câble null-modem n'est pas la réponse :
  croiser 2 et 3 casse la télémétrie.) OpsLog le dit désormais au lieu
  d'annoncer un appui sans effet. Le **600S** est encore différent : sa mise
  sous tension à distance est sur la broche 11 de la prise HD-15 CAT/AUX, pas
  sur le RS-232.
- **PowerGenius XL** (4O3A) — TCP direct. Operate/Standby, affichage des
  défauts, et un sélecteur de **mode de ventilation** (Standard / Contest /
  Broadcast).
- **Elecraft KPA** (KPA500 / KPA1500) — série, ou le réseau sur un KPA1500.
  Operate/Standby, alimentation principale marche/arrêt, puissance / ROS /
  tension / courant / température, l'état d'accord du coupleur et le code de
  défaut en clair. La bande peut lui être envoyée (`^BN`), donc pas de second
  port COM à prévoir.
- **OM Power** (OM1700A+ … OM4001C) — son Lantronix XPort (port 10001).
  Operate/Standby, marche/arrêt avec les décomptes de chauffage et de
  refroidissement, toutes les mesures, son commutateur d'antennes et les
  alertes.

  **Le réseau, et rien d'autre.** Le DB9 de l'amplificateur ressemble à une
  prise de commande et n'en est pas une : il recopie la prise transceiver
  d'à côté pour qu'un logiciel de trafic atteigne encore la radio, et
  l'amplificateur n'y dit jamais un mot — mesuré sur un OM4000A, où aucune
  vitesse et aucun câble n'ont produit le moindre octet. OpsLog a proposé une
  connexion USB pendant une version ; elle est retirée.

  **OM4000A / OM2500A : le réseau est dans la commande déportée, pas dans
  l'amplificateur.** Ces deux-là se pilotent par leur boîtier déporté
  (OM-4000AREM / OM-2500AREM), et c'est ce boîtier qui porte le Lantronix
  XPort — OpsLog se connecte donc à l'adresse de la COMMANDE DÉPORTÉE sur
  le port 10001, l'amplificateur étant au bout de son câble. Le RJ45 de
  l'amplificateur lui-même est la liaison vers ce boîtier et porte des
  tensions qui détruiront une carte réseau : jamais dans un switch ni dans
  un PC.
- **RF-KIT RF2K-S** — par son **API REST** (firmware 2.x), en HTTP simple sur
  le port **8080** : marque *RF-KIT*, avec l'adresse IP de l'ampli.
  OPERATE/STANDBY, les mesures (puissance directe et réfléchie, ROS,
  température, tension, courant), les antennes **1 à 4** sélectionnables, et
  le **reset d'erreur**. L'antenne externe est affichée, pas sélectionnée. Il
  n'y a **pas de marche/arrêt** : l'API n'en a pas. Le suivi de bande est une
  autre affaire — il reste sur la ligne RadioInfo *Ampli RF2K-S* des réglages
  UDP, voir [Connexions](Connections-fr).

Où apparaissent les contrôles :

- Une **carte d'amplificateur** dans le panneau FlexRadio et dans **Station
  Control** : OPERATE/STANDBY, ON/OFF, niveau de puissance, barre de puissance
  de sortie et mesures en direct FWD / courant drain / température. Plusieurs
  amplis → une carte chacun.
- Une **pastille d'état par ampli** dans la barre du bas : vert ON AIR =
  OPERATE, orange = STANDBY, rouge = hors ligne. Cliquer dessus bascule
  OPERATE/STANDBY.
- Un **widget ancré** (icône flamme, à côté des manipulateurs) : Operate,
  allumage ON/OFF, le niveau de puissance SPE et les watts / ROS / température en
  direct, dans le format en colonne étroite du widget Tuner Genius. Avec
  plusieurs amplificateurs configurés, une liste sur l'icône choisit celui qui
  est affiché — ou **Tous**.

### Deux amplificateurs sur un combiner

Coche ceux qui **partagent un combiner**, et ON, OFF et OPERATE agissent sur
tous à la fois. C'est bien l'intérêt : un ampli resté en STANDBY alimenterait
une seule entrée du combiner. Un amplificateur non coché garde ses propres
boutons, et chaque amplificateur garde ses mesures dans les deux cas.

### Joindre un PowerGenius XL à distance

Le champ **mot de passe** ne concerne que le PowerGenius XL, et seulement depuis
l'extérieur du réseau local : l'amplificateur annonce alors `AUTH` et refuse
chaque commande avec *Unauthorized* tant qu'on ne s'est pas identifié.
Laisse-le vide sur le LAN.

### Suivi de bande (ampli sur un second port COM)

Un ACOM ou un SPE qui interroge normalement la radio pour connaître sa fréquence
peut suivre OpsLog à la place : OpsLog répond aux interrogations de l'ampli **en
se faisant passer pour une radio Kenwood** sur un second port COM
(Réglages → Amplificateur → port de fréquence). Utile quand le port CAT de la
vraie radio est déjà pris par OpsLog lui-même.

Règle l'amplificateur sur le **jeu de commandes Kenwood** (le jeu 5 sur un
ACOM) à la même vitesse, et mets-le en **OPERATE** — en veille il acquitte mais
ne change pas de bande.

- Un amplificateur qui **interroge** (ACOM) n'a besoin de rien de plus.
- Un amplificateur qui se contente d'**écouter** la liaison CAT de la radio
  n'entend rien tant que tu n'as pas aussi activé l'envoi spontané.

Un **Elecraft KPA** prend au contraire le numéro de bande **sur la liaison déjà
ouverte**, sans aucun second port série. Désactive cela si l'amplificateur est
câblé directement à la radio et prend sa bande de là.

### Allumer un amplificateur à travers un pont réseau

L'allumage actionne l'entrée de télécommande de l'amplificateur. Sur un pont
série-réseau, OpsLog coupe puis rétablit la connexion, ce qui fait descendre puis
remonter les lignes RTS/DTR du pont — donc cela marche si le pont pilote ces
lignes depuis la connexion TCP, comme `ser2net` le fait par défaut. Le journal
dit si l'amplificateur a répondu.

## Mise en veille — l’ampli se couche tout seul

Un ampli laissé en OPERATE toute la soirée chauffe pour rien, et la seule chose
que personne ne pense à faire, c’est de le coucher avant de passer à table. Règle
des **minutes** sur un ampli dont l’OPERATE/STANDBY fonctionne et OpsLog s’en
charge : pas d’émission pendant ce temps-là et il passe en STANDBY ; la
prochaine émission le ramène. 0 désactive.

La carte affiche le décompte, rouge et clignotant sous une minute.

Les règles qui rendent ça sûr, apprises sur un PowerGenius et valables pour
toutes les familles :

- **Un appui sur OPERATE est une activité**, d’où qu’il vienne — face avant,
  logiciel du fabricant, OpsLog. L’horloge repart.
- **Un ampli que l’opérateur a couché lui-même n’est jamais réveillé.** OpsLog se
  souvient que c’est LUI qui l’a couché, et ce souvenir survit maintenant à la
  fermeture et à la réouverture du programme.
- **Occupé n’est pas inactif.** Coupleur en accord, auto-test, tube qui chauffe :
  l’horloge repart et l’ampli reste en service.
- **Un état illisible laisse l’ampli EN SERVICE.** Jamais couché sur une
  supposition.
- **Deux sur un coupleur bougent ensemble.** Une moitié de coupleur en veille,
  c’est une voie en bypass à côté d’une voie vivante, et la prochaine émission
  part dedans. Les amplis liés dans les réglages descendent et remontent comme
  un seul.

Le retour a deux chemins, et les deux sont nécessaires. Le **PTT** est surveillé
cinq fois par seconde, donc une pioche, un pédale ou une macro CW le réveille
avant la porteuse plutôt qu’après. Et un OPERATE que l’ampli ne prend pas est
**répété** — plusieurs familles répondent sans accusé de réception, donc une
commande perdue était définitive.
## Tuner Genius XL (4O3A)

Réglages → Tuner Genius (IP seulement ; port fixé à 9010). **ROS et puissance
directe** en direct avec maintien de crête, **Accord / Bypass /
Operate-Standby**, et les deux canaux A/B (source, fréquence, antenne) affichés
et sélectionnables au clic. Disponible en widget ancré, en carte dans le panneau
FlexRadio et en carte dans Station Control. TCP direct — utilise l'une des
connexions du boîtier.

## Commutateur d'antennes Antenna Genius (4O3A)

En TCP / GSCP — un widget ancré de **commutation d'antennes A/B** :

- Une ligne par antenne configurée, avec un bouton **Port A** et un bouton
  **Port B**.
- Les couleurs : vert = sélectionnée sur le port A, bleu = sélectionnée sur le
  port B, rouge (pulsant) = ce port est en émission. Cliquer un port sélectionné
  le désélectionne (→ Aucune).
- **Filtre de bande** (icône entonnoir) : n'affiche que les antennes configurées
  pour la bande courante. Les antennes dont le masque de bande est inconnu sont
  toujours affichées.

Configure l'hôte et le mot de passe dans Réglages → Antenna Genius.

---

## qro.cz Easy Controller (commutateur 6 vers 2)

Six antennes, deux radios, par le réseau — **Réglages → Commutateur d'antennes**,
avec *qro.cz* dans la liste des marques. Donne l'adresse du contrôleur ; le port
est **59** sur les exemplaires vus jusqu'ici. Pas de mot de passe : le
contrôleur n'en demande aucun.

Nomme les six antennes et le widget affiche les noms au lieu des numéros.

Le widget est celui de l'Antenna Genius, et la règle du commutateur s'y lit :
**un 6 vers 2 ne peut pas mettre une antenne sur les deux radios**, et le
contrôleur refuse sans rien dire — la trame revient inchangée. OpsLog fait
remonter ce refus jusqu'au widget, pour qu'un bouton qui ne prend pas dise
pourquoi plutôt que de ne rien faire.

Les marques ne sont **pas exclusives** : une station peut avoir un Antenna
Genius et un qro.cz en même temps, chacun avec sa case d'activation. La liste
choisit celui que tu regardes, pas celui que tu possèdes.

> Le protocole n'est pas publié par qro.cz ; celui d'OpsLog a été relevé sur
> l'interface web du contrôleur. Si une révision de firmware le change, le
> symptôme sera un widget qui lit le commutateur sans pouvoir le commander.

---

## Cartes de relais (Station Control)

Des cartes de relais pour commuter antennes et accessoires, avec des boutons
nommés dans Station Control :

- **WebSwitch 1216H** (5 relais, LAN) et **KMTronic** 8 relais WEB (LAN, avec
  authentification HTTP en option).
- **Dingtian IOT relay** (2 à 32 relais, LAN ou WiFi), piloté par son CGI HTTP.
  Donne son adresse IP et choisis le nombre de relais ; les champs **mot de passe
  relais** et **identifiant de session** ne sont nécessaires que si tu les as
  activés sur la page web de la carte — une carte d'usine n'a besoin ni de l'un
  ni de l'autre.
- **Devantech ETH002 / ETH484 / ETH008 / ETH8020** (2, 4, 8 ou 20 relais,
  LAN), par leur protocole TCP sur le port **17494** (écris `ip:port` dans Hôte
  pour une carte déplacée ailleurs). Choisis le nombre de voies selon le
  modèle. Le **mot de passe** n'est utile que si tu as mis un mot de passe TCP
  sur la carte. Elle relit l'état de ses relais : les boutons suivent la carte.
  OpsLog se connecte à chaque commande au lieu de garder la carte, qui accepte
  peu de clients à la fois — sa propre page web et son appli téléphone
  continuent de marcher.
- **KMTronic USB** (1, 2, 4 ou 8 relais) — la cousine série de la carte WEB
  ci-dessus, sur un port COM à 9600 bauds. **Elle relit l'état de ses relais**,
  ce qu'aucune autre carte USB d'ici ne fait : les boutons suivent la carte même
  si elle a été commandée ailleurs, au lieu d'afficher ce qu'OpsLog a envoyé en
  dernier. Choisis le port COM et le nombre de voies — ce nombre est confronté à
  ce que la carte répond, donc une erreur est signalée au lieu d'être crue.
- **Denkovi** USB (4/8 relais, FT245). Piloté en **FTDI bit-bang, pas par le
  port COM** — tu choisis donc le *numéro de série* de la carte (`DAE0006K`, par
  exemple), pas un port, et le **driver FTDI D2XX** doit être installé. Elle
  affichera quand même un port COM ; ce port n'est pas la voie d'entrée.
- Les cartes USB-série génériques **CH340 / LCUS**, au protocole de commandes
  `A0`. Si la tienne ne commute pas, envoie le modèle et son jeu de commandes.
- **Relais USB (commandes libres)** — n'importe quelle carte USB-série, ses
  trames saisies à la main. Voir plus bas.
- **Relais HTTP (fait maison / générique)** — voir plus bas.

### Un relais qui se relâche tout seul

Certaines choses se câblent sur un **bouton** et non sur un interrupteur : un
bouton de mise sous tension déporté, le reset d'un amplificateur, un préréglage
de boîtier de rotor, le contact PTT d'un appareil qui passe en émission sur une
fermeture. Un relais à accrochage sur l'un de ceux-là doit être rouvert à la
main, et l'oublier, c'est un amplificateur qui passe la soirée reset enfoncé.

Donne à ce relais une **durée en millisecondes**, à côté de son nom dans
l'éditeur d'appareil. L'appuyer ferme le contact et OpsLog le rouvre ce
temps-là après — 200 ms pour une impulsion de bouton, 3000 pour ce qui demande
d'être maintenu. 0, la valeur par défaut, c'est un relais ordinaire qui reste
où tu l'as mis.

La minuterie tourne dans OpsLog et non dans la fenêtre : fermer le panneau,
changer d'onglet ou laisser l'écran s'endormir ne peut pas laisser le contact
fermé. Réappuyer sur le même relais relance le décompte au lieu de couper
l'impulsion en deux.

### Joindre une carte depuis l'extérieur de la maison

Pour une carte du LAN, l'**hôte** est simplement son IP. Pour la joindre
d'ailleurs, mets-y plutôt une **URL complète** — `https://relais.tondomaine.com`
— pointant vers un reverse proxy (Nginx Proxy Manager ou similaire) qui expose le
port HTTP de la carte.

Cela change ce à quoi sert l'option **« accepter un certificat non
vérifiable »** :

- Une carte sur ton propre réseau signe elle-même son certificat, que rien ne
  peut vérifier — l'option doit donc être **activée** pour que ça fonctionne du
  tout.
- Une carte atteinte par internet à travers un proxy a un **vrai** certificat, et
  le vérifier est exactement ce qui protège la liaison. Laisse l'option
  **désactivée** là.

### Relais USB (commandes libres)

Pour toute carte sur un port COM dont tu connais les trames. Les cartes 8 canaux
sans marque à quelques euros répondent à ce que leur firmware a reçu ce jour-là,
et aucune ne s'accorde avec une autre — plutôt qu'un pilote par achat, tu donnes
les octets à OpsLog. Choisis le port COM, le débit (9600 sur la quasi-totalité) et
le nombre de voies, puis saisis la trame ON et OFF de chaque relais.

| Relais | Commande ON | Commande OFF |
|---|---|---|
| 1 | `0A01` | `0A00` |
| 2 | `0A02` | `0A00` |
| 3 | `0A04` | `0A00` |
| 4 | `0A08` | `0A00` |

**Hexa ou texte.** `0A01`, `0a 01`, `0x0A,0x01` et `A0 01 01 A2` sont tous lus
comme des octets — espaces, virgules, deux-points et `0x` sont ignorés. Ce qui
n'est pas de l'hexa pur part en texte, avec `\r`, `\n`, `\t` et `\xNN` reconnus :
`ON1\r`. Pour envoyer un texte qui ressemble à de l'hexa, mets-le entre
guillemets : `"ABBA"`.

**Une seule trame porte souvent toute la carte.** Dans le tableau ci-dessus le
deuxième octet est un masque de bits : `0A00` veut dire « tous les relais
ouverts » et sert donc de commande OFF à tous. C'est la bonne réponse pour un
commutateur d'antennes, où une seule voie est active à la fois.

Rien n'est relu, comme sur toutes les cartes de ce genre : le panneau montre ce
qui a été envoyé, et le bouton **Tester** vérifie seulement que le port COM
s'ouvre.

### Relais HTTP (fait maison / générique)

Pour tout boîtier qui commute sur une simple requête HTTP GET : un ESP8266 avec
une page web, un Shelly, un Sonoff sous firmware tiers, une carte qro.cz, un
commutateur maison. Choisis le nombre de relais, nomme-les, et donne les
adresses.

Il n'y a **pas de champ hôte et pas de test de connexion**. Ce type d'appareil
n'a pas d'adresse propre — chaque relais porte sa propre URL complète, et ils
n'ont même pas besoin d'être sur le même boîtier. Rien n'est relu non plus :
OpsLog se souvient de ce qu'il a commandé, donc après un redémarrage chaque
relais géré est recommandé une fois.

**Deux façons de donner les adresses**, et tu peux les mélanger.

**A — une URL par relais.** La raison d'être de ce type : un commutateur fait
main a souvent des adresses qui n'ont rien en commun entre les voies.

| Relais | URL ON | URL OFF |
|---|---|---|
| 1 | `http://192.168.1.9/FF0101` | `http://192.168.1.9/FF0100` |
| 2 | `http://192.168.1.9/relay2/on` | `http://192.168.1.9/relay2/off` |

**B — un modèle pour toute la carte**, avec le numéro de relais inséré :

```
Modèle ON  :  http://192.168.1.9/relay?n={relay}&state=on
Modèle OFF :  http://192.168.1.9/relay?n={relay}&state=off
```

#### Les substitutions

| Dans une URL ou un modèle | Devient |
|---|---|
| `{relay}` | le numéro de relais, à partir de 1 |
| `{relay-1}` | le numéro de relais compté **à partir de zéro** — pour les cartes dont les voies sont 0, 1, 2… |
| `{value}` | **le libellé de ce relais**, depuis la ligne *Libellés des relais* en dessous |

`http` peut être omis — il est supposé. `https` fonctionne et est utilisé tel que
tapé.

`{value}` est pour un commutateur adressé par nom d'antenne plutôt que par
numéro de voie. Nomme le relais 1 **Ant1**, et :

```
URL ON du relais 1 :   http://10.10.10.100/relay?on={value}
Envoyé :               http://10.10.10.100/relay?on=Ant1
```

Renomme l'antenne et l'adresse la suit — le nom sur le bouton et le nom sur le
fil ne peuvent pas diverger, parce que c'est le même texte. Un libellé avec un
espace ou un accent est encodé en pourcentage automatiquement. Un relais dont
l'URL utilise `{value}` **doit avoir un libellé** ; l'éditeur t'avertit pendant
que tu tapes.

Une URL par relais l'emporte toujours sur le modèle, donc tu peux écrire un
modèle pour les sept voies ordinaires et une URL complète pour celle qui sort du
lot.

### Commutation manuelle

Chaque relais est un bouton dans **Station Control** — clique pour basculer. La
carte HTTP générique n'est jamais grisée (il n'y a pas de connexion à attendre) ;
les autres types sont activés dès que la carte répond.

---

## Contrôle automatique des relais

Réglages → **Contrôle automatique des relais** commute les relais selon la
fréquence ou la bande, l'équivalent du contrôle automatique de PstRotator. Chaque
relais de chaque carte configurée reçoit une règle :

| Mode | Signification |
|---|---|
| **Désactivé** | OpsLog ne touche jamais ce relais. |
| **Bande** | ON tant que la bande courante est une de celles que tu coches. |
| **Fréquence** | ON tant que la fréquence est à l'intérieur d'une plage en kHz que tu saisis. |
| **Horaire** | ON dans une plage horaire quotidienne, quoi que fasse la radio. |
| **Azimut** | ON tant qu'un rotor pointe dans un secteur. |

**+ plage horaire** sur une règle Bande ou Fréquence ajoute la plage comme
seconde condition : les deux doivent être vraies — « 160m et de 18:00 à 07:00 »,
c'est une antenne de réception pour la nuit. Une plage dont le début est après
la fin passe minuit. Les heures sont locales sauf si **UTC** est coché. Les
boutons de jours choisissent les jours où la plage **s'ouvre** (aucun = tous les
jours) : une plage du samedi soir tient encore à 02:00 le dimanche. L'horloge est
vérifiée toutes les 30 secondes, et une plage illisible laisse le relais où il est.

**+ azimut** ajoute un secteur, en degrés, lu sur un rotor donné ou sur le rotor
actif. Le début est inclus et la fin exclue, donc deux secteurs voisins ne sont
jamais actifs ensemble ; un début plus grand que la fin passe par le nord
(315 – 45). Un four square 40 m, ce sont quatre relais, chacun « Bande 40m +
azimut » sur son quart.

Pour une antenne orientée par relais et non par un moteur, ajoute un rotor de
type **Virtuel** dans Réglages → Rotor. Il n'a pas de connexion : la rose, le
clic sur la carte, l'orientation automatique sur l'indicatif saisi et le suivi
de bande le bougent comme n'importe quel rotor, et sa direction est gardée d'un
lancement à l'autre.

**Rien n'est commuté en émission.** Un changement qui arrive pendant le TX est
appliqué dès que la radio repasse en réception.

### Directions (antennes commutées)

Quand une direction est une **combinaison** de relais, une règle par relais ne
peut pas l'exprimer. **Directions** est un tableau : une ligne par direction,
son secteur, et une coche pour chaque relais que cette ligne ferme. Tout relais
du tableau non coché sur la ligne est ouvert.

| Direction | Secteur | R1 | R2 | R3 | R4 |
|---|---|---|---|---|---|
| NE | 0 – 90 | ✓ | ✓ | ✓ | |
| SE | 90 – 180 | | | | |
| SW | 180 – 270 | | | ✓ | ✓ |
| NW | 270 – 360 | ✓ | | | ✓ |

Chaque tableau a un rotor (en général un virtuel) et, en option, ses bandes.
Hors de ses bandes, sans direction connue, ou dans un trou entre les secteurs,
le tableau laisse ses relais où ils sont. Un relais présent dans un tableau
l'emporte sur une règle par relais sur la même sortie.

Exemple — un commutateur d'antennes trois voies sur une carte KMTronic :

| Relais | Libellé | Mode | Réglage |
|---|---|---|---|
| 1 | Beam 20-10 | Bande | 20m, 17m, 15m, 12m, 10m |
| 2 | Dipôle 40 m | Bande | 40m |
| 3 | V inversé 80 m | Bande | 80m, 160m |
| 4 | Préampli 6 m | Fréquence | 50000 – 54000 kHz |

Les règles à connaître :

- Un relais n'est commuté que s'il n'est **pas déjà** dans la position voulue. À
  la première évaluation après le lancement, OpsLog lit l'état réel des cartes,
  donc un relais déjà correct est laissé tranquille au lieu de claquer.
- Une fréquence ou une bande **inconnue** ne change rien. Quand le CAT se
  déconnecte, la fréquence lit zéro, et traiter cela comme « hors plage »
  couperait tous les relais.
- Les règles suivent **ta radio**. Changer de bande dans le bandeau de saisie
  pilote la radio, la radio répond, et les relais suivent. **Sans connexion
  CAT**, le sélecteur de bande lui-même est le changement de bande, et les relais
  suivent cela — sauf si le verrou 🔒 de bande ou de fréquence est mis, ce qui
  signifie que la saisie est volontairement découplée de la radio (on enregistre
  un vieux contact) et qu'aucun matériel ne doit bouger.

### Relâcher les relais à la fermeture

**Relâcher les relais gérés ici à la fermeture d'OpsLog** coupe en sortant tous
les relais qui portent une règle Bande ou Fréquence, pour que quitter le shack
ne laisse pas les relais d'antenne collés toute la nuit.

Seulement les relais qui ont une règle. Les autres sorties de la même carte sont
ce que tu y as câblé — un contacteur de puissance, une ligne PTT, un ventilateur
— et OpsLog n'a pas à les couper au passage. Un relais sur **Désactivé** ici
n'est pas à nous.

L'opération est une étape de fermeture, cartes encore ouvertes, et elle apparaît
dans la liste de progression. Une carte qui ne répond pas est journalisée et les
autres sont relâchées quand même. Au lancement suivant OpsLog relit les cartes et
remet ce que la bande courante demande : il n'y a rien à rétablir à la main.

Le commutateur qro.cz n'est pas concerné : ses six voies partagent une seule
sortie, il n'y a donc pas de « tout couper », et il garde son antenne.

Pour un commutateur piloté par une URL ou un message UDP plutôt que par une carte
de relais, voir [Connexions](Connections-fr).

---

## Wattmètres

**Réglages — Matériel — Wattmètres**, où la liste **Appareil** choisit le
wattmètre.

### TelePost LP-100A

**Réglages — Matériel — Wattmètres.** Un port COM et une vitesse (115200, celle
de l’appareil, non modifiable dessus) et OpsLog lit le LP-100A par son port USB :
puissance directe et réfléchie, ROS, perte de retour, dBm, et la charge en Z,
déphasage, R et X.

**Un seul programme à la fois possède un port COM.** L’échec habituel, c’est le
logiciel de l’appareil ou le pont UDP qui le tient déjà — ferme-le d’abord ; le
log le nomme quand le port refuse de s’ouvrir.

La mesure apparaît à trois endroits : le panneau de réglages pendant la mise en
place, un **widget** à côté du rotor et de l’ampli (l’icône signal dans la rangée
de widgets l’affiche et le masque), et une carte dans **Station Control**.
Directe, réfléchie et ROS sont les trois mesures ; le bouton en dessous est la
touche Average / Peak / Tune de l’appareil, qui ne fait qu’avancer — le LP-100A
n’a pas de commande pour *choisir* un mode.

La puissance réfléchie et la perte de retour sont **déduites du ROS**, ce que
l’appareil fait de toute façon dans l’autre sens : exact, pas une approximation.

### MetroPWR FX773 / FX775

Lu par son **port USB**, à **115200 bauds** sauf si tu as changé la vitesse sur
l'appareil. Le wattmètre parle tout seul ; OpsLog ne fait qu'écouter.

Il apparaît aux trois mêmes endroits que le LP-100A. La carte affiche la
puissance directe **PEP** et **moyenne** (l'appareil mesure
les deux à la fois, donc pas de bouton de mode), la puissance réfléchie, le
**ROS**, la fréquence qu'il compte, la **voie** du coupleur (CH1 / CH2), sa
tension d'**alimentation**, R / Z / X, et la position de ses deux commutateurs
d'antenne, **A** et **B**.

**Lecture seule.** OpsLog montre où sont les commutateurs et ne les bouge
jamais : une antenne commutée sous puissance est la seule erreur coûteuse que
puisse faire une liaison avec un wattmètre. Change-les sur l'appareil.

## Alimentation de laboratoire

Réglages → **Alimentation**. Une alimentation programmable sur un port série qui
parle **Modbus RTU** — BSIDE, Wanptek et les autres alimentations qui utilisent
les codes fonction 03 et 06.

Donne le port COM. Les deux autres champs sont les réglages d'usine et ne
demandent à être changés que si tu les as changés sur l'alimentation :
**9600 bauds**, **adresse Modbus 1** (8 bits de données, sans parité, 1 bit de
stop).

Une carte apparaît dans **Station Control** : un bouton **Sortie** marche/arrêt,
les volts / ampères / watts mesurés, et — en petits caractères — la tension et le
courant sur lesquels l'alimentation est *réglée*. C'est ce rapprochement qui est
utile : `13,80 V réglés` à côté de `0,020 A` dit d'un coup d'œil que
l'alimentation est allumée et que la radio ne consomme rien.

> **OpsLog n'écrit jamais que la marche/arrêt de la sortie.** La table de
> registres de l'alimentation expose aussi les consignes de tension et de
> courant et les trois seuils de protection, et aucun d'eux n'appartient à un
> carnet de trafic — une mauvaise valeur là, c'est 30 V là où une radio attendait
> 13,8. Ils sont lus et affichés, jamais modifiés. Règle-les sur la face avant de
> l'alimentation.

Si la protection s'est déclenchée, la carte le dit avec le mot d'état de
l'alimentation.

---

## Station Control

L'onglet Station Control est un tableau de bord de panneaux à largeur fixe qui
se replient pour remplir la fenêtre — amplificateur(s), coupleur, relais, rotor,
alimentation, Ultrabeam… Glisse un panneau par la poignée de son bord gauche
pour réorganiser ; l'ordre est mémorisé. Un sélecteur de nombre de colonnes
(Auto / 1–6) limite combien tiennent côte à côte.
