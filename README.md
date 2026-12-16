# Osmosi — farmer app prototype

**Water Made Clear.** An interactive concept prototype of a mobile app for farmers in an irrigation consortium. It shows when the farmer's next water turn is, how much water is expected this season, how much has arrived, and how dry the soil is, using a water monitor on the canal bank and soil probes in the field.

**Live prototype:** https://antonellarattini.github.io/osmosi-prototype/

## What you can try

- Tap the splash screen and go through onboarding (verify your plot, then see your installed devices)
- Swipe between the five tabs, or use the tab bar: **Home**, **Water** (availability, usage and turns), **Soil** (moisture map and probes), **Inbox** and **Profile**
- Open the weather card on Home, and the "Ask the app" assistant from the Inbox
- Switch the water availability scenario (Normal, Watch, Medium scarcity, Severe) from the panel beside the phone

On a phone, the page opens straight into the app at full screen. On a computer, it shows the app in a phone frame beside a short description and the scenario controls.

URL options: `?start=home` skips onboarding, and `?availability=severe` (or `normal`, `watch`, `medium`) sets the scenario.

## About

This is a design concept, not an official product of Consorzio Est Ticino Villoresi or any other organisation. Farmers, plots and figures shown are illustrative.

The whole prototype is one self-contained `index.html` with no build step or dependencies (it loads the Bricolage Grotesque font from Google Fonts).
