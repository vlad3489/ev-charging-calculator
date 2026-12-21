# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Range labels above the battery gauge: km for 0% → current charge, current → 80% and
  80% → 100% (merged into current → 100% from 80% up). Labels stay inside the card and
  stack in two rows when they would overlap.
- Bracket below the gauge with the km added from current to target charge: accent-coloured
  lines go down from the current and target charge to a label right under the scale.
- Second bracket from 0% to the target charge, labelled "Total range at X%" with the km
  below it.
- Bracket lines are dotted like the 80% mark and centred on the edges of the orange part;
  the end lines fade out towards the bar.
- Settings panel behind a new sliders button in the header, holding "ID. UNYX 06 charging
  curve" (moved from the Charge tab) and "Hide range labels" (on by default,
  labels hidden) and the "Reset to defaults" button (moved from the bottom of the page).
  Escape or a tap outside closes it.
- Range labels above the gauge also show the kWh for each part.
- "Full range, 100% → 0%" label above the range labels, with the km and kWh for a full
  battery, on a dotted bracket across the whole bar. Like the other labels above the bar, it
  shows only when "Hide range labels" is unticked.
- Arrows button in the Converter tab that swaps the Energy and Share of battery fields
  (the heading flips to match). The order is remembered on the device.
- The Energy and Cost fields get the same layout: a "kWh ↔ cost" heading and an arrows
  button between them that swaps their sides, remembered on the device.
- Range labels are worked out from rounded totals, so they always add up to the total range.

### Changed

- Labels of the brackets below the gauge sit in a dotted capsule centred on their line,
  instead of a box with an arrow under the line, so the line flows into the label.
- Range labels no longer have a "+" before the km.
- "Energy required" under the gauge uses the accent colour, like Cost.
- Current and target charge sliders moved to the top of the Charge tab, above the battery fields.
- The "Energy" tab is renamed "Converter" ("Конвертер"). The tab bar sizes the middle tab to
  fit its label, so every tab label stays on one line, down to 320 px wide screens.
- The "kWh ↔ cost" section moved from the Price tab to the Converter tab. The Price tab now
  holds only the price and currency.
- The line under the kWh ↔ cost fields shows only the % of battery and the range
  ("54.5% of battery · 175 km"); the resulting charge level and the "battery full" note are gone.
- "Electricity price" is now "Price ₴/kWh" ("Ціна ₴/кВт·год"), following the chosen
  currency. The "/ kWh" unit inside the field is gone, since the label now says it.
- Energy is shown with up to 2 decimals (for example 50.05 kWh instead of 50.1), so the shown
  energy times the price matches the shown cost.

### Removed

- "Range added" result card, now shown by the label below the gauge.
- The "20% → 80%" text in the middle of the gauge scale, now part of that label.
- "Total range at X%" result card, now shown by the 0% → target bracket.

## [1.1.0] - 2026-12-19

### Added

- Ukrainian and English interface with a language button next to the theme button. English is the
  default, the button shows the current language (EN or UA), and the choice is remembered.
- Local number, money and time formats per language (₴ 1 142,99 and 24-hour time in Ukrainian).
- Decimal comma input on all number fields.
- Theme menu behind the theme button, with five themes: Light, Graphite, and three dark themes
  based on Adobe Color palettes: Firefly ("firefly"), Plum night ("why bother") and Steel blue
  ("Dark"). The choice is remembered, and the iPhone status bar follows the theme colour.

### Changed

- Results stay at the top; inputs moved into three tabs: Charge, Energy and Price. Each tab fits
  about one iPhone screen (the page was about 3.4 screens tall). The active tab is remembered.
- Results card is more compact.
- Fields use two columns on iPhone-width screens. Average usage sits next to Usable battery
  capacity.
- Charge, From and To values use one slider each, with the value shown beside the label.
- The kWh ↔ % converter is part of the Energy tab.
- The price tools are one two-way pair: type kWh to get the cost, or a cost to get kWh.

### Removed

- The Charging power result, which repeated its input.
- The separate number boxes for the charge sliders.
- The separate "Cost of N kWh" and "Energy you can buy" cards, replaced by the two-way pair.
- The subtitle under the page title.

## [1.0.0] - 2026-12-18

First release.

### Added

- Charging time from current to target charge, with the estimated finish time.
- Volkswagen ID. UNYX 06 charging curve (0–100%, from evkx.net), applied in 1% steps and limited
  by the charging power, with a 5% charging loss. It can be switched off for constant power.
- Average Curve Factor and average power into the battery, shown under the charging time.
- Results: cost, energy required, range added, total range at the target charge, and charging
  power.
- Battery gauge with current and added charge and a dotted 80% mark.
- Energy required section with its own from/to sliders, plus the kWh needed to reach 100%.
- kWh ↔ % converter based on the usable battery capacity.
- Price tools: the cost of a given number of kWh, and the kWh that an amount of money buys
  (with % of battery, range and resulting charge level).
- Average usage (kWh/100 km) input for all range figures.
- Light and dark theme switch, remembered on the device.
- Inputs remembered on the device, with a "Reset to defaults" button.
- Web app manifest, app icons and a service worker, so the app installs on the iPhone Home
  Screen and works offline.

### Defaults

- Usable battery capacity 77 kWh (ID. UNYX 06: 82 kWh gross).
- Charging power 80 kW.
- Current → target charge 20% → 80%.
- Average usage 15.5 kWh/100 km.
- Electricity price 24.74 per kWh, currency ₴ (hryvnia).

[Unreleased]: https://github.com/<username>/ev-calculator/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/<username>/ev-calculator/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/<username>/ev-calculator/releases/tag/v1.0.0
