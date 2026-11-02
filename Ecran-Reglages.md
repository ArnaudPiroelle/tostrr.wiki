<p align="right"><a href="Screen-Settings">🇬🇧 English</a> · 🇫🇷 Français</p>

# Réglages

S'ouvrent avec le bouton **⚙** de la [liste des commandes](Ecran-Commandes). Chaque changement s'applique immédiatement.

<p align="center">
  <img src="images/settings-top-fr.png" width="280" alt="Réglages, haut">
  <img src="images/settings-notifications-fr.png" width="280" alt="Réglages, notifications">
</p>

## Compte Tesla

Votre nom et votre photo, tels que sur votre compte Tesla (actualisés à chaque ouverture des réglages, quand Tesla les fournit).

**Se déconnecter** demande confirmation, puis :

* supprime du téléphone vos jetons Tesla, le nom et la photo du compte, les commandes en cache et leur historique des modifications ;
* arrête l'actualisation en arrière-plan ;
* vous ramène à l'[écran de connexion](Connexion).

<p align="center"><img src="images/settings-signout-fr.png" width="280" alt="Se déconnecter ?"></p>

Une nouvelle connexion plus tard repart d'un historique vide, à partir de la première synchronisation.

## Apparence

**Thème** : *Auto*, *Clair* ou *Sombre*.

| Choix | Effet |
|---|---|
| **Auto** (par défaut) | Suit le mode clair ou sombre du téléphone, et change avec lui. |
| **Clair** / **Sombre** | Toujours ce thème, quel que soit le mode du téléphone. |

Le choix s'applique à l'application, à ses barres d'état et de navigation, et aux [widgets](Widgets-FR), redessinés aussitôt.

## Actualisation automatique

| Réglage | Effet |
|---|---|
| **Actualiser en arrière-plan** (activé par défaut) | **Activé** : Tostrr récupère vos commandes régulièrement, même application fermée, à la fréquence ci-dessous. C'est ce qui tient les widgets à jour et envoie les notifications. **Désactivé** : les commandes ne sont récupérées que lorsque vous touchez *Actualiser* dans l'application. Entre-temps, widgets et notifications restent en l'état. |
| **Fréquence** | Délai entre deux récupérations : *toutes les 15 minutes* (par défaut), *30 minutes*, *heures*, *2 heures* ou *6 heures*. Grisée tant que l'actualisation en arrière-plan est désactivée. |

<p align="center"><img src="images/settings-frequency-fr.png" width="280" alt="Fréquence"></p>

À savoir :

* 15 minutes est l'intervalle le plus court qu'Android autorise pour un travail en arrière-plan.
* Android choisit le moment exact : il peut retarder une récupération quand le téléphone est en veille ou économise la batterie. Exempter Tostrr de l'optimisation de la batterie (demandé une fois après la connexion, voir [Prise en main](Prise-en-main#3-premier-lancement)) limite ces retards.
* Un intervalle plus long, c'est moins de requêtes vers Tesla et un peu moins de batterie, mais les nouvelles arrivent plus tard.
* Une récupération qui échoue (pas de réseau, Tesla indisponible) est retentée plus tard. Si aucune ne réussit pendant un moment, la notification *Problèmes de synchronisation* vous prévient.

## Notifications

Un interrupteur par type de notification, tous activés par défaut. Chaque type est aussi un canal de notification Android : vous pouvez en changer le son, la vibration ou l'importance dans les paramètres du téléphone (*Applications → Tostrr → Notifications*).

| Interrupteur | Quand il vous prévient |
|---|---|
| **Avancement de la commande** | Une étape est franchie (ou, rarement, annulée), la configuration change, ou une nouvelle fenêtre de livraison apparaît. |
| **Changements de la commande** | Le rendez-vous est fixé, déplacé ou annulé ; le VIN ou la plaque change ; la date d'arrivée ou d'immatriculation prévue bouge ; la facture finale est prête ou le paiement final est reçu. |
| **Rappels de livraison** | Trois jours avant votre rendez-vous, puis la veille, avec ce qu'il faut apporter : pièce d'identité, assurance, paiement final s'il reste dû. |
| **Mises à jour mineures** | Tesla a changé quelque chose qu'aucune autre notification ne couvre ; liste les champs. |
| **Résumé quotidien** | Une fois par jour, après 9 h, quand quelque chose a changé : « 3 changements dans 2 commandes ». |
| **Problèmes de synchronisation** | La connexion Tesla a expiré, ou aucune synchronisation n'a réussi depuis un moment. |

À savoir :

* Les notifications naissent des synchronisations : avec l'[actualisation en arrière-plan](#actualisation-automatique) désactivée, vous ne les recevez qu'après une actualisation manuelle.
* Désactiver un type ne met pas ses nouvelles en attente : en le réactivant, vous ne recevrez pas les notifications manquées entre-temps (un rappel ou un résumé sauté pendant ce temps n'est pas envoyé plus tard).
* L'historique des modifications du [détail de la commande](Ecran-Detail-commande) enregistre tous les changements, quels que soient ces interrupteurs.
* Sur Android 13 et plus, rien ne s'affiche si les notifications de Tostrr sont refusées dans les paramètres du téléphone.

---

Précédent : [Détail d'une commande](Ecran-Detail-commande) · Suite : [Widgets](Widgets-FR)
