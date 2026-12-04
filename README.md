# FlowBench PWA — GitHub Pages package

This folder is ready to upload to a GitHub repository and publish with GitHub Pages.

## Publish on GitHub Pages

1. Create a public GitHub repository, for example `flowbench`.
2. Upload **all six files** from this folder to the repository root (keep the filenames unchanged).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Open the published URL, usually `https://YOUR-USERNAME.github.io/flowbench/`.

## Add FlowBench to your phone

There is intentionally **no install button or install popup inside the app**. After the GitHub Pages site is published and opened over HTTPS:

- **Android / Chrome:** open the browser menu (⋮), then choose **Install app** or **Add to Home screen** if offered.
- **iPhone / Safari:** tap **Share → Add to Home Screen**.

## Data and offline use

- Tasks are stored in this browser's **LocalStorage** on the device. They are not automatically synchronized across devices.
- The service worker caches the app shell for offline opening after the first successful online visit.
- Use the app's **Export** option regularly to keep a JSON backup of your tasks. The **Import** option restores a backup.
- Clearing browser/site data can erase locally stored tasks unless you exported a backup.

## Files

- `index.html` — FlowBench app
- `manifest.webmanifest` — PWA name, display mode, and icon declarations
- `sw.js` — offline app-shell cache
- `icon.svg`, `icon-192.png`, `icon-512.png` — app icons
