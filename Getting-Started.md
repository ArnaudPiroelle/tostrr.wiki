<p align="right">🇬🇧 English · <a href="Prise-en-main">🇫🇷 Français</a></p>

# Getting started

## What you need

* An **Android phone** running Android 8.0 or later.
* A **Tesla account** with at least one order.

No Tesla developer account, API key, server or subscription is needed.

## 1. Download the APK

Tostrr isn't on the Play Store. Each version is published as a signed APK on the project's [Releases](https://github.com/ArnaudPiroelle/tostrr/releases) page.

On your phone, open the [latest release](https://github.com/ArnaudPiroelle/tostrr/releases/latest) and download `tostrr-<version>.apk` from its **Assets**.

## 2. Install it

Open the downloaded file, from the browser's download notification or from the **Files** app (*Downloads*).

> The screenshots below come from a phone set to French; the dialogs are Android's own and look the same in English.

**Allow the source, once.** The first time you install an APK from your browser or file manager, Android asks you to allow it: tap **Settings**, turn on **Allow from this source**, then go back. Depending on the Android version, a warning follows that apps from unknown sources can harm your phone: tap **Continue**.

<p align="center"><img src="images/install-warning.png" width="360" alt="Unknown app warning"></p>

**Install.** Android shows the app's name and icon: tap **Install**.

<p align="center"><img src="images/install-dialog.png" width="360" alt="Install this app?"></p>

**Google Play Protect.** As Tostrr doesn't come from the Play Store, Play Protect doesn't know it yet and recommends a scan. Either tap **Scan app** (the APK is sent to Google, the install continues once the scan is done), or open **More details** and tap **Install without scanning**.

<p align="center"><img src="images/install-play-protect.png" width="360" alt="Play Protect: app scan recommended"></p>

**Done.** Tap **Open**.

<p align="center"><img src="images/install-done.png" width="360" alt="App installed"></p>

## 3. First launch

Tostrr opens on its sign-in screen: follow [Signing in](Signing-In).

Right after signing in, Tostrr asks for two things, once:

| Prompt | Why |
|---|---|
| **Allow notifications** (Android 13 and later) | Without it you get no notification at all: steps, changes, reminders, sync problems. You can still grant it later in the phone's settings, under *Apps → Tostrr → Notifications*. |
| **Let the app always run in the background** (battery optimisation) | Otherwise Android may postpone the background sync for hours, and the widgets and notifications fall behind. Tostrr only asks once; if you refuse, you can change it in *Apps → Tostrr → Battery*. |

Your orders appear on the [Orders list](Screen-Orders) as soon as the first sync ends.

## Updating

Download the new APK from the [Releases](https://github.com/ArnaudPiroelle/tostrr/releases) page and install it the same way: it installs over the previous version and keeps your session, orders, history and settings.

> Every release is signed with the same key, so an update always installs over the previous one. A build you made yourself from the sources is signed with your own debug key: uninstall it before installing a release (you will have to sign in again).

---

Next: [Signing in](Signing-In)
