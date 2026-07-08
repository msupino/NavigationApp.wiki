🇮🇱 [עברית](Offline-and-PWA-he)

# Offline and PWA

NavAid is a **Progressive Web App** — it can be installed on iOS, Android, and desktop, and works without an internet connection once the app shell has been cached.

## Install on a phone

### iOS Safari

1. Open https://navaid.supino.org/ in Safari (not Chrome / not in-app browsers).
2. Tap the **Share** icon.
3. Choose **Add to Home Screen**.
4. NavAid appears as an app icon and launches full-screen with no browser chrome.

### Android Chrome

1. Open https://navaid.supino.org/ in Chrome.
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

## Offline map packs (pre-download the chart)

The passive tile cache above only holds tiles you happened to view. To make a
chart fully usable with **no internet at all**, pre-download the whole thing:

- **⬇ Download offline maps** — in the toolbar's **Charts** section (shown only
  when a flight-maps.com chart layer is selected — CVFR / Navigation / Low Alt /
  Helicopters; not Satellite / OSM). It fetches the current chart layer's tiles
  for the whole published chart extent at zoom 7–13 (full native detail) into a
  dedicated offline cache. Before it starts, a prompt shows the approximate size.
- **Progress + cancel** — while downloading, the button shows a percentage and
  a saved-tile count; **tap it again to cancel**.
- **🗑 Delete offline maps** — removes the downloaded pack. A status line shows
  the number of offline tiles currently stored.

Once a pack exists, the service worker serves the map's normal tile requests
**cache-first**, so the chart draws with the network off. Packs survive
service-worker upgrades. This is a separate mechanism from the passive tile
cache and from the PWA app-shell cache described above — you can download packs
for more than one chart layer by switching layer and downloading each.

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

## Mobile app (Android APK)

Besides installing the PWA, NavAid also ships as a native **Android APK**,
available from the repo's [GitHub Releases](https://github.com/msupino/NavigationApp/releases).

- It's a thin **Capacitor shell** that loads the **live site**
  (`https://navaid.supino.org`), so the installed app **updates itself with
  every web deploy** — you don't reinstall for normal updates.
- On top of the web app it adds:
  - **lock-screen GPS recording** — an Android foreground service keeps
    [GPS track recording](GPS-Track-Recording) and live location running while
    the phone is locked;
  - **offline map packs** — the same *Download offline maps* feature above;
  - **native Google Drive sign-in** — the [Drive sync](Features#google-drive-sync)
    uses the platform's native Google Sign-In (the browser OAuth popup is blocked
    inside a WebView).

To install: download the APK asset from a release and open it (you may need to
allow installing from your browser / file manager). Building the shell yourself
is documented in the repo's
[`mobile/README.md`](https://github.com/msupino/NavigationApp/blob/main/mobile/README.md).
An iOS project exists too but is not distributed.

## Privacy

- Google Analytics (GA4) page-views only — no PII.
- No accounts, no server, no telemetry beyond GA4.
- Your route never leaves the browser unless you explicitly **Export** it or **Save PNG**. BYOP PDFs are repo files, not browser storage, and are not served by GitHub Pages.