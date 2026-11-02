<p align="right"><a href="Screen-Orders">🇬🇧 English</a> · 🇫🇷 Français</p>

# Liste des commandes

L'écran d'accueil de l'application : une carte par commande de votre compte Tesla.

<p align="center"><img src="images/orders-fr.png" width="300" alt="Liste des commandes"></p>

## La carte de commande

| Élément | Signification |
|---|---|
| **Commande #…** | La référence de commande Tesla (`RN…`). |
| Modèle | Le modèle commandé, avec une image de votre configuration à droite. |
| **VIN** | Le numéro d'identification du véhicule, *inconnu* tant que Tesla n'en a pas attribué. |
| **Créneau** | La fenêtre de livraison donnée par Tesla, quand il y en a une (ex. *29 Nov – 29 Déc*). |
| Barre de progression | Les six étapes de la commande (voir ci-dessous). |
| **Mise à jour …** | La dernière récupération de la commande auprès de Tesla. |

Touchez une carte pour ouvrir le [détail de la commande](Ecran-Detail-commande).

### Les six étapes

*Commande passée* → *VIN attribué* → *Production terminée* → *Documents envoyés* → *Véhicule immatriculé* → *Livraison*.

* Un point **plein** est une étape franchie, avec sa date en dessous quand Tesla la donne.
* L'**anneau** est la prochaine étape ; la barre est remplie jusqu'à lui.
* Les points gris sont les étapes à venir.

> Tesla ne dit pas quand certaines de ces étapes ont lieu (*Production terminée*, *Documents envoyés*, *Véhicule immatriculé*) : Tostrr les déduit de ce que Tesla renvoie, elles peuvent donc arriver en avance ou en retard. L'application Tesla et votre conseiller Tesla restent la référence.

## Barre du haut

* **Actualiser** (↻) récupère vos commandes auprès de Tesla tout de suite. Pendant ce temps, une roue de chargement remplace l'icône. Pour ménager les serveurs de Tesla, deux actualisations doivent être espacées de **30 secondes** : entre-temps l'icône est grisée, et la toucher affiche *« Actualisation trop récente. Réessayez dans N s. »*
* **Réglages** (⚙) ouvre les [Réglages](Ecran-Reglages).

Ouvrir l'application ne lance pas de récupération : la liste montre le dernier état connu, tenu à jour par l'[actualisation en arrière-plan](Ecran-Reglages#actualisation-automatique) et par ce bouton.

## Autres états

* **« Récupération de vos commandes… »** : juste après la connexion, jusqu'à la fin de la première synchronisation.
* **« Aucune commande en cours. »** : Tesla n'a renvoyé aucune commande pour ce compte.
* **Une ligne d'erreur en rouge** au-dessus des cartes : la dernière actualisation a échoué (pas de réseau, Tesla indisponible…). Les cartes gardent le dernier état connu. Si Tesla a mis fin à la session, Tostrr revient à l'[écran de connexion](Connexion).

---

[Écrans](Ecrans) · Suite : [Détail d'une commande](Ecran-Detail-commande)
