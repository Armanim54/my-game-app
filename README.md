# Super Mario 64 Web App

## Publish with GitHub Pages
1. Create a **Public** GitHub repository.
2. Upload the contents of this folder (not the outer folder itself).
3. Ensure `index.html` is at the repository root.
4. Open **Settings → Pages**.
5. Choose **Deploy from a branch**, branch `main`, folder `/(root)`, then Save.
6. Wait for the Pages URL to appear.

## Install on Chromebook
1. Open the published GitHub Pages URL in Chrome.
2. Open Chrome's three-dot menu.
3. Choose **Install page as app** if shown. Otherwise choose **Create shortcut** and enable **Open as window** if offered.

The game file is self-contained in `index.html`; the manifest and service worker add app metadata and best-effort offline caching. Offline play depends on the browser successfully caching the large game page during an online visit.
