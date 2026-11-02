<p align="right"><a href="Signing-In">🇬🇧 English</a> · 🇫🇷 Français</p>

# Connexion

Tostrr se connecte à votre compte Tesla comme le fait l'application Tesla : sur **la page de connexion de Tesla**, dans un onglet de navigateur. Tostrr ne voit jamais votre mot de passe ; Tesla lui renvoie un code que Tostrr échange contre des jetons, conservés **chiffrés sur votre téléphone** (Android Keystore).

<p align="center"><img src="images/login-fr.png" width="280" alt="Écran de connexion"></p>

## Le parcours normal

1. Touchez **Se connecter avec Tesla**. La page de connexion de Tesla s'ouvre dans un onglet par-dessus l'application.
2. Connectez-vous comme d'habitude : e-mail, mot de passe, puis le code de double authentification si votre compte en a un. Si le navigateur a déjà une session Tesla, Tesla peut sauter cette étape et passer directement à la suivante.
3. Tesla redirige l'onglet vers une adresse qui commence par `tesla://auth/callback?code=…`. Android transmet cette adresse à Tostrr, l'onglet se ferme et Tostrr ouvre votre session.
4. Tostrr récupère aussitôt vos commandes et affiche la [liste des commandes](Ecran-Commandes).

La session est ensuite renouvelée en arrière-plan. Si Tesla y met fin (mot de passe changé, session révoquée…), Tostrr envoie une notification *Problèmes de synchronisation* et revient sur cet écran pour que vous vous reconnectiez.

## Quand l'application Tesla est installée

L'adresse de redirection commence par `tesla://`, et **l'application Tesla répond elle aussi aux adresses `tesla://`**. Quand les deux applications sont installées, Android ne sait pas laquelle doit la recevoir et vous demande de choisir :

<p align="center"><img src="images/login-chooser.png" width="360" alt="Choix de l'application par Android"></p>

<sub>Le sélecteur d'Android. Avec l'application Tesla installée, la seconde entrée est Tesla.</sub>

* Choisissez **Tostrr**, puis **Une seule fois**. La connexion se termine comme dans le parcours normal.
* Préférez **Une seule fois** à **Toujours** : avec *Toujours*, tous les liens `tesla://` ouvriraient Tostrr au lieu de l'application Tesla.
* Si vous avez choisi l'**application Tesla** par erreur, le code lui a été transmis et Tostrr ne peut plus s'en servir : revenez dans Tostrr et touchez à nouveau **Se connecter avec Tesla**.
* Si Android ne pose plus la question et ouvre toujours l'application Tesla (elle a été choisie avec *Toujours*), effacez ce choix dans les paramètres du téléphone (*Applications → Tesla → Ouvrir par défaut → Effacer les valeurs par défaut*, le libellé varie selon les téléphones), ou utilisez la solution manuelle ci-dessous.

## Quand la redirection ne fonctionne pas

Certains navigateurs, ou une application Tesla réglée par défaut, empêchent Tostrr de recevoir la redirection : l'onglet reste ouvert sur une erreur du type *« page introuvable »* ou *« impossible d'ouvrir cette page »*, avec une adresse qui commence par `tesla://auth/callback`. La connexion a réussi ; seul le retour vers l'application a échoué. Vous pouvez le terminer à la main :

1. Dans cet onglet, touchez la barre d'adresse et **copiez l'adresse entière** : `tesla://auth/callback?code=…&state=…`.
2. Revenez dans Tostrr (fermez l'onglet ou changez d'application).
3. Touchez **La redirection ne fonctionne pas ?** sous le bouton de connexion.
4. Collez l'adresse dans le champ et touchez **Valider**.

<p align="center"><img src="images/login-paste-fr.png" width="280" alt="Coller l'URL de redirection"></p>

À savoir :

* Collez l'adresse issue de votre **dernier** appui sur *Se connecter avec Tesla*. Chaque tentative a son propre code de sécurité (le `state` de l'adresse) ; une adresse d'une tentative précédente est refusée avec *« État OAuth invalide, relancez la connexion. »*
* Collez-la **tout de suite** : le code de Tesla expire vite et ne sert qu'une fois. S'il a expiré, touchez à nouveau *Se connecter avec Tesla* et collez la nouvelle adresse.
* *« Aucun code d’autorisation dans l’URL. »* signifie que l'adresse a été tronquée : copiez-la à nouveau en entier.

## Se déconnecter

La déconnexion se fait dans les [Réglages](Ecran-Reglages#compte-tesla). Tostrr supprime alors du téléphone vos jetons, les informations du compte, les commandes en cache et leur historique.

---

Précédent : [Prise en main](Prise-en-main) · Suite : [Écrans](Ecrans)
