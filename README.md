# FlowBench PWA — final GitHub Pages package

This folder is ready to upload to a GitHub repository and publish with GitHub Pages.

## What's included

- Clean, empty task planner — no demo or starter tasks are added automatically.
- The exact supplied FlowBench logo in the app header, browser icon, and PWA launcher icons.
- Monochrome dark theme using black, white, and neutral greys.
- LocalStorage task persistence and offline app-shell caching.
- Export-only JSON backup. The Import control and import workflow have been removed.
- No in-app install button, banner, or install popup.

## Publish on GitHub Pages

1. Create a repository, for example `flowbench`.
2. Upload all files from this folder to the repository root, keeping filenames unchanged.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Open the published URL, usually `https://YOUR-USERNAME.github.io/flowbench/`.

## Add FlowBench to your phone

After opening the HTTPS GitHub Pages URL:
- **Android / Chrome:** browser menu (⋮) → **Install app** or **Add to Home screen** (when offered).
- **iPhone / Safari:** **Share → Add to Home Screen**.

There is deliberately no install prompt inside the app.

## Data and offline use

- Tasks are stored in LocalStorage on the device/browser. They do not automatically sync between devices.
- The service worker caches the app shell after the first successful online visit.
- Use **Export** to download a JSON backup. Import is not included in this version.
- On startup, four legacy built-in sample tasks (`fb1`–`fb4`) are removed automatically. Other tasks are preserved.
- Clearing browser/site data can erase locally stored tasks, so keep backups.

## Files

- `index.html` — FlowBench app
- `manifest.webmanifest` — PWA name, display mode, theme, and icon declarations
- `sw.js` — offline app-shell cache
- `icon-192.png`, `icon-512.png` — supplied FlowBench logo at PWA icon sizes
