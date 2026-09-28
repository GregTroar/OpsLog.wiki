# Installation

> 🇬🇧 [Installation](Installation)

OpsLog est un seul exécutable Windows — pas d'installeur, aucun runtime à
ajouter. Du Go pur et un WebView2 embarqué (présent d'origine sur Windows
10/11).

## Télécharger et lancer

1. Récupère le dernier `OpsLog.exe` sur la page **Releases** du projet.
2. Mets-le dans son propre dossier (il créera un dossier `data/` à côté de lui).
3. Double-clique pour lancer. Au premier démarrage tu choisis une **langue**
   (anglais / français) et OpsLog crée sa base locale.

> **Où sont mes données ?** Un dossier `data/` est créé à côté de l'exécutable :
> il contient la configuration SQLite et le journal local, les modèles de QSL,
> les enregistrements et les sauvegardes. Garde l'exe et `data/` ensemble, ou
> sauvegarde `data/`. Voir [Réglages et données](Settings-and-Data-fr).

## Compiler depuis les sources (développeurs)

OpsLog est construit avec **Wails v2.11**.

```bash
# Dev — rechargement à chaud Vite ; méthodes Go accessibles sur http://localhost:34115
wails dev

# Build de production → build/bin/OpsLog.exe
wails build

# Régénérer les liaisons Go↔TS après avoir changé une méthode App exportée
wails generate module
```

Prérequis : Go, Node.js et le CLI Wails (`~/go/bin/wails.exe`). Aucun CGO ni
chaîne d'outils C n'est nécessaire.

## Liste de contrôle du premier lancement

- **Réglages → Général** — langue, thème et les volets de la vue principale.
- **Réglages → Station** — ton indicatif, ton locator, ton nom (utilisés pour
  les recherches, les diplômes, les cartes QSL et la carte).
- **Réglages → CAT** — connecter ta radio ([Pilotage CAT](CAT-Control-fr)).
- **Réglages → Recherche** — identifiants QRZ.com / HamQTH pour la recherche
  d'indicatif.

Continue avec **[Prise en main](Getting-Started-fr)**.
