# Edgebook (placeholder name)

A private trading journal for forex and gold. Trades are kept separately in Live, Backtest and Practice books. It has a dashboard (win rate, expectancy, profit factor, best session, setup and pair), a green and red calendar, goals, a pre-trade checklist, a lessons vault, a mindset tracker, weekly and monthly reviews, custom fields, and export, import and delete.

All data stays on the device: browser storage, plus IndexedDB for chart screenshots. Nothing is sent to a server. Use **Data → Export backup** to move your journal between devices or keep it safe.

## Get the app

| Device | How |
|---|---|
| iPhone / iPad | Open the web app in Safari → Share → **Add to Home Screen** |
| Android | Download the `.apk` from the latest [Release](../../releases/latest) and install it. You can also install the web app from Chrome. |
| Windows | Download `Edgebook-Setup-*.exe` from the latest [Release](../../releases/latest) |
| Any browser | The web app: https://ahmedmaajo25.github.io/trading-journal/ |

## Project layout

- `web/`: the app itself (a single `index.html` plus manifest, offline service worker, icons and fonts)
- `desktop/`: the Windows wrapper (Electron + electron-builder)
- `android/`, `capacitor.config.json`: the Android wrapper (Capacitor)
- `assets/`: source images for the Android icons and splash screen
- `.github/workflows/build.yml`: every push to `main` deploys the web app to GitHub Pages and builds the Windows `.exe` and Android `.apk` into a new Release

## Updating

Edit `web/index.html`, bump `VERSION` in `web/sw.js`, and push to `main`. The installed web app updates itself the next time it opens online. Windows and Android need the new installer from the latest Release.
