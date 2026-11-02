<p align="right">🇬🇧 English · <a href="Ecran-Reglages">🇫🇷 Français</a></p>

# Settings

Opened with the **⚙** button of the [Orders list](Screen-Orders). Every change applies at once.

<p align="center">
  <img src="images/settings-top-en.png" width="280" alt="Settings, top">
  <img src="images/settings-notifications-en.png" width="280" alt="Settings, notifications">
</p>

## Tesla account

Your name and picture, as on your Tesla account (refreshed each time you open the settings, when Tesla gives them).

**Sign out** asks for confirmation, then:

* removes your Tesla tokens, your account name and picture, your cached orders and their change history from the phone;
* stops the background refresh;
* brings you back to the [sign-in screen](Signing-In).

<p align="center"><img src="images/settings-signout-en.png" width="280" alt="Sign out?"></p>

Signing in again later starts a new history from the first sync.

## Appearance

**Theme**: *Auto*, *Light* or *Dark*.

| Choice | Effect |
|---|---|
| **Auto** (default) | Follows the phone's light or dark mode, and switches with it. |
| **Light** / **Dark** | Always that theme, whatever the phone's mode. |

The choice applies to the app, its status and navigation bars, and the [widgets](Widgets), which are redrawn right away.

## Automatic refresh

| Setting | Effect |
|---|---|
| **Refresh in the background** (on by default) | **On**: Tostrr fetches your orders regularly, even with the app closed, at the frequency below. That's what keeps the widgets up to date and sends the notifications. **Off**: orders are only fetched when you tap *Refresh* in the app. Widgets and notifications stay as they are in the meantime. |
| **Frequency** | Time between two fetches: *every 15 minutes* (default), *30 minutes*, *hour*, *2 hours* or *6 hours*. Greyed out while the background refresh is off. |

<p align="center"><img src="images/settings-frequency-en.png" width="280" alt="Frequency"></p>

Good to know:

* 15 minutes is the shortest interval Android allows for background work.
* Android decides the exact moment: it can delay a fetch when the phone is asleep or saving battery. Exempting Tostrr from battery optimisation (asked once after sign-in, see [Getting started](Getting-Started#3-first-launch)) keeps the delays short.
* A longer interval means fewer requests to Tesla and a bit less battery, but news reaches you later.
* A fetch that fails (no network, Tesla unavailable) is retried later. If none succeeds for a while, the *Sync problems* notification tells you.

## Notifications

One switch per kind of notification, all on by default. Each kind is also an Android notification channel, so you can change its sound, vibration or importance in the phone's settings (*Apps → Tostrr → Notifications*).

| Switch | When it notifies you |
|---|---|
| **Order progress** | A step is done (or, rarely, undone), the configuration changes, or a new delivery window appears. |
| **Order changes** | The appointment is set, moved or cancelled; the VIN or plate changes; the expected arrival or registration date moves; the final invoice is ready or the final payment is received. |
| **Delivery reminders** | Three days before your appointment, then the day before, with what to bring: ID, insurance, final payment if still due. |
| **Minor updates** | Tesla changed something no other notification covers; lists the fields. |
| **Daily summary** | Once a day, after 9:00, when something changed: “3 changes in 2 orders”. |
| **Sync problems** | The Tesla sign-in expired, or no sync has succeeded for a while. |

Good to know:

* Notifications come from the syncs: with the [background refresh](#automatic-refresh) off, you only get them after a manual refresh.
* Turning a kind off doesn't hold its news back: when you turn it on again, you won't get the notifications missed in between (a reminder or summary skipped while off is not sent later).
* The change history in the [Order detail](Screen-Order-Detail) records every change, whatever these switches say.
* On Android 13 and later, nothing is shown if notifications are refused for Tostrr in the phone's settings.

---

Previous: [Order detail](Screen-Order-Detail) · Next: [Widgets](Widgets)
