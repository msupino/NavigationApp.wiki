🇮🇱 [עברית](Offline-and-PWA-he)

# Offline and PWA

NavAid is installable as a PWA on iOS, Android, and desktop. After an online
load, its service worker can serve the cached app shell and fetched datasets.

**What "offline" covers, exactly.** The planner works without a connection — the chart you
downloaded, the route, the navigation log, the plates you have opened. What needs a connection
is anything published by somebody else while you fly: weather, NOTAM, traffic, the satellite
and street-map layers, and airfield plates you have not opened before. The pages used to say
*runs fully offline once loaded*, which was more than the product does.
The active navigation dataset is layer-specific (`cvfr-route-graph.json`,
`lsa-route-graph.json`, or `heli-route-graph.json`). The app projects it into
reporting points, leg altitudes, and comm-change points. Airfields and other
fetched app assets are cached as they are used.

## The CVFR chart is kept offline for you

The chart you fly with is no longer something to remember to download. On the live site,
NavAid **keeps the whole CVFR chart on the device automatically** — zooms 7–13, the full
sheet, not just the part you happened to look at. It audits what is already stored on each
start and fetches only what is missing.

- **It waits for a suitable connection.** With `offlineCvfrUnmeteredOnly` on (default), the
  automatic transfer holds off on cellular, on a connection reporting 2G/3G, and when the
  browser's data-saver is on. The status then reads *waiting for connection*.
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

**Everything else is online only**: Navigation, Low Alt, Helicopters, ATS, Satellite and
OpenStreetMap. One chart kept whole beats four kept partially, and CVFR is the one being
flown.

Storage lives in the dedicated `navaid-tiles-v1` cache, filled by `offline-tiles.js` from the
CORS tile mirror. The service worker serves a matching tile request cache-first when the pack
has it and goes to the network on a miss. Packs survive app-shell service-worker upgrades and
are removed only by **Clear offline CVFR** or by browser storage tools.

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

## Mobile app (Android APK)

The Android APK is a Capacitor shell whose `server.url` is the production
site and whose packaged `webDir` is a small stub. It updates with web deploys,
uses the production service worker for offline support, adds background GPS,
and can use native Google sign-in for Drive. Native shell/plugin changes still
require a new APK.

## iPhone and iPad

**Nothing is published yet** — no App Store listing and no TestFlight build — because a distributed
iOS app needs a paid developer account (99 USD/year) and a signing identity, and a public beta needs
testers invited through TestFlight.

What the repository carries is no longer only a project that compiles. The iOS build is prepared for
submission: the app is bundled inside it rather than loaded from the site (below), `PrivacyInfo.xcprivacy`
declares the required-reason APIs, `mobile/appstore/` holds the listing metadata and the reviewer notes,
`scripts/appstore-screenshots.mjs` renders the store screenshots, and `mobile/scripts/validate-capacitor.mjs`
checks both shells in CI. What is missing is the account, not the work.

On an iPhone or iPad, use the site in Safari and **Add to Home Screen** (the PWA above). That gives
you the offline shell and the map packs. What it cannot give you is the background GPS the Android
APK has: iOS stops a web app from tracking position with the screen off, so in-flight alerts need
the app in the foreground.

If you would use an iOS build — or would take a TestFlight seat when there is one — say so:
[open an issue](https://github.com/msupino/NavigationApp/issues/new/choose) or write to
<marco@supino.org>. It is a question of the account and of demand, not of work already refused.

## Privacy and external data flows

Editing is local by default, but NavAid is not an absolute local-only system:

| Feature | Data sent |
| --- | --- |
| Google Drive (opt-in) | Saved routes and, if enabled, allowlisted settings |
| AI assistant (BYOK) | The prompt/context required for the request, to the chosen provider |
| Flight-plan filing | Pilot, aircraft, route, and filing form fields to the configured filing service |
| Remote tuning configuration | A small GitHub Gist JSON is requested automatically at startup unless `?nogist` or `?gist=0` is used; no route/profile payload is sent |
| Analytics | Google Analytics (GA4) on the public web site only — anonymous usage, no route, position or profile data. Not loaded in the Android/iOS app, on staging, PR-preview or branch builds, or locally. See [privacy](https://navaid.supino.org/privacy.html) |
| Maps/assets and live aviation/weather | Ordinary asset/map requests plus requests needed to fetch selected live data |

API keys and endpoint/destination overrides remain device-local. BYOP PDFs are
public files served from the stable root `docs/byop/` Pages URL space.

## The App Store build carries the app inside it

The installed app normally loads the live site, so every web deploy reaches every phone the
next time it starts. App Review treats an app whose entire content is a remote URL as a
repackaged website (guidelines 4.2 and 2.5.2), so the **iOS** build bundles the app instead
and fetches only *data* over the network — charts, the tuning gist, weather, NOTAM, traffic,
the Follow me relay. Android keeps the self-updating shell.

Two consequences worth knowing:

- **Offline charts are stored differently there.** The Cache API is not usable on the app's
  own origin, so the downloaded CVFR tiles live in the app's container through the Filesystem
  plugin, and the map and the magnifier read them from there. Same chart, same download, no
  service worker involved.
- **Web fixes still arrive without a submission.** Guideline 2.5.2 permits updating the
  interpreted code a WebView runs, so the bundled app checks for a newer web bundle, verifies
  it, and arms it for the **next cold start** — never mid-flight, never on a metered
  connection. A bundle that does not come up is rolled back to the one that did, ultimately to
  the bundle Apple reviewed. Native changes — plugins, permissions, an SDK bump — still need a
  release.

`featureOtaUpdates` (default `true`) is the gist switch for that check: turn it off and the
embedded build stays on the bundle it shipped with until the next release. For maintainers:
`docs/app/ota.js` holds the client, `mobile/scripts/build-ota.mjs` packs a bundle,
`mobile/scripts/bundle-web.mjs` builds the embedded web root, and `tests/ota-updates.spec.js`
and `tests/ota-bundle.spec.js` cover both ends. The one storage key involved is
`navaid.otaInstalling`, which limits a pending bundle to one install attempt — see
[Local storage schema](LocalStorage-Schema).
