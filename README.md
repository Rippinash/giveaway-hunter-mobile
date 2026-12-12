# Giveaway Hunter — Mobile PWA

Installable phone app that shows live Whatnot giveaways discovered by the Giveaway Hunter scanner.

## What it does

- Loads **real** giveaway data published by the main scanner (`state.json`).
- Ranks by priority: Buyer Appreciation → Gift cards → Pokémon → NeeDoh → Other, then lowest viewer count.
- Shows prize title, category, viewer count, seller, and a direct link to the Whatnot show.
- Search, category filters, “Unentered only”, mark entered (stored on device).
- Manual add for rooms the scan has not listed yet.
- Clear loading / empty / stale / offline states.
- Designed for phone screens (sticky header, bottom nav, safe areas).

## Install on iPhone

1. Open the published URL in **Safari**.
2. Share → **Add to Home Screen** → Add.
3. Launch from the home-screen icon.

## Deploy (GitHub Pages)

1. Settings → Pages → Deploy from branch `main` / root.
2. Site: `https://rippinash.github.io/giveaway-hunter-mobile/`

## Data source

The mobile app does **not** call Whatnot GraphQL from the browser (CORS blocks it). It reads the public results of the main project:

- https://rippinash.github.io/giveaway-hunter/data/state.json

To refresh discoveries, run a scan from the [desktop scanner](https://rippinash.github.io/giveaway-hunter/) (or the repository workflow). Then tap **Refresh** in this app.

Entry counts appear only when the scanner observed them. Missing values are shown as “—”.

## Limits

- No background scan inside the PWA.
- No automatic giveaway entry or purchases.
- Marks and manual list stay on this device (localStorage).

This package does not modify the main `giveaway-hunter` repository.
