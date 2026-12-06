# healthtracker

A 30-day health program tracker. It's a single page with no build step, and it installs on your phone as an app.

## Features
- **Today**: daily checklist (morning, daytime, supplements, exercise, evening). Ticks reset at the start of each day.
- **Log**: steppers for 8 daily metrics, a daily note, and a private tracker. Optional photo capture: Claude reads a screenshot or photo and fills in a metric.
- **Dashboard**: completion bars, metric trends, and a 30-day calendar.
- **History**: one card per day with metrics and notes.
- **Coach**: an AI-written end-of-day summary (needs your own Anthropic API key).

All data is stored in your browser's `localStorage`. The API key stays on your device.

## Run locally
```sh
python3 -m http.server 8000
# open http://localhost:8000
```
Opening `index.html` directly also works, but offline mode and install need http(s).

## Install on your phone
1. Host the folder over HTTPS. The easiest way: GitHub repo → Settings → Pages → deploy from branch, root folder.
2. Open the URL on your phone:
   - **iPhone (Safari)**: Share → *Add to Home Screen*
   - **Android (Chrome)**: menu → *Install app*
3. The app opens full-screen and works offline. Only the AI features need a connection.

## Files
- `index.html`: the whole app (HTML, CSS, JS)
- `manifest.json`, `icons/`: install metadata and home-screen icons
- `sw.js`: service worker that caches the app for offline use
