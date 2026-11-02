<p align="right"><a href="Getting-Started">🇬🇧 English</a> · 🇫🇷 Français</p>

# Prise en main

## Ce qu'il vous faut

* Un **téléphone Android** sous Android 8.0 ou plus récent.
* Un **compte Tesla** avec au moins une commande.

Pas besoin de compte développeur Tesla, de clé d'API, de serveur ni d'abonnement.

## 1. Télécharger l'APK

Tostrr n'est pas sur le Play Store. Chaque version est publiée sous forme d'APK signé sur la page [Releases](https://github.com/ArnaudPiroelle/tostrr/releases) du projet.

Sur votre téléphone, ouvrez la [dernière version](https://github.com/ArnaudPiroelle/tostrr/releases/latest) et téléchargez `tostrr-<version>.apk` dans ses **Assets**.

## 2. L'installer

Ouvrez le fichier téléchargé, depuis la notification de téléchargement du navigateur ou depuis l'application **Fichiers** (*Téléchargements*).

**Autoriser la source, une fois.** La première fois que vous installez un APK depuis votre navigateur ou votre gestionnaire de fichiers, Android vous demande de l'autoriser : touchez **Paramètres**, activez **Autoriser cette source**, puis revenez. Selon la version d'Android, un avertissement rappelle ensuite que les applications inconnues peuvent nuire au téléphone : touchez **Continuer**.

<p align="center"><img src="images/install-warning.png" width="360" alt="Avertissement application inconnue"></p>

**Installer.** Android affiche le nom et l'icône de l'application : touchez **Installer**.

<p align="center"><img src="images/install-dialog.png" width="360" alt="Installer cette application ?"></p>

**Google Play Protect.** Comme Tostrr ne vient pas du Play Store, Play Protect ne la connaît pas encore et recommande une analyse. Touchez **Analyser l'appli** (l'APK est envoyé à Google, l'installation reprend une fois l'analyse faite), ou ouvrez **Plus de détails** et touchez **Installer sans analyser**.

<p align="center"><img src="images/install-play-protect.png" width="360" alt="Play Protect : analyse d'appli recommandée"></p>

**C'est installé.** Touchez **Ouvrir**.

<p align="center"><img src="images/install-done.png" width="360" alt="Application installée"></p>

## 3. Premier lancement

Tostrr s'ouvre sur son écran de connexion : suivez [Connexion](Connexion).

Juste après la connexion, Tostrr demande deux choses, une seule fois :

| Demande | Pourquoi |
|---|---|
| **Autoriser les notifications** (Android 13 et plus) | Sans elle, aucune notification : étapes, changements, rappels, problèmes de synchro. Vous pourrez l'accorder plus tard dans les paramètres du téléphone, *Applications → Tostrr → Notifications*. |
| **Laisser l'application s'exécuter en arrière-plan** (optimisation de la batterie) | Sinon Android peut repousser la synchronisation en arrière-plan de plusieurs heures, et les widgets comme les notifications prennent du retard. Tostrr ne le demande qu'une fois ; si vous refusez, vous pouvez le changer dans *Applications → Tostrr → Batterie*. |

Vos commandes apparaissent dans la [liste des commandes](Ecran-Commandes) dès la fin de la première synchronisation.

## Mettre à jour

Téléchargez le nouvel APK sur la page [Releases](https://github.com/ArnaudPiroelle/tostrr/releases) et installez-le de la même façon : il s'installe par-dessus la version précédente et garde votre session, vos commandes, l'historique et vos réglages.

> Toutes les versions publiées sont signées avec la même clé, une mise à jour s'installe donc toujours par-dessus la précédente. Une version que vous avez compilée vous-même est signée avec votre propre clé de debug : désinstallez-la avant d'installer une version publiée (il faudra vous reconnecter).

---

Suite : [Connexion](Connexion)
