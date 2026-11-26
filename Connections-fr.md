# Connexions

> 🇬🇧 [Connections](Connections)

Réglages → **Connexions**, c'est là qu'OpsLog dialogue avec les autres logiciels
et avec du matériel sur le réseau : ce qu'il **écoute**, ce qu'il **envoie**, et
les messages que tu écris toi-même.

Cela s'appelait *UDP* jusqu'à ce qu'un second transport apparaisse — une ligne
peut désormais envoyer une **requête HTTP GET** au lieu d'un datagramme, ce que
comprennent la plupart des commutateurs d'antennes faits maison.

Chaque ligne a un nom, un sens, un type de service, un port et un interrupteur.
**Tout ce qui est envoyé et reçu est écrit dans le journal de l'application**,
donc une ligne qui ne fonctionne pas se diagnostique au lieu de se deviner —
voir [Dépannage](Troubleshooting-fr) pour savoir où vit le journal.

---

## En entrée — ce qu'OpsLog écoute

| Service | Qui l'envoie | Usage |
|---|---|---|
| **WSJT-X / JTDX / MSHV** | ces logiciels, port 2237 | Journaliser leurs QSO automatiquement, suivre l'indicatif DX travaillé, et afficher leurs décodages. Le multicast est normal ici. |
| **Protocole WSJT-X en TCP** (section à part, *Entrant TCP*) | YONIQ (SSTV), port 52001 | Les mêmes messages WSJT-X, sur une connexion TCP ; les QSO loggués sont enregistrés comme ceux de WSJT-X. |
| **ADIF en UDP** | JTAlert, GridTracker, FLDIGI | Un enregistrement ADIF texte par QSO journalisé. |
| **N1MM Logger+** | N1MM | Son enregistrement de contact en XML. |
| **Indicatif distant** | DXHunter et similaires | Un indicatif — et éventuellement une fréquence et un mode — à charger dans le formulaire et sur lequel s'accorder. |

### Ce qui arrive, sur le fil

De vrais datagrammes, pour que le logiciel d'en face se vérifie au lieu de se
deviner. Chacun est écrit dans le journal de l'application à son arrivée.

**ADIF en UDP** — un enregistrement, les balises dans n'importe quel ordre,
`<EOR>` à la fin. Le nombre après les deux-points est la longueur de la valeur,
en caractères :

```
<CALL:4>VP5G <QSO_DATE:8>20261026 <TIME_ON:6>142315 <BAND:3>30m <MODE:3>FT8
<FREQ:9>10.136000 <RST_SENT:3>-14 <RST_RCVD:3>-12 <GRIDSQUARE:4>FL31
<STATION_CALLSIGN:5>F4BPO <EOR>
```

(coupé en trois lignes pour tenir dans la page — sur le fil il n'y en a qu'une.)

**N1MM Logger+** — `<contactinfo>` pour un nouveau contact, `<contactreplace>`
pour une modification et `<contactdelete>` pour une suppression, tous avec les
mêmes champs. `band` est le bord de bande en MHz, les fréquences sont en
**dizaines de Hz**, et l'horodatage est en UTC :

```xml
<?xml version="1.0" encoding="utf-8"?>
<contactinfo>
  <app>N1MMLogger+</app>
  <ID>a1b2c3d4e5f60718293a4b5c6d7e8f90</ID>
  <contestname>CQ-WW-CW</contestname>
  <timestamp>2026-10-26 14:23:15</timestamp>
  <mycall>F4BPO</mycall>
  <band>14</band>
  <rxfreq>1402550</rxfreq>
  <txfreq>1402550</txfreq>
  <mode>CW</mode>
  <call>VP5G</call>
  <snt>599</snt><sntnr>14</sntnr>
  <rcv>599</rcv><rcvnr>08</rcvnr>
  <gridsquare>FL31</gridsquare>
  <IsOriginal>True</IsOriginal>
</contactinfo>
```

`<ID>` est le seul champ qui compte pour une modification : l'indicatif et
l'heure changent tous les deux quand on modifie, c'est-à-dire précisément quand
il faut retrouver le contact. `IsOriginal=False` marque un contact journalisé
par un autre poste du réseau.

**Indicatif distant** — du texte simple, balises collées, sans espaces.
L'indicatif seul remplit le champ de saisie ; les deux balises facultatives
accordent aussi la radio :

```
<CALLSIGN>VP5G
<CALLSIGN>VP5G<FREQ>10.136<MODE>FT8
```

La fréquence est acceptée en MHz, en kHz ou en Hz — celle des trois qui tombe
dans une bande amateur est celle qui était voulue, et une valeur qui ne tombe
dans aucune est refusée plutôt que devinée.

**WSJT-X / JTDX / MSHV** est un protocole binaire, pas du texte — sa trame est
dans la section « en sortie » ci-dessous.

### Multicast ou unicast ?

WSJT-X et MSHV diffusent normalement vers un **groupe multicast**
(`239.255.0.1` en général) pour que plusieurs logiciels les entendent à la fois.
Coche *Multicast* et donne le groupe. Un logiciel qui n'envoie qu'à une seule
adresse n'a besoin que d'unicast — laisse la case décochée.

#### Les deux côtés, remplis

Le multicast, qui est à préférer — chaque logiciel à l'écoute reçoit sa propre
copie, donc OpsLog, JTAlert et GridTracker peuvent tourner ensemble :

| WSJT-X — *File → Settings → Reporting* | |
|---|---|
| UDP Server | `239.255.0.1` |
| UDP Server port number | `2237` |
| Accept UDP requests | cochée |

| OpsLog — *Réglages → Connexions → entrant* | |
|---|---|
| Type de service | WSJT-X / JTDX / MSHV |
| Port | `2237` |
| Multicast | cochée |
| Groupe multicast | `239.255.0.1` |

L'unicast, quand le décodeur n'émet que vers une seule adresse — alors un
logiciel reçoit tout et les autres rien :

| WSJT-X | |
|---|---|
| UDP Server | `127.0.0.1` (le PC du décodeur) ou l'IP du PC qui fait tourner OpsLog |
| UDP Server port number | `2237` |

| OpsLog | |
|---|---|
| Type de service | WSJT-X / JTDX / MSHV |
| Port | `2237` |
| Multicast | décochée |

JTDX garde l'onglet Reporting de WSJT-X, et MSHV a les mêmes deux cases sous
*Options → Settings → Reporting*. **Accept UDP requests** est celle qu'on
oublie : sans elle le décodeur ne lit rien de ce qu'OpsLog envoie, donc les
couleurs dans sa fenêtre Band Activity et le changement de mode depuis un spot
ne font rien.

Le journal de démarrage dit laquelle des deux a réellement eu lieu :

```
udp: [WSJT-X] listening on multicast 239.255.0.1:2237 on 2 interface(s)
udp: [WSJT-X] listening on unicast :2237
```

Si tu fais aussi tourner **GridTracker**, ou quoi que ce soit d'autre qui écoute
ton décodeur, lis d'abord
[Modes numériques et GridTracker](Digital-Modes-and-GridTracker-fr) : deux
logiciels sur un même port unicast fonctionnent ou non selon lequel a démarré le
premier, et c'est la cause habituelle du « les décodages arrivaient hier et plus
aujourd'hui ».

Un groupe multicast est une adresse entre `224.0.0.0` et `239.255.255.255`.
`127.0.0.1` n'en est pas une — une ligne cochée *Multicast* avec une adresse de
loopback ou de LAN dans la case du groupe écoute en unicast à la place, et le dit
dans le journal.

> **Ne mets pas une ligne entrante et une ligne sortante sur le même port.**
> OpsLog reçoit alors ses propres messages, et ce qu'il publie peut lui revenir
> comme une commande. Il le dit dans le journal quand il repère la
> configuration : *« X émet sur le port 2241 et Y y écoute — OpsLog y recevra ses
> propres messages ; donne un autre port à l'une des deux. »*

---

## En sortie — ce qu'OpsLog envoie

| Service | Format | Déclenché par |
|---|---|---|
| **Message ADIF** | un enregistrement ADIF simple | chaque QSO journalisé |
| **QSO journalisé WSJT-X** | le même ADIF emballé dans un datagramme WSJT-X | chaque QSO journalisé |
| **Relayer le flux WSJT-X** | chaque datagramme reçu, octet pour octet | à l'arrivée |
| **Fréquence PstRotator** | `<PST><FREQUENCY>` | changement de fréquence |
| **N1MM RadioInfo** | le XML RadioInfo de N1MM | changement de fréquence ou de mode |
| **Ampli RF2K-S** | le même XML RadioInfo, envoyé à l'adresse de diffusion | changement de fréquence ou de mode |
| **Message personnalisé** | ce que tu écris | un déclencheur que tu choisis |

### Ce qui part sur le fil

**Message ADIF** — le contact en un enregistrement ADIF, de la même forme que
celle que le lecteur d'entrée ci-dessus accepte. Un datagramme par QSO
journalisé.

**QSO journalisé WSJT-X** — deux datagrammes binaires par contact, *QSO Logged*
(type 5) puis *Logged ADIF* (type 12), ce que WSJT-X envoie lui-même. Chaque
trame commence par les douze mêmes octets, et chaque chaîne est une longueur
sur 4 octets en gros-boutiste suivie de ses octets :

```
ad bc cb da                  nombre magique
00 00 00 02                  schéma 2 (ce que parle WSJT-X 2.x)
00 00 00 0c                  type de message — 12, Logged ADIF (05 pour QSO Logged)
00 00 00 06                  longueur de la chaîne
4f 70 73 4c 6f 67            « OpsLog » — le logiciel émetteur
00 00 00 6d                  longueur de la chaîne
3c 43 41 4c 4c 3a 34 3e …    « <CALL:4>VP5G … » — l'enregistrement ADIF
```

Lequel des deux un récepteur retient le regarde : certains lisent le message
structuré, d'autres l'ADIF.

**Fréquence PstRotator** — une seule balise, la fréquence en **dizaines de Hz**
(14 025 500 Hz → 1 402 550) :

```
<PST><FREQUENCY>1402550</FREQUENCY></PST>
```

**N1MM RadioInfo** — et la ligne **RF2K-S** envoie la même chose à l'adresse de
diffusion. `<Freq>` et `<TXFreq>` sont en dizaines de Hz :

```xml
<?xml version="1.0" encoding="utf-8"?>
<RadioInfo>
  <StationName>F4BPO</StationName>
  <RadioNr>1</RadioNr>
  <Freq>1402550</Freq>
  <TXFreq>1402550</TXFreq>
  <Mode>CW</Mode>
  <OpCall>F4BPO</OpCall>
  <IsRunning>True</IsRunning>
  <FocusEntry>0</FocusEntry>
  <Antenna>0</Antenna>
  <Rotors></Rotors>
  <FocusRadioNr>1</FocusRadioNr>
  <IsStereo>False</IsStereo>
  <ActiveRadioNr>1</ActiveRadioNr>
</RadioInfo>
```

C'est envoyé sur une seule ligne, sans l'indentation montrée ici. Un récepteur
qui ne veut que la fréquence peut ignorer le reste — ces champs sont là parce
que N1MM les envoie, pas parce qu'OpsLog a quelque chose à dire avec chacun.

### Relayer le flux WSJT-X

WSJT-X, JTDX et MSHV n'envoient chacun qu'à **une seule adresse**. Sans relais,
il faut choisir entre OpsLog et JTAlert / GridTracker, pas les deux.

Cette ligne réémet chaque datagramme reçu par une ligne WSJT-X entrante,
**octet pour octet**, vers un autre logiciel — pour qu'OpsLog cesse d'être la
raison pour laquelle tu ne peux pas faire tourner les deux ensemble :

```
WSJT-X ──▶ OpsLog (entrant, 2237) ──relais──▶ GridTracker (2238)
```

Pointe-la sur le port de l'**autre** logiciel. La pointer sur l'un des ports
d'écoute d'OpsLog réinjecterait le flux dans lui-même à l'infini ; le relais
refuse et le dit dans le journal plutôt que de noyer le réseau.

Rien n'est ajouté aux datagrammes — pas d'en-tête d'origine. Certains relais du
terrain en préfixent un (`127.0.0.1:2237|`), ce qui est exactement le genre de
chose pour laquelle OpsLog a dû écrire du code afin d'y survivre côté réception ;
le transmettre en aval serait répéter cette erreur.

> Si tous les logiciels concernés savent faire du **multicast**, préfère-le :
> chacun reçoit sa propre copie et aucun relais n'est nécessaire. Voir
> [Modes numériques et GridTracker](Digital-Modes-and-GridTracker-fr).

### RF2K-S : l'adresse, c'est toute la configuration

Le **RF2K-S** de RF-POWER suit la bande en lisant le datagramme RadioInfo de
N1MM : le format est donc celui de la ligne au-dessus. Ce qui change, c'est la
destination — l'ampli **écoute l'adresse de diffusion de son sous-réseau**, pas
sa propre IP : `192.168.1.255` sur un réseau 192.168.1.x, port **12060**.

D'où une ligne à lui. Recopier la ligne N1MM en tapant l'adresse de l'ampli
donne le silence, sans rien à voir d'un côté ni de l'autre.

Cette ligne ne fait que suivre la bande. Depuis le firmware 2.x, l'ampli a
aussi une API REST (port 8080), qu'OpsLog utilise pour la carte d'état et le
bouton OPERATE / STANDBY : ajoute l'ampli dans **Réglages → Amplificateur**,
marque **RF-KIT**, avec sa propre adresse IP. Les deux sont indépendants —
garde cette ligne pour le suivi de bande.

### N1MM Logger+ : les modifications et les suppressions, pas seulement les nouveaux contacts

La ligne entrante **N1MM Logger+ (XML de concours)** lit trois de ses datagrammes :

| N1MM envoie | quand | OpsLog |
|---|---|---|
| `contactinfo` | un contact est enregistré | l'insère |
| `contactreplace` | un contact est modifié | remplace la ligne qu'il a déjà |
| `contactdelete` | un contact est supprimé — **et juste avant chaque modification** | supprime la ligne |

La ligne est retrouvée par l'identifiant de 32 caractères propre à N1MM, le seul
qui survive à une modification : l'indicatif et l'heure sont justement ce qu'une
modification change. Il est stocké sur le QSO (`APP_N1MM_ID`), donc ça marche
encore après un redémarrage ; s'il manque, l'ancien indicatif et l'ancienne
heure du paquet servent à retrouver la ligne, dans les ±2 minutes que tolère le
contrôle de doublons.

**Le port 12060 peut être partagé.** La prise est ouverte avec SO_REUSEADDR (et
SO_REUSEPORT là où le système l'a), donc un autre programme déjà à l'écoute sur
12060 continue de fonctionner — c'est ainsi que N1MM recommande de faire. Le
port reste réglable.

**L'échange est converti, et conservé brut.** `section` et `zone` veulent dire
ce que le règlement du concours décide : une section, un comté, un oblast ; zone
CQ, parfois ITU. La lecture la plus courante est écrite dans ARRL_SECT et CQZ, et
ce qui a réellement été envoyé est conservé à côté dans `APP_N1MM_SECTION`,
`APP_N1MM_ZONE`, `APP_N1MM_PREC`, `APP_N1MM_CK` et `APP_N1MM_EXCH1` — rien n'est
perdu au profit d'une supposition.

`contestname`, `sntnr` / `rcvnr` et `snt` / `rcv` vont dans CONTEST_ID, STX / SRX
et RST_SENT / RST_RCVD. La fréquence arrive en dizaines de Hz et la bande en est
déduite ; le tag `band` n'est qu'un repli, lu avec l'un ou l'autre séparateur
décimal (`3.5` ou `3,5` — N1MM écrit celui de Windows).

Chaque paquet est nommé dans le journal (`n1mm: logged …`, `n1mm: deleted QSO …`,
`n1mm: delete … matched no QSO`) : c'est là qu'il faut regarder quand un contact
n'est pas arrivé. `IsOriginal=False` — un contact enregistré et retransmis par
une autre station du réseau — y est signalé aussi.

### PstRotator : quel tracker choisir

Pour la ligne **fréquence PstRotator**, règle le tracker de PstRotatorAz sur
**DXLog.net** — c'est le format qu'OpsLog envoie, et son port par défaut est
**12040**. La ligne **N1MM RadioInfo** est lue par le tracker *N1MM* de
PstRotator, et par bien d'autres outils. Les deux marchent ; choisis-en un et
règle le tracker correspondant.

### Colorer la fenêtre du décodeur

OpsLog peut colorer les indicatifs **dans la fenêtre Band Activity de WSJT-X ou
de JTDX**, d'après ton journal : une station de la watchlist, un nouveau DXCC,
une nouvelle bande pour son entité, un nouvel état américain. C'est appliqué en
direct à l'arrivée des décodages, et les couleurs sont à toi de choisir
(Connexions → coloration).

### Laquelle pour un autre carnet ?

Si un carnet annonce qu'il accepte « WSJT-X UDP », c'est la ligne **QSO
journalisé WSJT-X** qu'il veut — il écoute sur l'interface WSJT-X et jette
silencieusement un enregistrement ADIF nu. Logger32 est le cas habituel. Un
carnet qui documente un écouteur ADIF simple veut la ligne **Message ADIF** à la
place. Ce sont deux lignes parce que ce sont deux choses différentes sur le
réseau ; active celle que ton carnet demande, pas les deux, sinon le QSO arrive
en double.

---

## Messages personnalisés

Le cas général : **tu choisis quand cela part, ce que cela dit, et comment cela
sort.** C'est ainsi qu'un commutateur d'antennes fait maison, un boîtier de
relais ou un serveur domotique apprend ce que fait la station.

### 1. Choisis le déclencheur

| Déclencheur | Se déclenche quand |
|---|---|
| **QSO journalisé** | un contact est enregistré |
| **Changement de bande** | la radio change de bande — ou, sur une station sans CAT, le sélecteur de bande du bandeau de saisie |
| **Commande de rotor** | on demande à l'antenne de tourner (boussole, boutons SP/LP, clic sur un spot) |
| **Recherche terminée** | une recherche dans un annuaire répond |

### 2. Écris le message

Tout ce qui est entre `{accolades}` est remplacé. Ce qui est disponible dépend
du déclencheur :

| Déclencheur | Variables |
|---|---|
| QSO journalisé | `{call}` `{band}` `{band_m}` `{mode}` `{grid}` `{name}` `{country}` `{rst_s}` `{rst_r}` `{comment}` `{date}` `{time}` `{freq_hz}` `{freq_mhz}` `{dxcc}` |
| Changement de bande | `{band}` `{band_m}` `{mode}` `{freq_hz}` `{freq_mhz}` |
| Commande de rotor | `{az}` `{el}` `{path}` (`SP`, `LP` ou vide) |
| Recherche terminée | `{call}` `{name}` `{grid}` `{country}` `{qth}` `{state}` `{dxcc}` |

`{band}` donne `20m` ; `{band_m}` donne juste `20`, parce qu'un commutateur
d'antennes veut généralement le nombre et rien d'autre.

### 3. Choisis le transport

- **UDP** — un datagramme vers une adresse et un port. Tu choisis la fin de
  ligne.
- **URL** — une requête HTTP GET. Les valeurs sont encodées pour l'URL
  automatiquement. Les identifiants peuvent s'écrire dedans sous la forme
  `http://user:pass@hôte/…` ; ils sont stockés exactement tels que tapés, donc
  réserve cela à ton propre réseau.

> Pour un commutateur d'antennes ou une carte de relais, **Station Control →
> relais** est le meilleur outil : il tient l'état, relit les cartes au
> démarrage, et ne recommute pas chaque fois que tu bouges à l'intérieur d'une
> bande. Un commutateur fait maison s'y déclare en type *Relais HTTP* — voir
> [Amplis et commutateurs](Amplifiers-and-Switches-fr). Les messages
> personnalisés sont pour tout ce qui n'est pas un relais.

### Exemples

**Commuter un commutateur d'antennes à chaque changement de bande, en HTTP :**

```
Déclencheur : Changement de bande
Transport   : URL
URL         : http://192.168.1.50/set?band={band_m}
```
20 m → `http://192.168.1.50/set?band=20`

**Dire à un afficheur de rotor où va l'antenne :**

```
Déclencheur : Commande de rotor
Transport   : UDP  →  192.168.1.77:8100
Message     : <AZIMUT>{az}</AZIMUT><PATH>{path}</PATH>
```

**Annoncer chaque QSO à un tableau de bord de shack :**

```
Déclencheur : QSO journalisé
Transport   : URL
URL         : http://homeassistant.local:8123/api/webhook/qso?call={call}&band={band}&mode={mode}
```

> Les identifiants dans une URL sont envoyés tels que tapés — c'est prévu pour un
> réseau local. Les mots de passe sont **masqués dans le journal**, pour qu'un
> fichier de journal puisse être partagé sans risque.

### Quand un changement de bande est un changement de bande

Le déclencheur « changement de bande » suit **la radio**, parce qu'un
commutateur d'antennes doit suivre la radio et non ce qui est tapé. Changer de
bande dans le bandeau pilote la radio, la radio annonce la nouvelle bande, et le
déclencheur part de là.

Sur une station dont OpsLog ne pilote pas la radio, il n'y a rien qui revienne,
donc le **sélecteur de bande lui-même** compte comme le changement de bande. Le
verrou 🔒 sur la bande ou la fréquence le supprime : un verrou signifie que la
saisie est volontairement découplée de la radio, et rien ne doit bouger pour un
contact enregistré depuis l'année dernière.

---

## Diagnostiquer une ligne qui ne fait rien

Le journal nomme chaque message. Dans l'ordre, vérifie :

1. **La ligne est-elle activée ?** La liste le montre.
2. **`udp: Reload done — N server(s) running`** au démarrage, et une ligne
   `cfg id=… name=… dir=… service=… port=…` par entrée. Une ligne qui n'a pas
   démarré est listée avec son erreur.
3. **En sortie :** `udp: [NOM] sent N bytes to ADRESSE (service)` pour un
   datagramme, ou l'URL pour une ligne HTTP.
4. **Un message qui se rend vide est sauté** et le journal le dit — en général
   une variable que le déclencheur ne fournit pas.
5. **`a QSO was logged but no outbound "ADIF message" row is enabled`** — la
   réponse au « pourquoi mon autre carnet ne reçoit rien ».

Voir aussi : [Amplis et commutateurs](Amplifiers-and-Switches-fr) pour les
cartes de relais et leur contrôle automatique, et
[Cluster DX et spots](DX-Cluster-and-Spots-fr) pour les sources de spots.
