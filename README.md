# EV charging calculator

A mobile-first web app that calculates charging time, energy, cost and range for an electric
vehicle. It has the Volkswagen ID. UNYX 06 charging curve built in. It is one HTML page with
plain JavaScript: no build step and no dependencies. You can install it on an iPhone Home Screen,
and it works offline.

## Features

- **Charging time** from current to target charge, with the estimated finish time.
- **Average Curve Factor**: charging time follows the ID. UNYX 06 DC charging curve, limited by
  your charger's power, with a 5% charging loss.
- **Cost, energy required, range added** and **total range** at the target charge.
- **Battery gauge** showing current and added charge, with a dotted 80% mark.
- **Energy required**: kWh between two charge levels, set with sliders, plus the kWh needed
  to reach 100%.
- **kWh ↔ % converter** based on the usable battery capacity.
- **Price tools**: the cost of a given number of kWh, and how many kWh an amount of money buys.
- **Light and dark theme** switch.
- Inputs are **remembered on the device** in `localStorage`.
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
| Range added | energy required / average usage × 100 |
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

Unticking **Use Volkswagen ID. UNYX 06 charging curve** switches to constant power:
`time = energy required / charging power`.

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
  to reset.

## Notes

All results are estimates. Real charging speed depends on battery temperature, the charger and
the car's state.
