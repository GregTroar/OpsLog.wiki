# Sécurité

> 🇬🇧 [Security](Security)

## Coffre à secrets

Chiffrement **optionnel par phrase de passe** des mots de passe enregistrés
(QRZ, cluster, eQSL, SMTP, Icom réseau, etc.), en **AES-GCM + PBKDF2**.

- Active-le dans les réglages ; tu choisis une phrase de passe.
- Les valeurs chiffrées sont marquées `enc:v1:` et sont **portables** (elles
  voyagent avec le dossier `data/`).
- Une **seule demande de déverrouillage au lancement** les déchiffre pour la
  session.

Si tu oublies la phrase de passe, les secrets chiffrés sont irrécupérables — il
faut les ressaisir.

## Ce qu'OpsLog envoie, et où

- Les **recherches d'indicatif** vont chez QRZ.com / HamQTH avec tes
  identifiants.
- Les **envois et téléchargements de QSL** vont vers les services que tu
  configures (LoTW via TQSL, QRZ, eQSL, ClubLog, HRDLog).
- La **télémétrie** est un battement de cœur anonyme une fois par jour
  (identifiant d'installation aléatoire + version + OS — ni indicatif, ni
  données de QSO). Désactivable dans les préférences.
- Tout le reste reste local (ou sur ton propre MySQL / serveur web pour le
  statut multi-opérateur en direct).
