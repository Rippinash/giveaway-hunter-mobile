# Giveaway Hunter — iPhone PWA

A standalone, installable mobile web app version of the Giveaway Hunter manual tracker.

## Deploy to GitHub Pages

1. Open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
3. Wait for GitHub Pages to finish publishing. The site URL will be `https://rippinash.github.io/giveaway-hunter-mobile/`.

## Install on iPhone

1. Open the published URL in **Safari** (not Chrome).
2. Tap **Share** → **Add to Home Screen** → **Add**.
3. Launch Giveaway Hunter from the new Home Screen icon.

## Current functionality and limits

- Add Whatnot live-room links, giveaway titles, seller names, categories, and viewer counts.
- Prioritize Buyer → Gift cards → Pokémon → NeeDoh → Other; lowest known viewer count sorts first within a category.
- Search, filter, mark entered, remove, export, and import backups.
- Stores the list in this browser/device's local storage. It does **not** sync between devices.
- This PWA does **not** automatically read Whatnot's live page, inspect its WebSocket, detect giveaways, or refresh viewer counts. A mobile browser page cannot access a separate Whatnot tab's private page data. Automatic discovery requires a separate permitted data source/backend or a supported companion workflow.
- No automatic giveaway entries or purchases.

This is a separate app package. It does not modify the existing `giveaway-hunter` website or browser-extension files.
