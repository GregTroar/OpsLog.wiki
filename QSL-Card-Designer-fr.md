# Créateur de cartes QSL

> 🇬🇧 [QSL Card Designer](QSL-Card-Designer)

**Outils → Créateur de cartes QSL…** transforme quelques photos en une carte
eQSL soignée.

## Le déroulé

1. **Choisis 1 à 6 photos** (jpeg/png). OpsLog les analyse hors ligne (grille de
   détail et de luminance) et propose **3 maquettes** — indicatif placé dans la
   zone la plus calme de la meilleure photo, nom de l'opérateur, ligne zones
   CQ/ITU + locator, drapeau du pays, les autres photos en encarts bordés, et un
   cadre de confirmation par QSO.
2. **Ajuste** : clique un élément pour le sélectionner, glisse pour le déplacer ;
   change la police et le style prédéfini (or gel, argent gel, contour blanc
   classique, script, plat) ainsi que les réglages propres à chaque style, à
   droite. Le **cadre d'infos QSO** a ses contrôles d'opacité, de couleur de
   fond, de rayon des coins, de titre et de couleur de texte.
3. **Enregistre** le modèle. Les photos sont copiées dans
   `data/qsl/templates/<id>/` (les originaux peuvent bouger ensuite). Un modèle
   peut être le **défaut du profil**.

## Envoi

Clic droit sur un QSO → **Envoyer l'eQSL par e-mail**. La carte est rendue avec
les données de ce QSO, rastérisée en JPEG de 800 Ko au plus, archivée dans
`data/qsl/outbox/`, et envoyée via le compte SMTP configuré à l'adresse trouvée
par la recherche QRZ/HamQTH. En cas de succès, le QSO est tamponné
`EQSL_SENT=Y`.

Les modèles de sujet et de corps d'e-mail vivent dans le créateur, avec les
variables `{CALL} {DATE} {BAND} {MODE} {MYCALL}`.

## Polices et drapeaux

Polices : Archivo Black, Lilita One, Baloo 2, Oswald, Great Vibes, Allura
(toutes en OFL, embarquées) ; Cooper Black est proposée si MS Office l'a
installée. Drapeaux : flag-icons (MIT), embarqués pour les entités DXCC
couramment travaillées.

Voir aussi : [Gestion des QSL](QSL-Management-fr).
