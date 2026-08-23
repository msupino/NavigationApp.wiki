🇮🇱 [עברית](Offline-and-PWA-he)

# Offline and PWA

NavAid is installable as a PWA on iOS, Android, and desktop. After an online
load, its service worker can serve the cached app shell and fetched datasets.
The active navigation dataset is layer-specific (`cvfr-route-graph.json`,
`lsa-route-graph.json`, or `heli-route-graph.json`). The app projects it into
reporting points, leg altitudes, and comm-change points. Airfields and other
fetched app assets are cached as they are used.

## Offline map packs (pre-download the chart)

For CVFR, Navigation, Low Altitude, and Helicopter charts, use **Download
offline maps** before flight. `offline-tiles.js` explicitly fills the dedicated
`navaid-tiles-v1` cache from the CORS tile mirror. The service worker serves a
matching `flight-maps.com/tiles/` request cache-first only when a pack exists;
a miss goes to the network. Packs survive app-shell service-worker upgrades
and are removed only by the explicit delete action or browser storage tools.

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

**There is no iOS package.** The repository does carry a Capacitor iOS project and CI builds it, but
nothing is published — no App Store listing and no TestFlight build — because a distributed iOS app
needs a paid developer account and a signing identity.

On an iPhone or iPad, use the site in Safari and **Add to Home Screen** (the PWA above). That gives
you the offline shell and the map packs. What it cannot give you is the background GPS the Android
APK has: iOS stops a web app from tracking position with the screen off, so in-flight alerts need
the app in the foreground.

If you want an iOS build, say so — [open an issue](https://github.com/msupino/NavigationApp/issues/new/choose)
or write to <marco@supino.org>. It is a question of demand, not of work already refused.

## Privacy and external data flows

Editing is local by default, but NavAid is not an absolute local-only system:

| Feature | Data sent |
| --- | --- |
| Google Drive (opt-in) | Saved routes and, if enabled, allowlisted settings |
| AI assistant (BYOK) | The prompt/context required for the request, to the chosen provider |
| Flight-plan filing | Pilot, aircraft, route, and filing form fields to the configured filing service |
| Remote tuning configuration | A small GitHub Gist JSON is requested automatically at startup unless `?nogist` or `?gist=0` is used; no route/profile payload is sent |
| Analytics | No third-party analytics runtime is loaded |
| Maps/assets and live aviation/weather | Ordinary asset/map requests plus requests needed to fetch selected live data |

API keys and endpoint/destination overrides remain device-local. BYOP PDFs are
public files served from the stable root `docs/byop/` Pages URL space.
