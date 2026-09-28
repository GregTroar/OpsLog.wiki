# Net Control

> 🇬🇧 [Net Control](Net-Control)

**Journalisation de net dirigé** (Outils → Net) — tiens un net dirigé ou une
table ronde et journalise l'ensemble d'un coup, à la façon de Log4OM.

## Comment ça marche

- **Liste** (à droite) — les stations inscrites au net, stockées globalement dans
  `nets.json` (partagé entre profils). Ajoute des contacts avec un préremplissage
  QRZ/HamQTH.
- **À l'antenne** (à gauche) — la session active (en mémoire) : mets une station à
  l'antenne (pointage d'entrée), et journalise tout le net à la fin.
- La fréquence, la bande et le mode de chaque QSO enregistré viennent du **CAT en
  direct** au moment de l'enregistrement (avec repli sur les dernières valeurs
  connues si le CAT est coupé).

## Tenir un net

1. Ouvre ou crée un net, puis **Ouvrir**.
2. Double-clique une station de la liste (ou *Mettre à l'antenne*) pour la mettre
   à l'antenne — cela démarre son QSO (heure de début).
3. Double-clique une ligne à l'antenne pour ouvrir l'éditeur de QSO complet
   (n'importe quel champ).
4. **Enregistrer et terminer** une station écrit son QSO dans le journal (heure
   de fin = maintenant).

## Déjà contacté

Clique une station (à l'antenne ou dans la liste) pour voir les contacts
précédents avec elle dans le panneau **déjà contacté**, sous la colonne des
stations à l'antenne. La hauteur du panneau est réglable (tire son bord haut).

> La session active n'existe qu'en mémoire — fermer l'application en pleine
> session perd les stations à l'antenne non encore enregistrées.
