<p align="right">🇬🇧 English · <a href="Widgets-FR">🇫🇷 Français</a></p>

# Widgets

Tostrr has two home-screen widgets: the **order widget**, a copy of the order card, and the **countdown widget**, the number of days to delivery.

<p align="center">
  <img src="images/widget-order-dark.png" width="420" alt="Order widget, dark">
  <img src="images/widget-countdown-dark.png" width="190" alt="Countdown widget, dark">
</p>
<p align="center">
  <img src="images/widget-order-light.png" width="420" alt="Order widget, light">
  <img src="images/widget-countdown-light.png" width="190" alt="Countdown widget, light">
</p>

<sub>The widgets' preview images, drawn in French.</sub>

## Adding a widget

1. Long-press an empty spot of the home screen and choose **Widgets**.
2. Look for **Tostrr** (or type it in the search field) and open it: both widgets are listed.
3. Drag the one you want onto the home screen.
4. **Which order to show?** If your account has several orders, Tostrr lists them (model, reference, VIN): tap the one this widget should follow. With a single order, it is picked for you and this step is skipped. Backing out of this screen cancels the widget.

<p align="center"><img src="images/widgets-picker.png" width="300" alt="Tostrr's widgets in the widget list"></p>

Sign in to Tostrr first: before that there is no order to choose (*“No order yet. Open Tostrr and sign in.”*).

Each widget follows its own order, so you can place one per order. To follow another order later, remove the widget and add it again, or, on launchers that offer it, long-press the widget and choose its settings (*Reconfigure*).

## Order widget

The order card from the [Orders list](Screen-Orders), on your home screen: reference, model, VIN, delivery window (*Slot*), the picture of your car, the six steps and the time of the last update.

* Default size 4 × 2 cells; it can be resized in both directions, and the text and picture grow or shrink with it.
* **Tap** it to open the order's [detail](Screen-Order-Detail).

## Countdown widget

The number of days to delivery, in big, with the unit next to it.

* Default size 2 × 1 cells, resizable.
* **Tap** it to open the order's [detail](Screen-Order-Detail).

What it counts depends on what Tesla has given:

| Situation | Shows | Example |
|---|---|---|
| A delivery **appointment** is set | Days until the appointment | **27** days |
| … on the day | | **D-Day** |
| … after the day | Days since the appointment | **D+2** |
| Only a **delivery window**, not open yet | Days until its first day | **12** days |
| Inside the window, no appointment | *Day 1* on the first day, then the days since it opened | **Day 1**, **+5** |
| The window is over, still no appointment | Days since its last day | **+3** d late |
| Neither appointment nor window | A dash | **—** |

## When are they updated?

The widgets are redrawn **after each sync** of your orders, from the [background refresh](Screen-Settings#automatic-refresh) or the *Refresh* button, and when you change the theme. They don't fetch anything themselves: with the background refresh off, they only move when you refresh in the app.

## Theme

The widgets use the app's colours and follow the [theme setting](Screen-Settings#appearance): *Light* or *Dark* forces it, *Auto* lets them switch with the phone's mode.

## Troubleshooting

| Symptom | What to do |
|---|---|
| **“No order, open Tostrr”** | You are signed out, or Tesla returned no order. Open Tostrr and sign in. |
| The widget shows another order than the one chosen | The chosen order is no longer on the account: the widget falls back to the first order. Choose again (see *Adding a widget*). |
| The widget isn't updated for hours | Check that *Refresh in the background* is on, and that Tostrr is exempt from battery optimisation (*Apps → Tostrr → Battery*). Some phones also stop background apps aggressively. |
| The widgets went blank after Tostrr was force-stopped | Android resets an app's widgets when it is force-stopped. Open Tostrr, or remove and add the widgets again. |
