# RFM Capture Station — releases

Built installers and `electron-updater` manifests (`latest.yml`, `latest-mac.yml`) for the
[RFM Capture Station](https://github.com/OnPointStudiosAUD/rapid-focus-media/tree/main/station-app)
desktop app.

**No source code lives here** — this repo exists purely so the app's auto-updater can check
GitHub Releases without needing a credential for the private source repo. Releases are published
via `npm run release` in `station-app/` (wraps `electron-builder --publish always`).
