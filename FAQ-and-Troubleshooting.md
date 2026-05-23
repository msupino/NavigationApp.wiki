# FAQ and Troubleshooting

## Common questions

### Is NavAid an official flight-planning tool?

No. NavAid is a free hobby project. **Do not use it as the sole source for in-flight navigation**. Always cross-check with current official charts and approved EFB software.

### Does it work outside Israel?

Yes for map display (you can pan anywhere; OSM / Esri cover the world). The **nav waypoints** are Israeli VFR reporting points only.

### Is my route uploaded somewhere?

No. Everything lives in your browser's `localStorage`. Google Analytics tracks page views, no PII.

### Can I use it offline?

Yes — install as a PWA and load your route at least once online to cache the tiles. See [Offline and PWA](Offline-and-PWA).

### Why are the chart tiles sometimes blurry?

The chart provider serves a fixed tile pyramid (z13 max for CVFR). Above that zoom NavAid upscales tiles in the browser. For **printable detail**, use **Save PNG** — it renders at the layer's max native zoom regardless of on-screen zoom.

### Why is the magnetic variation negative?

NavAid uses the **value-added-to-true** convention: `magnetic = true + magVar`. Israel is roughly **5° east** of true north, so the value you add is `−5`. The hint next to the input shows the conventional `(5°E)` form for clarity.

### How do I print just the flight plan, not the map?

Open the Flight Plan modal (📋) and click **Print** — that prints only the table. To print the map, use the **A3** / **A4** frame and **⬇ Save PNG**, then print the PNG.

### Can I share a route?

**Export** a JSON file and send it. The recipient **Imports** it. There is no URL-shareable form yet.

## Troubleshooting

### "My route disappeared after a reload"

Possible causes, in order of likelihood:

1. **Private / Incognito mode** — `localStorage` is cleared when the window closes.
2. **`localStorage` quota exceeded** — saves currently fail silently ([issue #80](https://github.com/msupino/NavigationApp/issues/80)). Try exporting a few routes and clearing them.
3. **You're on a different browser** — `localStorage` is per-browser, per-device.
4. (Rare) Corrupt saved route — older versions silently overwrote a corrupt blob on next save ([issue #73](https://github.com/msupino/NavigationApp/issues/73)).

Always **Export** valuable routes to a JSON file as backup.

### "The Save PNG output looks wrong / blank / clipped"

- Don't pan / zoom / rotate the map while the export is running ([issue #74](https://github.com/msupino/NavigationApp/issues/74)).
- Very large rotated frames at the highest zoom can exceed the safe canvas size and silently fail ([issue #79](https://github.com/msupino/NavigationApp/issues/79)). Try a smaller frame.
- Map opacity slider isn't applied to exports yet ([issue #77](https://github.com/msupino/NavigationApp/issues/77)).

### "Map panning stops working after I drag a waypoint off-screen"

Known blocker — releasing the mouse off the map can leave Leaflet's drag state disabled ([issue #70](https://github.com/msupino/NavigationApp/issues/70)). **Reload** to recover.

### "Nav-waypoint overlay disappeared and won't come back"

If the nav-waypoint file fails to load on first try (transient network), the retry path is broken and only a full reload recovers ([issue #72](https://github.com/msupino/NavigationApp/issues/72)).

### "A note placed on a waypoint won't select"

Hit-test priority gives the waypoint first dibs even though the note paints on top ([issue #71](https://github.com/msupino/NavigationApp/issues/71)). Drag the waypoint or the note slightly apart for now.

### "Hebrew text shows boxes / wrong characters"

Make sure your browser font set includes Hebrew. The page uses the OS default UI font; install Noto Sans Hebrew or Arial Unicode MS if you see tofu.

### "I cleared cache and now NavAid won't load offline"

Open the site once with internet so the service worker re-registers and re-caches the app shell.

### "Bing / Google can't find NavAid"

The site was recently set up for indexing. See SEO progress in the recent commits; you may need to wait a few days for full indexing.

## Reporting a bug

1. Check the [open issues](https://github.com/msupino/NavigationApp/issues).
2. If new, open one — include browser + OS, steps to reproduce, expected vs actual.
3. If urgent and you can fix it, see [Contributing](Contributing).
