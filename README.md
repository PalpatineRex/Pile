<p align="center"><img src="docs/banniere.png" alt="Pile" width="860"></p>

<p align="center"><b>English</b> · <a href="README_FR.md">Français</a></p>

# Pile

**What your battery is really doing, measured every second.**

Android shows a percentage and a lightning bolt. It doesn't tell you how many watts are going into the battery, whether the charger dropped out along the way, or how much the battery still holds after years of use. Pile measures all of it, continuously, and shows it in plain words.

| | |
|---|---|
| Platform | Android 8 and newer, phones and tablets · Windows 10 and newer · Linux with Python 3 (Steam Deck in Desktop Mode) |
| Price | itch.io: one payment for the full version · Google Play (coming soon): free demo, one single purchase unlocks the full version |
| Network | Android: no Internet permission. On a computer: nothing is sent anywhere. Nothing leaves the device |
| Language | English and French (follows the device language, switchable in the app) |
| Status | **Available on [itch.io](https://blancroc.itch.io/pile)** · Google Play coming soon |

## What it does

- **Real watts.** The power that actually goes into the battery, not the number printed on the charger.
- **Charging dropouts.** Plugged in doesn't mean charging: a loose contact and the battery drains while the lightning bolt stays on. Pile spots it within thirty seconds and warns you.
- **Charger test.** Two minutes of measurement, a clear verdict, and a ranking of your chargers and cables.
- **Find the right angle.** For a loose port: the watts in huge digits and a tone that rises with the power while you move the cable.
- **Real capacity.** Every charge is a measurement: the energy that went in, divided by the points gained, gives what the battery holds today.
- **Per-app usage.** The energy spent by each app over 24 hours, 3 days or 7 days.
- **Alerts.** Charged enough, plug it in, too hot, slow charging, charger no longer charging, standby drain.
- **Automation.** Pile reports every event to automation apps. Example: switch off a smart plug when the charge reaches 80%.

<p align="center"><img src="docs/onglets.jpg" alt="The five tabs of Pile" width="860"></p>

<p align="center">
<img src="docs/chargeurs.png" alt="Charger test and comparison" width="250">
<img src="docs/angle.png" alt="Find the right angle" width="250">
<img src="docs/sante.png" alt="Battery health" width="250">
</p>

## On your laptop too

<p align="center"><img src="docs/bureau.png" alt="Pile for Windows and Linux: the Now tab and the Charge tab" width="620"></p>

Laptops and handhelds run on a battery too. Pile for Windows and Linux shows the same screen in a small window of its own.

- **Measuring runs on its own.** Closing the window stops nothing, and measuring can start with your session.
- **Lid shut, handheld asleep.** On wake-up, Pile counts what the sleep cost and warns you when the machine drained while it was supposed to rest.
- **The same tools.** Real watts, charger test and ranking, real capacity, alerts.
- **What is different.** No per-app tab and no automation signals on a computer. Many laptops do not report the temperature of their battery: Pile then shows a dash instead of a made-up figure.

Windows: unzip the “Pile” folder and run Pile.exe. Linux and Steam Deck: unpack, then run `bash installer.sh` (Python 3, and a Chromium-family browser for the window).

## Free demo and full version

Pile measures from the moment it is installed. When you unlock, your history is already there.

| Free demo | Full version adds |
|---|---|
| The live measurement screen, including “find the right angle” | Charger test, charger names and comparison |
| The current charge and its curve | History of charges and discharges |
| “Charged enough” and “plug it in” alerts | Battery health and per-app usage |
| | Heat, slow charging, charger dropout and standby drain alerts, optional alarm sound |
| | Guided gauge recalibration, automation signals |

One purchase, no subscription.

## Manual and privacy

- [User manual (PDF, in French, 12 pages)](docs/Pile-notice.pdf)
- [Privacy policy](https://blancroc.com/pile/privacy.html): Pile collects nothing.

## Honest limits

- Figures are only as good as the device's current sensor.
- Pile does not stop charging by itself: it warns you, or signals an automation app that can.
- Per-app usage is an estimate: an app working in the background is counted on the one on screen.

## About this repository

This repository holds the presentation of Pile and its manual. The source code is not public.

## Blancroc

<a href="https://blancroc.com"><img src="docs/blancroc.png" alt="Blancroc" width="240"></a>

Pile is a Blancroc app.

- Website: https://blancroc.com
- Community: [Discord](https://discord.gg/tFtcVfzFg)
- Contact: [Telegram](https://t.me/PalpatineRex)
- Support: [buy me a coffee](https://buymeacoffee.com/QUH919T4xr)

© 2026 Blancroc. All rights reserved.
