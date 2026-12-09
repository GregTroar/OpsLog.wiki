# OpsLog On Air

> 🇬🇧 This page in English: **[OpsLog On Air](OpsLog-On-Air)**

Un **badge « on air » en direct pour ta bio QRZ.com**, hébergé par OpsLog. Les
visiteurs de ta page QRZ voient si tu es en l’air en ce moment, sur quelle
bande, quel mode et quelle fréquence — sans rien installer : ni MySQL, ni
serveur web à toi.

![badge](https://onair.f4bpo.com/F4BPO.svg)

## Ce que montre le badge

| État | Quand |
|---|---|
| 🔴 **LIVE ON AIR** (clignote) | un QSO enregistré dans les 5 dernières minutes |
| 🟠 **QRV** | OpsLog est ouvert et la radio est sur une fréquence, pas de QSO récent |
| ⚪ **OFFLINE** | OpsLog est fermé depuis 3 minutes — indique l’heure du dernier QSO |

Bande, mode et fréquence viennent du CAT (ou de la ligne de saisie sans radio
connectée). Le badge passe ON AIR quelques secondes après l’enregistrement d’un
QSO.

## Mise en place

1. Obtenir sa **clé** : OpsLog On Air est **gratuit en échange d’un don** à OpsLog
   (**Aide → ♥ Soutenir OpsLog**). Indiquer son indicatif avec le don, et F4BPO
   envoie la clé.
2. **Préférences → Services externes → OPSLOG ON AIR.**
3. Cocher **Publier mon statut on air** et coller la clé.
4. Laisser **Adresse du service** vide (c’est `https://onair.f4bpo.com`).
5. **Enregistrer et tester** — « Statut reçu par le service » : ça marche.
6. Copier la ligne sous **À coller dans ta bio QRZ.com** dans ta bio
   (QRZ.com → *Edit Bio*, mode HTML).

La ligne ressemble à :

```html
<div align="center" style="text-align:center"><a href="https://onair.f4bpo.com/F4BPO"><img src="https://onair.f4bpo.com/F4BPO.svg" alt="OpsLog on air"></a></div>
```

L’indicatif est l’**indicatif station** du profil actif
([Profils et bases de données](Profiles-and-Databases-fr)). Les indicatifs
portables marchent : en `F4BPO/P`, le badge `F4BPO` l’affiche.

## Ce qui est envoyé

Toutes les 30 secondes et juste après chaque QSO, en HTTPS : indicatif station
et opérateur, fréquence, bande, mode, heure du dernier QSO, locator, nom de la
radio et version d’OpsLog. Rien d’autre du carnet que l’heure du dernier QSO.
Décocher la case arrête tout envoi ; le badge passe OFFLINE.

## En cas de problème

| Message | Signification |
|---|---|
| `HTTP 401 unknown key` | clé mal saisie |
| `HTTP 402 subscription ended` | clé expirée — en demander une nouvelle à F4BPO |
| `HTTP 403 this key is for …` | l’indicatif station du profil n’est pas celui de la clé |
| `no station callsign` | remplir **Préférences → Station** |

QRZ.com peut garder une image un court moment ; la page
`https://onair.f4bpo.com/<INDICATIF>` montre toujours l’état actuel.

## Chat OpsLog

Un salon de discussion commun à tous les utilisateurs d’OpsLog, sur le même
service que le badge.

1. **Préférences → Services externes → OPSLOG ON AIR.**
2. Cocher **Chat OpsLog avec tous les utilisateurs**. Aucune clé n’est
   nécessaire.
3. Un bouton globe apparaît dans l’en-tête ; il ouvre le panneau du chat et
   affiche le nombre de messages non lus.

Vous apparaissez sous l’**indicatif station** et le **nom d’opérateur** du
profil actif. Les messages sont gardés 7 jours. Les indicatifs abusifs sont
bannis du salon.

> ⚠️ **Hébergé sur le serveur personnel de F4BPO.** Le chat (comme le badge On
> Air) tourne sur un serveur personnel, fourni tel quel. Il peut être
> interrompu, modifié ou **arrêté à l’avenir** sans préavis. Ne comptez pas
> dessus pour quoi que ce soit d’important.

Le chat multi-opérateur d’un carnet MySQL partagé
([Multi-opérateur en direct](Multi-Operator-Live-Status-fr)) est une autre
chose et continue de fonctionner sans lui.

## Pour les événements multi-opérateurs

Un indicatif spécial avec plusieurs opérateurs sur un carnet partagé continue
d’utiliser le [Multi-opérateur en direct](Multi-Operator-Live-Status-fr), qui
liste tous les opérateurs en l’air.
