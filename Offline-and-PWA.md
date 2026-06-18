🇮🇱 [עברית](Offline-and-PWA-he)

# Offline and PWA

NavAid is a **Progressive Web App** — it can be installed on iOS, Android, and desktop, and works without an internet connection once the app shell has been cached.

## Install on a phone

### iOS Safari

1. Open https://msupino.github.io/NavigationApp/ in Safari (not Chrome / not in-app browsers).
2. Tap the **Share** icon.
3. Choose **Add to Home Screen**.
4. NavAid appears as an app icon and launches full-screen with no browser chrome.

### Android Chrome

1. Open https://msupino.github.io/NavigationApp/ in Chrome.
2. Open the menu → **Add to Home screen** / **Install app**.
3. The icon appears on your launcher.

### Desktop (Chrome / Edge)

1. Open the site.
2. Click the **install** icon in the address bar (or menu → **Install NavAid**).
3. It opens as a standalone window.

## What works offline

After the first online load:

- The HTML / CSS / JS app shell (cached).
- The `nav-waypoints.json` and `airfields.json` datasets once fetched (cached).
- App icons and manifest.
- The flight-maps.com chart tiles you've **already viewed** in this browser (Leaflet leaves them in the browser tile cache; NavAid doesn't pre-fetch tiles you haven't visited).

So: open your route once **with internet** before you go flying; the tiles you've seen will be available offline. Tiles you haven't visited won't be.

## Cache strategy

NavAid's service worker (`docs/sw.js`) uses one cache (`navaid-v5`) with two strategies:

1. **Versioned app assets** — cache-first, with **sibling pruning**: when a new `?v=N` arrives for the same path, the old version is deleted. So the cache doesn't grow forever as you deploy new versions.
2. **HTML navigations** - network-first with a cache fallback so a newly deployed `index.html` is picked up immediately on every visit. Deploy rewrites source `?v=` placeholders to the branch short SHA.

See [Service Worker](Service-Worker) for the wire-level details.

## Updating

Because navigations are network-first, simply reloading NavAid online picks up the latest version. There is no manual "update" step. The old cached assets are pruned as you visit pages that point to new `?v=N` URLs.

If you suspect a stuck cache:

- Force-reload (Ctrl/Cmd+Shift+R) once.
- In Chrome: DevTools → Application → Service Workers → Unregister, then reload.

## Storage

PWA install doesn't move your data. Your route, settings, and toolbar position live in `localStorage` (key prefix `navaid.*`) regardless of how you launched the app. See [Settings and Persistence](Settings-and-Persistence).

## Privacy

- Google Analytics (GA4) page-views only — no PII.
- No accounts, no server, no telemetry beyond GA4.
- Your route never leaves the browser unless you explicitly **Export** it or **Save PNG**. BYOP PDFs are repo files, not browser storage, and are not served by GitHub Pages.