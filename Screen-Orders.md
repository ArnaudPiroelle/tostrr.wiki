<p align="right">🇬🇧 English · <a href="Ecran-Commandes">🇫🇷 Français</a></p>

# Orders list

The home screen of the app: one card per order of your Tesla account.

<p align="center"><img src="images/orders-en.png" width="300" alt="Orders list"></p>

## The order card

| Part | Meaning |
|---|---|
| **Order #…** | Tesla's order reference (`RN…`). |
| Model | The model ordered, with a picture of your configuration on the right. |
| **VIN** | The vehicle identification number, *unknown* until Tesla assigns one. |
| **Slot** | The delivery window Tesla gives, when there is one (e.g. *29 Nov – 29 Dec*). |
| Progress bar | The six steps of the order (see below). |
| **Updated …** | When the order was last fetched from Tesla. |

Tap a card to open the [Order detail](Screen-Order-Detail).

### The six steps

*Order placed* → *VIN assigned* → *Production finished* → *Documents sent* → *Vehicle registered* → *Delivery*.

* A **filled** dot is a step that is done, with its date underneath when Tesla gives one.
* The **ring** is the next step to come; the bar is filled up to it.
* Grey dots are the steps still ahead.

> Tesla doesn't say when some of these steps happen (*Production finished*, *Documents sent*, *Vehicle registered*): Tostrr deduces them from what Tesla returns, so they can come early or late. The Tesla app and your Tesla advisor remain the reference.

## Top bar

* **Refresh** (↻) fetches your orders from Tesla now. While it runs, a spinner replaces the icon. To spare Tesla's servers, two refreshes must be **30 seconds apart**: during that time the icon is dimmed, and tapping it shows *“Refreshed too recently. Try again in N s.”*
* **Settings** (⚙) opens the [Settings](Screen-Settings).

Opening the app doesn't trigger a fetch: the list shows the last known state, kept up to date by the [background refresh](Screen-Settings#automatic-refresh) and by this button.

## Other states

* **“Fetching your orders…”**: right after signing in, until the first sync ends.
* **“No order in progress.”**: Tesla returned no order for this account.
* **An error line in red** above the cards: the last refresh failed (no network, Tesla unavailable…). The cards still show the last known state. If Tesla ended the session, Tostrr goes back to the [sign-in screen](Signing-In).

---

[Screens](Screens) · Next: [Order detail](Screen-Order-Detail)
