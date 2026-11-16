# FAQ

> 🇬🇧 This page in English: **[FAQ](FAQ)**

## Mes QSO ne partent pas vers QRZ.com, Club Log, LoTW… (services externes)

Trois causes, dans l’ordre où les vérifier :

1. **L’envoi automatique n’est pas coché pour ce service.**
   **Préférences → Services externes →** onglet du service **→ Envoi
   automatique à chaque nouveau QSO.** Chaque service a sa propre case : la
   cocher pour QRZ.com ne fait rien pour Club Log.

2. **Le mode contest est activé.**
   Rien ne sort de la station pendant un contest : un log de contest s’envoie
   en une fois, vérifié et corrigé, pas QSO par QSO. Les QSO enregistrés en
   mode contest portent un `CONTEST_ID` et ne sont pas envoyés au fil de l’eau.
   Désactiver le mode contest en trafic normal ; pour envoyer un contest après
   coup, sélectionner ses QSO dans la liste → clic droit → **Envoyer aux services externes**.

3. **Confirmations met le statut « Envoyée » des nouveaux QSO à Y ou I.**
   **Préférences → Confirmations** donne à chaque nouveau QSO un statut QSL /
   eQSL / LoTW par défaut. **Envoyée = Y** veut dire « déjà envoyée » et **I**
   « ignorer » : dans les deux cas le service n’a rien à faire. Laisser
   **Envoyée** vide (ou **N**) pour les services vers lesquels on envoie.

Toujours rien ? Chaque tentative d’envoi est écrite dans le journal d’OpsLog
avec la réponse du service — **Aide → Envoyer le journal à F4BPO**.

Voir aussi [Gestion des QSL](QSL-Management-fr).
