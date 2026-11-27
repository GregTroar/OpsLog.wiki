# Installation

> 🇬🇧 This page in English: **[Installation](Installation)**

OpsLog tourne sur **Windows, Linux et macOS**, et sur chacun c'est une seule
application autonome : pas d'installeur à dérouler, aucun runtime à ajouter,
rien d'écrit en dehors de son propre dossier. Du Go pur, avec le moteur web du
système pour l'interface.

Choisis ta plateforme ci-dessous. Les différences entre les trois, en un
tableau, sont sur **[Windows, Linux et macOS](Platforms-fr)**.

## Windows

1. Récupère le dernier **`OpsLog.exe`** sur la page **Releases** du projet.
2. Mets-le dans son propre dossier — il créera un dossier `data/` à côté de lui.
3. Double-clique pour lancer.

C'est WebView2 qui dessine l'interface, et il est livré avec Windows 10 et 11.
Sur une machine plus ancienne, installe le *WebView2 Evergreen Runtime* de
Microsoft, gratuit.

## Linux

Le `.deb` sur Debian ou Ubuntu, le binaire simple ailleurs :

```bash
sudo apt install ./opslog_<version>_amd64.deb      # /usr/bin/opslog + entrée de menu

chmod +x OpsLog-linux-amd64 && ./OpsLog-linux-amd64   # ou lance-le tel quel
```

Puis, une fois : mets-toi dans le groupe **`dialout`** pour qu'OpsLog puisse
ouvrir le port série de la radio (`sudo usermod -aG dialout $USER`, puis
déconnexion / reconnexion). PulseAudio ou PipeWire sert au keyer vocal, à
l'enregistreur ; `tqsl` de ton gestionnaire de paquets sert
aux envois LoTW.

Plus de détails : **[Windows, Linux et macOS](Platforms-fr)**, et
`BUILDING-LINUX.md` dans le dépôt pour compiler toi-même.

## macOS

Apple Silicon et Intel, depuis la **0.51.3** — une seule application universelle.

1. Télécharge **`OpsLog-macos.zip`** et décompresse-le.
2. Glisse **OpsLog.app** dans `/Applications`.
3. **Clic droit puis Ouvrir** — pas un double-clic.

La troisième étape, c'est Gatekeeper : l'application n'est pas signée par un
développeur Apple enregistré, donc un simple double-clic ne propose que de la
mettre à la corbeille. Clic droit → **Ouvrir** propose un bouton Ouvrir, une
fois, et ne redemande plus rien.

Réponds **oui** à la demande d'accès au micro la première fois que quelque chose
enregistre — sur un Mac, une application qui enregistre sans l'autorisation est
arrêtée net. Les ports série sont les entrées `/dev/cu.…`, jamais les jumelles
`/dev/tty.…`.

Plus de détails : **[Windows, Linux et macOS](Platforms-fr)**, et
`BUILDING-MACOS.md` dans le dépôt.

## Premier lancement

Quelle que soit la plateforme : tu choisis une **langue** parmi les cinq drapeaux
du premier écran — **anglais, français, allemand, espagnol ou néerlandais** — et
OpsLog crée sa base locale. Tu peux en changer à tout moment dans **Réglages →
Général → Langue** ; c'est immédiat, sans redémarrage.

Les notes *Nouveautés* et ce manuel existent en anglais et en français.
**Aide → Manuel (le wiki)** ouvre le manuel français quand l'interface est en
français, l'anglais sinon.

> **Où sont mes données ?** Un dossier `data/` contient tout — la configuration
> SQLite, le journal local, les modèles de QSL, les enregistrements, les
> sauvegardes et le log de diagnostic. Sur Windows et Linux il est **à côté du
> programme** (le dossier entier se recopie donc sur un autre disque ou un autre
> PC) ; si cet endroit est en lecture seule, et toujours sur macOS, il va dans
> la bibliothèque de l'utilisateur. Le chemin exact est écrit dans le log au
> démarrage. Voir [Réglages et données](Settings-and-Data-fr) et
> [Windows, Linux et macOS](Platforms-fr).

## Versions de test (beta)

OpsLog cherche ses mises à jour sur le canal normal. Une **beta** est publiée en
pré-version et le vérificateur l'ignore : tu n'en verras jamais une par hasard.

Pour les recevoir, saisis le **code beta** que l'auteur t'a donné dans
*Réglages → Général*, juste au-dessus des réglages de la vue principale. Le
champ affiche **actif** dès qu'il reconnaît le code, et **code inconnu** sinon —
une faute de frappe ne passe jamais pour « pas de beta disponible ». Le
vérificateur propose alors une beta quand il y en a une, la notification porte
une pastille **BETA**, et la version dans la barre d'état aussi : un rapport de
bug qui ne dit pas de quelle version il vient est un rapport sur un autre
logiciel.

Une beta est numérotée d'après la version qu'elle prépare, avec une lettre :
**0.51.20b** est la beta de la 0.51.20. Quand la 0.51.20 sort, elle est **plus
récente** que la beta et le vérificateur la propose — un testeur ne reste donc
jamais bloqué sur une pré-version.

Effacer le code te remet sur le canal normal à la prochaine vérification. La
version en place reste : c'est la prochaine sortie stable qui la remplace.

## Compiler depuis les sources (développeurs)

OpsLog est construit avec **Wails v2.11**.

```bash
wails dev               # rechargement à chaud ; méthodes Go sur http://localhost:34115
wails build             # build de production → build/bin/
wails generate module   # après avoir changé une méthode App exportée
```

Prérequis : Go, Node.js et le CLI Wails. Le build Windows ne demande **ni CGO ni
chaîne d'outils C** et se compile depuis Linux. Les builds **Linux et macOS** se
lient au moteur web du système : chacun doit donc être compilé sur sa propre
plateforme — `BUILDING-LINUX.md` et `BUILDING-MACOS.md` donnent les listes de
dépendances.

## Liste de contrôle du premier lancement

- **Réglages → Général** — langue, thème et les volets de la vue principale.
- **Réglages → Station** — ton indicatif, ton locator, ton nom (utilisés pour
  les recherches, les diplômes, les cartes QSL, la carte et les graphes de
  propagation).
- **Réglages → CAT** — connecter ta radio ([Pilotage CAT](CAT-Control-fr)).
- **Réglages → Recherche** — identifiants QRZ.com / HamQTH pour la recherche
  d'indicatif.

Continue avec **[Prise en main](Getting-Started-fr)**.
