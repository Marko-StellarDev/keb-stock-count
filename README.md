# KEB Stock Count — PWA

Installable stock-count tool. Host on GitHub Pages, then "Install" on Mac/iPad.

## Files (upload ALL of these to the repo root)
- `index.html` — the app
- `xlsx.full.min.js` — spreadsheet parser (used by "Filter to on-hand")
- `manifest.json` — app name, icons, colours
- `service-worker.js` — offline cache + update handling
- `icon-192.png`, `icon-512.png`, `icon-512-maskable.png`, `apple-touch-icon.png`

## Deploy (GitHub Pages)
1. Create a repo, e.g. `keb-stock-count`.
2. Upload every file above to the repo root (keep the names).
3. Repo → **Settings → Pages** → Source: **Deploy from a branch** → Branch: **main** / **/(root)** → Save.
4. Wait ~1 min. URL: `https://<you>.github.io/keb-stock-count/`

## Install
- **Mac (Chrome/Edge):** open the URL → install icon in the address bar → *Install*.
- **iPad/iPhone (Safari):** open the URL → Share → *Add to Home Screen*.

## Publishing an update (with in-app prompt)
1. Edit `index.html` (or any file).
2. In `service-worker.js`, bump `CACHE = 'keb-stock-v1'` → `v2` (then `v3`, …).
3. Re-upload the changed files.

Next time a device opens the app (or brings it back to the foreground), it detects the
new version and shows a red **"A new version is available — Refresh"** bar at the top.
Tapping **Refresh** loads the update; **Later** dismisses it until next launch. In-progress
counts are kept (they live in localStorage, separate from the app cache).

Bumping `CACHE` is what signals "new version" — if you forget it, devices keep the old one.

Counts autosave per device/browser. The stable https origin keeps them safe between launches.
