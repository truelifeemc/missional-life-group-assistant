# Little Branch — Progressive Web App

A ready-to-upload PWA build of Little Branch, including:

- **Bible reader** — the World English Bible (WEB), stored on the device in IndexedDB after you import it once from the in-app link (`engwebp_usfm.zip`) or choose the ZIP/USFM files manually. Verses read in flowing paragraphs with inline tap-to-highlight verse numbers. Only the 66 regular Bible books are kept. No automatic Bible download.
- **Group guide builder** — AI guide generation when the backend is reachable, with a built-in starter guide fallback, key memory verse, and saved guides on the device.
- **TV presentation** — present in-app, and **Save TV presentation** downloads a standalone HTML slide deck that plays offline on a TV, computer, or phone.
- **Journey tools** — saved passages, highlights, reflections, search, read-aloud, and appearance themes.
- **Installable / offline shell** — web app manifest, icons, and a service worker that caches the app itself.

## Files

```text
index.html                 the Little Branch app
manifest.webmanifest       installable app metadata and icons
service-worker.js          caches the app shell for offline use
assets/icons/icon-192.png  app icon (192×192)
assets/icons/icon-512.png  app icon (512×512)
.nojekyll                  tells GitHub Pages to serve files as-is
```

Keep these files together at the root of the site/repository. The HTML references
`manifest.webmanifest`, `service-worker.js`, and `assets/icons/...` by relative path.

## Deploy on GitHub Pages

1. Create a new repository on GitHub.
2. Upload **the contents of this folder** (`index.html`, `manifest.webmanifest`, `service-worker.js`, `assets/`, `.nojekyll`, `README.md`) to the repository root.
3. In the repository: **Settings → Pages → Build and deployment → Deploy from a branch**.
4. Choose branch **main** (or `master`) and folder **/ (root)**, then **Save**.
5. Open `https://yourusername.github.io/your-repo/`.

## Install on a device

- **Chrome / Edge (computer or Android):** open the GitHub Pages link, then use the install icon in the address bar (or menu → *Install app*).
- **iPhone / iPad:** open the link in Safari, tap **Share → Add to Home Screen**.

Install and offline app caching require **HTTPS** (GitHub Pages provides it) or `localhost`.

## Run locally

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` (use `localhost`, not `127.0.0.1`, so the service worker registers).

## Important notes

- **AI guide backend:** guide generation calls a separate backend on port 8000 of the machine named in `BACKEND_URL` (see `index.html`). GitHub Pages only hosts the static app, so on GitHub Pages the AI call will fail gracefully and the built-in starter guide is shown. The Bible reader, saved passages/guides, reflections, and TV presentation export all work without the backend.
- **Bible import:** the WEB Bible is not bundled. After first load, open the Bible tab and use the manual import link once; it is then stored on that device and works offline.
- **Updates:** whenever you upload a new `index.html`, bump `CACHE_NAME` in `service-worker.js` (for example `little-branch-v5` → `little-branch-v6`) so installed devices pick up the new version.
- **If a device still shows an older version** (for example, the Bible tab says "81 books · stored on this device" instead of 66):
  1. Close the app and reopen it, or reload the page. The service worker checks for a new version and refreshes cached files.
  2. If it is still old, the browser or GitHub Pages CDN is serving a cached copy: wait a few minutes, then reload; on a phone, clear the site's data / uninstall and re-add the home-screen app.
  3. Confirm the deployed `index.html` contains `Only the 66 regular Bible books` (search the file or the repo on GitHub). If it does not, upload this folder's `index.html` again.
  - GitHub Pages can serve cached files for up to about 10 minutes after an upload. Opening the site in a private/incognito window is a quick way to check the new version.
- **Local data:** saved guides, highlights, reflections, and the imported Bible live in that browser/device only; they are not synced between devices.
- **Fonts:** DM Sans and Nunito load from Google Fonts on first visit; offline the app falls back to system fonts.
