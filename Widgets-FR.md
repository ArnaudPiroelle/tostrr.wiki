<p align="right"><a href="Widgets">🇬🇧 English</a> · 🇫🇷 Français</p>

# Widgets

Tostrr propose deux widgets pour l'écran d'accueil : le **widget de commande**, une copie de la carte de commande, et le **compte à rebours**, le nombre de jours avant la livraison.

<p align="center">
  <img src="images/widget-order-dark.png" width="420" alt="Widget de commande, thème sombre">
  <img src="images/widget-countdown-dark.png" width="190" alt="Compte à rebours, thème sombre">
</p>
<p align="center">
  <img src="images/widget-order-light.png" width="420" alt="Widget de commande, thème clair">
  <img src="images/widget-countdown-light.png" width="190" alt="Compte à rebours, thème clair">
</p>

<sub>Les images d'aperçu des widgets.</sub>

## Ajouter un widget

1. Appuyez longuement sur un espace libre de l'écran d'accueil et choisissez **Widgets**.
2. Cherchez **Tostrr** (ou tapez-le dans le champ de recherche) et ouvrez-le : les deux widgets sont listés.
3. Faites glisser celui que vous voulez sur l'écran d'accueil.
4. **Quelle commande afficher ?** Si votre compte a plusieurs commandes, Tostrr les liste (modèle, référence, VIN) : touchez celle que ce widget doit suivre. Avec une seule commande, elle est choisie pour vous et cette étape est sautée. Quitter cet écran par retour annule le widget.

<p align="center"><img src="images/widgets-picker.png" width="300" alt="Les widgets de Tostrr dans la liste des widgets"></p>

Connectez-vous d'abord à Tostrr : avant cela, il n'y a aucune commande à choisir (*« Aucune commande pour le moment. Ouvrez Tostrr et connectez-vous. »*).

Chaque widget suit sa propre commande : vous pouvez en placer un par commande. Pour suivre une autre commande plus tard, retirez le widget et ajoutez-le à nouveau, ou, sur les lanceurs qui le proposent, appuyez longuement sur le widget et ouvrez ses réglages (*Reconfigurer*).

## Widget de commande

La carte de la [liste des commandes](Ecran-Commandes), sur votre écran d'accueil : référence, modèle, VIN, fenêtre de livraison (*Créneau*), l'image de votre voiture, les six étapes et l'heure de la dernière mise à jour.

* Taille par défaut 4 × 2 cases ; il se redimensionne dans les deux sens, et le texte comme l'image s'adaptent.
* **Touchez-le** pour ouvrir le [détail](Ecran-Detail-commande) de la commande.

## Compte à rebours

Le nombre de jours avant la livraison, en grand, avec l'unité à côté.

* Taille par défaut 2 × 1 cases, redimensionnable.
* **Touchez-le** pour ouvrir le [détail](Ecran-Detail-commande) de la commande.

Ce qu'il compte dépend de ce que Tesla a fourni :

| Situation | Affiche | Exemple |
|---|---|---|
| Un **rendez-vous** de livraison est fixé | Les jours jusqu'au rendez-vous | **27** jours |
| … le jour même | | **Jour J** |
| … après le jour | Les jours depuis le rendez-vous | **J+2** |
| Seulement une **fenêtre de livraison**, pas encore ouverte | Les jours jusqu'à son premier jour | **12** jours |
| Dans la fenêtre, sans rendez-vous | *Jour 1* le premier jour, puis les jours depuis son ouverture | **Jour 1**, **+5** |
| Fenêtre terminée, toujours sans rendez-vous | Les jours depuis son dernier jour | **+3** j de retard |
| Ni rendez-vous ni fenêtre | Un tiret | **—** |

## Quand sont-ils mis à jour ?

Les widgets sont redessinés **après chaque synchronisation** de vos commandes, par l'[actualisation en arrière-plan](Ecran-Reglages#actualisation-automatique) ou le bouton *Actualiser*, et quand vous changez de thème. Ils ne récupèrent rien eux-mêmes : avec l'actualisation en arrière-plan désactivée, ils ne bougent que lorsque vous actualisez dans l'application.

## Thème

Les widgets reprennent les couleurs de l'application et suivent le [réglage du thème](Ecran-Reglages#apparence) : *Clair* ou *Sombre* l'impose, *Auto* les laisse changer avec le mode du téléphone.

## Dépannage

| Symptôme | Que faire |
|---|---|
| **« Aucune commande, ouvrez Tostrr »** | Vous êtes déconnecté, ou Tesla n'a renvoyé aucune commande. Ouvrez Tostrr et connectez-vous. |
| Le widget affiche une autre commande que celle choisie | La commande choisie n'est plus sur le compte : le widget se rabat sur la première commande. Choisissez à nouveau (voir *Ajouter un widget*). |
| Le widget n'est pas mis à jour pendant des heures | Vérifiez que *Actualiser en arrière-plan* est activé et que Tostrr est exempté de l'optimisation de la batterie (*Applications → Tostrr → Batterie*). Certains téléphones arrêtent aussi les applications en arrière-plan de façon agressive. |
| Les widgets sont vides après un arrêt forcé de Tostrr | Android réinitialise les widgets d'une application quand on la force à s'arrêter. Ouvrez Tostrr, ou retirez et ajoutez à nouveau les widgets. |
