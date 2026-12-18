# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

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

[Unreleased]: https://github.com/<username>/ev-calculator/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/<username>/ev-calculator/releases/tag/v1.0.0
