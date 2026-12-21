# EV charging calculator

A mobile-first web app that calculates charging time, energy, cost and range for an electric
vehicle. It has the Volkswagen ID. UNYX 06 charging curve built in. It is one HTML page with
plain JavaScript: no build step and no dependencies. You can install it on an iPhone Home Screen,
and it works offline.

## Features

Results stay at the top of the screen. Inputs are split into three tabs, so each fits about one
iPhone screen.

- **Results**:
  - Charging time and estimated finish time.
  - Average Curve Factor.
  - Battery gauge with a dotted 80% mark, and range labels above it, each with km and kWh:
    what you have now (0% → current), current to 80%, and 80% to 100%. From 80% current charge
    up, the last two merge into one current → 100% label. Labels that would overlap stack in two rows.
    On top, a "Full range, 100% → 0%" label with km and kWh for a full battery sits on a dotted
    bracket across the whole bar.
    The **Hide range labels** setting hides all of them (on by default, so they are
    hidden until you untick it).
  - Below the gauge, dotted brackets whose end lines fade out towards the bar: km added
    from current to target charge (accent colour, the orange part) and "Total range at X%"
    from 0% to the target. Each label sits in a dotted capsule on its line, so the line runs
    into the label and out the other side.
  - Cost and energy required, both in the accent colour.
- **Charge tab**:
  - Current and target charge sliders, at the top of the tab.
  - Battery capacity, average usage and charging power.
- **Settings** (sliders button in the header, next to the theme button):
  - ID. UNYX 06 charging curve on/off.
  - Hide range labels.
  - Reset to defaults.
- **Converter tab**:
  - kWh between two charge levels, and the kWh needed to reach 100%.
  - kWh ↔ % converter.
  - "kWh ↔ cost" two-way pair: type kWh to get the cost, or a cost to get kWh. Below it, one
    line shows the % of battery and the range, for example "54.5% of battery · 175 km". Uses the price from the Price tab.
  - In both pairs, the arrows button between the fields swaps their sides; each order is
    remembered on the device.
- **Price tab**:
  - Price per kWh, labelled with the chosen currency (for example "Price ₴/kWh"), and currency.
- **English and Ukrainian**: English by default; the button next to the theme switch shows the
  current language (EN or UA). Numbers, money and time follow the language.
- **Themes**: the theme button opens a menu with Light, Graphite and three dark themes based on
  Adobe Color palettes (see below).
- Inputs, language, theme and the open tab are **remembered on the device** in `localStorage`.
- **Installable and offline** through a web app manifest and a service worker.

## Defaults

| Input | Default |
|---|---|
| Usable battery capacity | 77 kWh (ID. UNYX 06: 82 kWh gross, 77 kWh usable) |
| Charging power | 80 kW |
| Current → target charge | 20% → 80% |
| Average usage | 15.5 kWh/100 km |
| Electricity price | 24.74 ₴/kWh |
| Currency | ₴ (hryvnia) |

## How the calculations work

| Result | Formula |
|---|---|
| Energy required | capacity × (target % − current %) / 100 |
| Cost | energy required × price |
| Range of a gauge segment (a% → b%) | capacity × (b − a) / 100 / average usage × 100 |
| Total range | capacity × target % / 100 / average usage × 100 |
| Cost of N kWh | N × price |
| kWh for an amount | amount / price |

### Charging time and the Average Curve Factor

`CURVE_KW` in `index.html` holds 101 values: the maximum power (kW) that the ID. UNYX 06 accepts
at each battery level from 0% to 100%. The values come from the
[evkx.net charging curve](https://evkx.net/models/volkswagen/id._unyx_06/id._unyx_06/chargingcurve/).

`curveHours()` splits the charge into 1% steps. For each step it:

1. reads the car's limit at the middle of the step, interpolating between neighbouring values;
2. takes `min(charging power, car limit)`;
3. multiplies by `0.95` for the charging loss, as evkx does;
4. adds `capacity × step % / power` to the total time.

The Average Curve Factor is:

```
average power into battery = energy required / charging time
average curve factor       = average power into battery / charging power
```

A factor of 0.95 means the curve never limited the charge (for example on AC). Lower values mean
the car slowed charging for part of the range. At 175 kW, the results match evkx: 93.6 kW
average for 10→80% and 74.1 kW for 0→100%.

Unticking **ID. UNYX 06 charging curve** in Settings switches to constant power:
`time = energy required / charging power`.

## Themes

| Theme | Source palette (Adobe Color) | Background | Card | Accent |
|---|---|---|---|---|
| Light | — | `#e9eaec` | `#f6f6f7` | `#ff4f00` |
| Graphite | — | `#141517` | `#1d1f22` | `#ff4f00` |
| Firefly | "firefly": `#363634 #575753 #F2A35E #BF7449 #733F2C` | `#363634` | `#40403d` | `#f2a35e` |
| Plum night | "why bother": `#1B1431 #FFB265 #F86C4E #8F3740 #23293A` | `#1b1431` | `#23293a` | `#ffb265` |
| Steel blue | "Dark": `#242840 #80B2F2 #1C2026 #337329 #8C8C88` | `#1c2026` | `#242840` | `#80b2f2` |

Text and muted-text colours are added for readable contrast. To add a theme:

1. Add a `:root[data-mode=<id>]` block in the CSS with `--bg`, `--card`, `--ink`, `--mute`,
   `--line`, `--track` and `--acc`.
2. Add `{id, key, bg, acc}` to `THEMES` in the script.
3. Add the id to the `themes` list in the `<head>` script.
4. Add the label `key` to both language dictionaries.

## Localization

All interface text lives in the `I18N` object in `index.html`, with one dictionary per language
(`uk`, `en`). Each dictionary also sets the `locale` used by `Intl.NumberFormat` and the time
format.

To add or change text:

1. Add the same key to **both** `I18N.uk` and `I18N.en`.
2. Fixed text: put `data-i18n="key"` on the element, or `data-i18n-aria="key"` for an
   `aria-label`. `applyLanguage()` fills them in.
3. Text built in script: use `t('key', {param: value})`. Write placeholders as `{param}` in the
   dictionary.
4. Format numbers with the helpers `nf()`, `kwh()`, `km()`, `money()` and `pct()`, so they follow
   the active language.

Number inputs accept both a decimal point and a decimal comma.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app: markup, styles and script |
| `manifest.json` | App name, colours and icons for installing |
| `sw.js` | Service worker that caches the app for offline use |
| `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` | App icons |

## Run locally

Open `index.html` in a browser. Offline caching needs `http://` or `https://`, so serve the
folder to test it:

```powershell
python -m http.server 8765 --bind 127.0.0.1
```

Then open http://127.0.0.1:8765.

## Deploy to GitHub Pages

1. Push this folder to a public GitHub repository.
2. Open **Settings → Pages → Build and deployment**.
3. Choose **Deploy from a branch**, branch **main**, folder **/ (root)**, and **Save**.
4. The app goes live at `https://<username>.github.io/<repository>/` within a few minutes.

## Install on iPhone

1. Open the GitHub Pages address in **Safari**.
2. Tap **Share → Add to Home Screen**.

The app opens full screen with its own icon. After the first visit it works without internet.

## Updating

- The service worker loads `index.html` from the network first, so pushed changes show up the
  next time the app opens online.
- Icons and the manifest are served from the cache. When you change them, bump `CACHE_NAME` in
  `sw.js` (for example `ev-calc-v2`) so phones download the new files.
- Saved inputs use the `localStorage` key `ev-calc-v3`. When a default must replace a value
  people have already saved, add a new key and list the old one in `OLD_KEYS` with the fields
  to reset. Language, theme and the open tab are stored separately as `ev-lang`, `ev-theme` and
  `ev-tab`.

## Notes

All results are estimates. Real charging speed depends on battery temperature, the charger and
the car's state.
