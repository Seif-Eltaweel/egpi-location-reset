# EGPI Location Reset — Telegram Mini App

Standalone HTTPS frontend for the **EGPI Location Reset** Telegram Mini App (`@egpi_location_bot`), hosted on **GitHub Pages** so live rear-camera capture (`getUserMedia`) and high-accuracy GPS run natively without Google Apps Script's sandboxed iframe restrictions.

## Live URL
- **GitHub Pages:** `https://seif-eltaweel.github.io/egpi-location-reset/`

## Architecture
- **Frontend (`index.html`):** Static HTML/CSS/JS served directly over HTTPS via GitHub Pages. Loads the official Telegram Web App SDK and enforces live rear-camera capture (gallery uploads disabled) + high-accuracy GPS.
- **Backend:** Google Apps Script Web App (`doPost` JSON endpoint) backed by the `Relocation sheet` spreadsheet and `relocation images` Google Drive folder. All bot tokens, passcodes, and sheet IDs live exclusively in Apps Script Script Properties (no secrets are stored in this repository).
- **Transport:** Uses `fetch()` with `Content-Type: text/plain;charset=utf-8` and `redirect: 'follow'` to avoid CORS preflight failures on Google Apps Script.

## Updating the Bot URL in Telegram
1. Open `@BotFather` in Telegram.
2. Select `@egpi_location_bot` → **Bot Settings** → **Menu Button** (or `/setmenubutton`) and/or **Mini App** URL.
3. Set the URL to: `https://seif-eltaweel.github.io/egpi-location-reset/`
