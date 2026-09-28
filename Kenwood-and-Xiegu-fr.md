# Kenwood et Xiegu (CAT natif)

> 🇬🇧 [Kenwood and Xiegu](Kenwood-and-Xiegu)

## Kenwood (USB, réseau)

Un backend natif parle directement à un **TS-590 / TS-890 / TS-990 / TS-2000**
par son port série — fréquence, mode, VFO, split et PTT, sans OmniRig entre les
deux. Les **Elecraft K3/K4** parlent le même dialecte. Choisis **Kenwood (USB,
réseau)** dans Réglages → CAT.

- **Série** : port COM et débit.
- **Réseau** : donne plutôt un `hôte:port` — pour un pont série (ser2net, un
  adaptateur Ethernet-série). *Pas* le RJ45 de la radio elle-même, qui parle le
  protocole KNS/ARCP de Kenwood.
- Le split est détecté depuis FR/FT quand la radio l'omet de sa trame d'état.
- Le backend a été testé de bout en bout contre un émulateur de TS-2000 et
  remonte des erreurs utiles : un port qui s'ouvre mais reste muet est distingué
  d'un port qui envoie des données sans jamais répondre (l'erreur cite ce qui est
  arrivé).

### Quoi envoyer pour un mode data

Il n'existe **aucune commande unique qui convienne à toutes les radios de cette
famille**, donc c'est un réglage (*Commande de mode data*) et non une devinette :

| Radio | Choisir |
|-------|---------|
| Elecraft K3 / K4 | **DATA (MD6)** — c'est ce qu'elles veulent. |
| TS-590SG / TS-990S | **USB**, ou plus sûr **Ne pas changer** : sur celles-là le mode data est un *modificateur* d'USB, réglé sur la radio elle-même. |

> N'envoie pas MD6 à un Kenwood classique (TS-590 / TS-990) — il tombe sur
> FSK/RTTY.

### Le RJ45 de la radio

L'option **réseau** ci-dessus est un pont série qui transporte les mêmes
commandes CAT en TCP. Le port LAN intégré de la radio est autre chose :
KNS/ARCP est une session avec son propre encapsulage et son identification, pas
le flux d'octets CAT dans une socket, donc cela s'implémente radio par radio et
face à une vraie. **Pas encore pris en charge** — passe par l'USB ou un pont
série-Ethernet.

Ce n'est pas du Hamlib non plus. Le port 4532 est celui de `rigctld`, encore un
autre protocole, et c'est celui qu'OpsLog lui-même *propose* sous **Partager le
CAT**.

### La console

Partagée avec le backend Elecraft — un K3 parle ce dialecte et le panneau lit ce
qui répond. Au-delà des mesures, de la puissance, du volume, du filtre et du
RIT/XIT :

- **Monitor** — un niveau plutôt qu'un interrupteur sur ces radios, où 0 est
  éteint. Le haut de l'échelle est celui de la radio : 60 sur un Elecraft, 20 sur
  un TS-590SG.
- **Niveau NB** — 1-10 sur un Kenwood, 0-21 sur un Elecraft.
- **Niveau NR** — **Kenwood et K4**, 1-10.

  Un **K3** n'a aucune commande de réduction de bruit : c'est un réglage de menu
  sur cette radio, donc la ligne est absente plutôt que dessinée morte. Un **K4**
  en a bien une — deux même, LMS et SSNR — et OpsLog ne les propose pas encore.

Les deux niveaux n'apparaissent que quand leur interrupteur est allumé, parce
que les deux radios répondent une erreur quand on leur demande un niveau dont la
fonction est éteinte — il n'y aurait rien d'actuel à montrer.

## Xiegu (G90, X6100, X6200, X5105)

Ces radios parlent le CI-V mais avec un **jeu de commandes réduit** (pas de
scope, pas de bloc DSP, pas de mode data), donc elles ont leur propre backend —
choisis **Xiegu (USB)** dans Réglages → CAT. Fréquence, mode, split et PTT.

### Le PTT sur un G90 — à lire

Un **G90 ignore la commande PTT du CI-V**. Cela a trois conséquences :

1. Dans les réglages Xiegu, choisis **comment la radio est manipulée** :
   commande CI-V, RTS ou DTR — prends la ligne matérielle que ton interface
   câble sur le PTT.
2. WSJT-X et compagnie émettent par la **liaison CAT partagée** d'OpsLog
   (Hamlib NET rigctl `127.0.0.1:4532` — voir
   [Pilotage CAT](CAT-Control-fr)) : OpsLog convertit la demande de PTT en ligne
   matérielle. C'est le chemin pris en charge et il fonctionne.
3. **WSJT-X + OmniRig n'émettront PAS** avec un G90 : OmniRig envoie le PTT
   comme une commande CI-V, que la radio ignore. Soit tu utilises le backend
   Xiegu natif et le partage rigctl, soit tu configures la ligne de PTT
   (RTS/DTR) dans OmniRig lui-même.

### Émission à la connexion

Derrière une interface qui porte le PTT sur une ligne de modem (un DE-19 par
exemple), un G90 passait **directement en émission quand OpsLog se
connectait** — Windows lève DTR et RTS à l'ouverture d'un port série. Le backend
Xiegu baisse maintenant les deux lignes à la connexion, puis ne pilote que celle
que tu as choisie pour la manipulation.

## Notes

- Les deux backends refusent une trame CI-V/CAT lue au mauvais décalage, donc
  une réponse corrompue ne peut plus se transformer en fréquence fantôme.
- La trace du protocole (Réglages → CAT) couvre les deux — voir
  [Pilotage CAT](CAT-Control-fr).
