🇮🇱 [עברית](Offline-and-PWA-he)

# Offline and PWA

NavAid is installable as a PWA on iOS, Android, and desktop. After an online
load, its service worker can serve the cached app shell and fetched datasets.

**What "offline" covers, exactly.** The planner works without a connection — the chart you
downloaded, the route, the navigation log, the plates you have opened. What needs a connection
is anything published by somebody else while you fly: weather, NOTAM, traffic, the satellite
and street-map layers, and airfield plates you have not opened before. The pages used to say
*runs fully offline once loaded*, which was more than the product does.
**When the connection comes back** NavAid catches up at once instead of at its next poll: chart tiles that failed while offline reload, NOTAM / SIGMET / AIRMET and the weather are fetched again, and a message says *Back online: map, NOTAMs and weather updated*. It goes by the phone's own online signal, so on Wi-Fi without internet it can come early; the regular 10-minute poll still follows.

The active navigation dataset is layer-specific (`cvfr-route-graph.json`,
`lsa-route-graph.json`, or `heli-route-graph.json`). The app projects it into
reporting points, leg altitudes, and comm-change points. Airfields and other
fetched app assets are cached as they are used.

## The CVFR chart is kept offline for you

The chart you fly with is no longer something to remember to download. On the live site,
NavAid **keeps the whole CVFR chart on the device automatically** — zooms 7–13, the full
sheet, not just the part you happened to look at. It audits what is already stored on each
start and fetches only what is missing.

- **It starts once you use the app.** The transfer begins after your first tap or key press,
  or after a minute on screen (`offlineCvfrStartSec`), not the moment the page opens — so a
  visit that only looks does not pull the whole chart. The Android app starts it at once.
- **It waits for a suitable connection.** With `offlineCvfrUnmeteredOnly` on (default), the
  automatic transfer holds off on cellular, on a connection reporting 2G/3G, and when the
  browser's data-saver is on. The status then reads *waiting for connection*.
- **An iPhone or iPad in the browser asks first.** Safari does not tell a web app whether it is
  on Wi-Fi, so on a touch device that does not report its connection the first automatic download
  asks once: **Keep the CVFR chart offline?**, with the size still to fetch, and **Download now**
  or later. Yes is remembered, and from then on the chart is kept as above. Later leaves the
  status line as the manual *Download CVFR offline* button and asks again on a later start. The
  Offline CVFR button is never asked about (it is your own request), and neither is the APK nor a
  browser that reports its connection.
- **The route goes first.** Tiles within about 1.5 tiles of the planned route are fetched
  before the rest of the country, keeping the low-to-high zoom order inside each group. Change
  the route and the queue is re-prioritised around the new one — so the corridor you are about
  to fly is complete first, even if the download is interrupted.
- **Only on production.** PR previews, staging and local runs never start the large transfer;
  they share the same origin and cache, and a preview must not mutate a pilot's real pack.
  The manual button still works there.

### The Offline maps sheet

The **Charts** section carries a compact status button — *Offline CVFR: checking… / ready ✓ /
⬇ Download CVFR offline — 62%*. It opens the **Offline maps** sheet, which shows tiles stored
against tiles needed, a progress bar, and two actions:

| Action | What it does |
| --- | --- |
| **⬇ Download missing CVFR tiles** | Fetches only what is absent, now, regardless of connection type |
| **Clear offline CVFR** | Removes the stored chart from this device. Automatic maintenance resumes next time the app opens |

Pressing the compact button while coverage is incomplete starts the download as well as
opening the sheet.

### Other charts, as many as you like

Below the CVFR card the sheet lists every other chart that can be kept, and any number of them
can be kept at once:

| Chart | What is kept |
| --- | --- |
| **Navigation · Low Alt · Helicopters** | The whole chart, same zooms as CVFR. **⬇ Download**, then a progress bar, **Download missing tiles** and **Delete** |
| **ATS routes** | One image, fetched into the app's own cache (inside the app in the App Store / APK builds) |
| **OpenFlightMaps** | **The area on screen.** Choose a **Detail** level — up to zoom 8, 9, 10, 11 or 12 — each shown with its tile count and approximate size; levels over 80,000 tiles are dimmed. Most of Europe fits to zoom 10 in about 1 GB. Save as many areas as you like, each with its own progress and **Delete**. Dimmed, with the reason, over Israel (no data) or for an area already kept at that detail |

Downloads run side by side. Deleting one pack never removes a tile another pack still uses,
and clearing CVFR leaves the other packs alone. Packs you chose that were cut short finish on
the next suitable connection, on the same terms as CVFR.

**Online only: Satellite and OpenStreetMap.** Their providers do not allow downloading for
offline use (OpenStreetMap's tile policy forbids it outright), and the sheet says so.

**The world map needs no download.** Country outlines and names ship with the app and are
always drawn under every chart — see [Map Layers](Map-Layers). With no connection and no pack,
the map still shows where you are.

Storage lives in the dedicated `navaid-tiles-v1` cache, filled by `offline-tiles.js` from the
CORS tile mirror. The service worker serves a matching tile request cache-first when the pack
has it and goes to the network on a miss. Packs survive app-shell service-worker upgrades and
are removed only by **Clear offline CVFR**, a pack's **Delete**, or by browser storage tools.
Which packs you chose is kept per device in `navaid.offlinePacks`.

| Key | Default | |
| --- | --- | --- |
| `offlineAutoCvfr` | `true` | Keep the CVFR chart available offline |
| `offlineCvfrUnmeteredOnly` | `true` | Update only on a suitable connection |
| `offlineCvfrMinZoom` | `7` | Widest zoom stored |
| `offlineCvfrMaxZoom` | `13` | Closest zoom stored |

The app shell uses a separate versioned cache. HTML navigation is
network-first with an offline shell fallback; versioned assets are cache-first
and prune older siblings. See [Service Worker](Service-Worker).

## The loading screen

Before the stylesheet or any script has arrived, `index.html` already draws NavAid's
mark — a departure fix, the leg climbing away from it, and the aircraft flying it —
with a second, smaller aircraft flying a circuit around it. The circuit is a real
circle in a plane tilted away from the camera, so the browser foreshortens it, scales
the aircraft with distance, and hides it behind the mark on the far side of the turn.

- It is **held for at least 2 s** (`bootLogoMinMs`). On a warm cache the map paints a
  few hundred ms after the page, and the mark used to flash by half-drawn. It is a
  floor, not a wait: a slow map still clears the moment it arrives, and a 6 s
  belt-and-braces timeout clears it whatever happens.
- Once the map is up behind it the screen **stops taking pointer events**, so the
  first tap of a quick start reaches the app instead of the marker.
- `prefers-reduced-motion: reduce` keeps the mark and the circuit and stops the lap.

The same mark is generated into every icon the app is installed from —
favicon, both PWA icons (inside the maskable safe circle), the Android launcher
square / round / adaptive foreground at five densities, and the splash screens —
by `scripts/make-icons.mjs`, from one description, so they cannot drift apart.

## Mobile app (Android)

**Installing.** NavAid is on [Google Play](https://play.google.com/store/apps/details?id=org.supino.navaid) — search **NavAid** in the Play Store app.
Updates come through Google Play like any other app.

**Moving from the GitHub APK.** If you installed an APK from GitHub Releases (directly or with
Obtainium) and Android won't install the Google Play version over it, uninstall it first — that
erases the routes and settings on the phone, so back them up before: **Saved routes → Sync with
Google Drive** (or **Export → JSON** for each route). After installing from Google Play, sync
again in **Saved routes**, and **Restore this device from backup** for your settings.

**It starts with no network at all.** Since 1.9 the whole app is inside the APK, together with:

- **the CVFR chart at zooms 7–12** (about 1,500 tiles) — on first launch they are also copied
  into the offline chart store; zoom 13 is still a Wi-Fi download;
- **the settings of the day** — a copy of the live tuning gist taken when the APK was built,
  so a phone that has never been online starts with them (then the copy the phone last
  downloaded, then the live gist, each overriding the one before).

It is served at `https://navaid.supino.org` inside the phone, so routes, recordings and settings
saved by the older APK (which loaded the website) are the same ones. Approach plates come from
GitHub; the old service worker is retired.

**Updates without a new APK.** Every web deploy publishes an update bundle. The app downloads
it by itself on Wi-Fi and switches to it the **next time it starts** — never mid-flight; one that
does not start is rolled back. Updates wait until the built-in tiles have been copied (a copy
that could not finish, e.g. storage full, stops holding them back). **Settings → App version**
shows the build and says what the update is waiting for:

- *Up to date* (Check again);
- *Update available · 40 MB — downloads by itself on Wi-Fi*, or *… after the charts finish
  copying* right after a new APK (**Download now** takes it at once — on mobile data too, after
  asking — with a progress bar). The size is what will actually be downloaded: an update that
  changed a few scripts costs those scripts, not the full bundle, because the phone already
  holds the rest (it compares the update's files with its own by content);
- *Downloading… 45%*, with its progress bar and nothing to press — whether you pressed
  **Download now** or the app started it by itself on Wi-Fi; asking again meanwhile joins that
  download instead of fetching the same bundle twice;
- *Update ready: installs the next time NavAid starts, or when you come back to it after a while*,
  or *… waits until your position stops showing* (**Restart now** takes it at once).

**From Google Play:** when Play has a newer version of the app, that one comes first, and the over-the-air update is not downloaded beside it: one download, one restart. If you decline it, small updates still arrive, without a question, at the next start.

It looks again **whenever Wi-Fi arrives** — including just after start, before a flight — and
when the app comes back to the screen after 30 minutes, not only once at start; the row
refreshes on every network change, so it says what is true now. A new APK is needed only for
native changes.

**It does not ask.** A downloaded update goes in by itself when you come back to NavAid after ten
minutes or more away, or at the next start. The opening screen shows for a moment; the route, the map's
place and zoom, and the Undo steps stay. It never happens while recording, showing your location,
connected to a simulator or following someone, with a window open or while you type; then it waits for
the next time. From 1.23, a **new APK** is announced
once: *NavAid 1.24 is available — Download / Later*; Download opens its release page, the
browser downloads it, and Android's installer puts it over the app (its **Open** is the restart).
The app installed from Google Play never asks this: its new versions come through Google Play.
The question is not asked while recording, showing your location or connected to a simulator —
it waits until that stops.

**Font size.** The phone's font size (Settings → Display) scales all of the app's text by the
same factor; the Save / My routes buttons stack one per row when their words no longer fit.

Background GPS and native Google sign-in for Drive are part of the APK.

## iPhone and iPad

The **NavAid iPhone and iPad app is available on the [App Store](https://apps.apple.com/app/id6824476911)**.
It includes the app and CVFR chart tiles, so it opens without a connection.

Safari's **Add to Home Screen** remains an option. Keep the app in the foreground for
location and alerts; do not rely on background or lock-screen tracking on iOS.

For distribution questions, contact <navaid@supino.org>.

## Privacy and external data flows

Editing is local by default, but NavAid is not an absolute local-only system:

| Feature | Data sent |
| --- | --- |
| Google Drive (opt-in) | Saved routes and, if enabled, allowlisted settings |
| AI assistant (BYOK) | The prompt/context required for the request, to the chosen provider |
| Flight-plan filing | Pilot, aircraft, route, and filing form fields to the configured filing service |
| Remote tuning configuration | A small GitHub Gist JSON is requested automatically at startup unless `?nogist` or `?gist=0` is used; no route/profile payload is sent. A copy of it ships with the app (`data/gist-snapshot.js`) for a device that has never downloaded it |
| Analytics | Google Analytics (GA4) on the public web site only — anonymous usage, no route, position or profile data. Not loaded in the Android/iOS app, on staging, PR-preview or branch builds, or locally. See [privacy](https://navaid.supino.org/privacy.html) |
| Maps/assets and live aviation/weather | Ordinary asset/map requests plus requests needed to fetch selected live data |

API keys and endpoint/destination overrides remain device-local. BYOP PDFs are
public files served from the stable root `docs/byop/` Pages URL space.

## The App Store build carries the app inside it

The remote development shell loads the live site. The Android APK (above) and the iOS App Store
build bundle the app locally and fetch data over the network. The Android app also fetches
verified web updates; the iOS app does not (below).

Two consequences worth knowing:

- **Offline charts are stored differently there.** The Cache API is not usable on the app's
  own origin, so the downloaded CVFR tiles live in the app's container through the Filesystem
  plugin, and the map and the magnifier read them from there. Same chart, same download, no
  service worker involved.
- **Web updates (Android only).** The bundled Android app checks for a newer web bundle,
  verifies it, and arms it for the **next cold start** — never mid-flight, never on a metered
  connection. A bundle that does not come up is rolled back to the one that did, ultimately to
  the bundle the app shipped with. Native changes — plugins, permissions, an SDK bump — still
  need a release.
- **The iOS app has no web updater.** Apple does not allow an App Store app to download code
  (App Review guideline 2.5.2), so the iPhone and iPad app runs exactly the code Apple reviewed,
  and every change reaches it through an App Store release. It still downloads data: charts,
  weather, NOTAMs and the gist's settings.
- **Its data files do refresh between releases**: airspace, airfields and their hours, VORs, the CVFR, light
  sport and helicopter routes, airways, comm failure and route templates. On a start with a connection the
  app asks the site which of them changed, fetches those, checks each against the site's fingerprint, and
  uses them from the **next** start. Offline, or if anything is wrong, it uses its own copies. A new App
  Store version starts from its own files again. `featureDataRefresh` is the gist switch.

`featureOtaUpdates` (default `true`) is the gist switch for that check: turn it off and the
Android app stays on the bundle it shipped with until the next release. For maintainers:
`docs/app/ota.js` holds the client, `mobile/scripts/build-ota.mjs` packs a bundle,
`mobile/scripts/bundle-web.mjs` builds the embedded web root, and `tests/ota-updates.spec.js`
and `tests/ota-bundle.spec.js` cover both ends. The one storage key involved is
`navaid.otaInstalling`, which limits a pending bundle to one install attempt — see
[Local storage schema](LocalStorage-Schema).
