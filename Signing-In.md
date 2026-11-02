<p align="right">🇬🇧 English · <a href="Connexion">🇫🇷 Français</a></p>

# Signing in

Tostrr signs in to your Tesla account the way the Tesla app does: on **Tesla's own sign-in page**, in a browser tab. Tostrr never sees your password; Tesla hands it back a code that Tostrr exchanges for tokens, kept **encrypted on your phone** (Android Keystore).

<p align="center"><img src="images/login-en.png" width="280" alt="Sign-in screen"></p>

## The usual flow

1. Tap **Sign in with Tesla**. Tesla's sign-in page opens in a browser tab over the app.
2. Sign in as usual: email, password, then the two-factor code if your account has one. If the browser already has a Tesla session, Tesla may skip this and go straight to step 3.
3. Tesla redirects the tab to an address starting with `tesla://auth/callback?code=…`. Android hands that address to Tostrr, the tab closes and Tostrr opens your session.
4. Tostrr fetches your orders straight away and shows the [Orders list](Screen-Orders).

The session is then renewed in the background. If Tesla ends it (password changed, session revoked…), Tostrr sends a *Sync problems* notification and comes back to this screen so you can sign in again.

## When the Tesla app is installed

The redirect address starts with `tesla://`, and the **Tesla app also answers `tesla://` addresses**. When both apps are installed, Android doesn't know which one should get it and asks you:

<p align="center"><img src="images/login-chooser.png" width="360" alt="Android's app chooser"></p>

<sub>Android's chooser, here on a phone set to French (“Open with Tostrr”, “Just once”, “Always”, “Use a different app”). With the Tesla app installed, the second entry is Tesla.</sub>

* Pick **Tostrr**, then **Just once**. The sign-in finishes as in the usual flow.
* Prefer **Just once** to **Always**: with *Always*, every `tesla://` link would open Tostrr instead of the Tesla app.
* If you picked the **Tesla app** by mistake, the code went to it and is lost for Tostrr: go back to Tostrr and tap **Sign in with Tesla** again.
* If Android doesn't ask any more and always opens the Tesla app (it was chosen with *Always*), either clear that choice in the phone's settings (*Apps → Tesla → Open by default → Clear defaults*, the wording varies between phones), or use the manual fallback below.

## When the redirect doesn't work

Some browsers, or a Tesla app set as default, keep Tostrr from receiving the redirect: the tab stays open on an error such as *“page not found”* or *“can't open this page”*, with an address that starts with `tesla://auth/callback`. The sign-in has worked; only the hand-over to the app failed. You can finish it by hand:

1. In that tab, tap the address bar and **copy the whole address**: `tesla://auth/callback?code=…&state=…`.
2. Go back to Tostrr (close the tab, or switch apps).
3. Tap **Redirect not working?** under the sign-in button.
4. Paste the address in the field and tap **Confirm**.

<p align="center"><img src="images/login-paste-en.png" width="280" alt="Paste the redirect URL"></p>

Things to know:

* Paste the address from your **latest** tap on *Sign in with Tesla*. Each attempt has its own security code (the `state` in the address); an address from an older attempt is refused with *“Invalid OAuth state, start signing in again.”*
* Paste it **right away**: Tesla's code is short-lived and can only be used once. If it has expired, tap *Sign in with Tesla* again and paste the new address.
* *“No authorisation code in the URL.”* means the address was cut: copy it again in full.

## Signing out

Sign out from the [Settings](Screen-Settings#tesla-account). Tostrr then removes your tokens, account details, cached orders and their history from the phone.

---

Previous: [Getting started](Getting-Started) · Next: [Screens](Screens)
