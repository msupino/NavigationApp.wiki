# Google Earth

NavAid can export the planned route as a `.kml` Google Earth tour that automatically flies along the route at the per-leg cruise altitudes from the flight plan, while the route line and waypoints stay clamped to the ground so they remain visible against the terrain.

## Overview

The **✈️ Open route in Google Earth** button (Hebrew: `פתח מסלול ב-Google Earth`) writes a Google Earth `gx:Tour` to a downloaded `.kml` file. Open that file in Google Earth Pro (desktop) or web Google Earth and play the tour to fly the route end-to-end at your planned MSL altitudes — useful for previewing terrain clearance, briefing the route, or sharing a flythrough with someone who isn't a pilot.

## How it works

The export is built by the `flyRoute()` function in [`docs/io.js`](https://github.com/msupino/NavigationApp/blob/main/docs/io.js):

- **Per-leg cruise altitude.** Each waypoint's camera altitude is taken from the matching leg's `inboundAltitude` (feet MSL), converted to metres, and emitted with `<altitudeMode>absolute</altitudeMode>` — so the camera flies at the exact MSL level you set in the [Flight Plan](Flight-Plan) modal, not at a fixed AGL.
- **Ground-clamped route line.** A single `LineString` Placemark draws the polyline. Coordinates are written with `,0` z and `<tessellate>1</tessellate>`, which keeps the line draped on the terrain regardless of the camera altitude.
- **Ground-clamped waypoint markers.** One `Placemark` per waypoint, each a `Point` clamped to the ground and labelled with the NavAid waypoint name (or sequence number).
- **`gx:Tour` with one `gx:FlyTo` per waypoint.** The first `gx:FlyTo` is a `bounce` to the start waypoint; subsequent legs are `smooth` `gx:FlyTo` segments whose duration scales with leg flight time (clamped to 4–45 s). Camera heading at each waypoint is the bearing toward the next.
- **Opens at the start of the route.** A document-level `<Camera>` element points at waypoint 1 the moment the file loads, so you don't have to hunt for the route in Earth.

## How to fly the route

1. Build a route in NavAid and edit the per-leg altitudes in the **📋 Flight Plan** modal so each leg carries its intended cruise level.
2. Click **✈️ Open route in Google Earth** (Hebrew: `פתח מסלול ב-Google Earth`) in the toolbar's **Route** section. Confirm the dialog.
3. NavAid downloads a timestamped `.kml` (e.g. `navaid-flythrough-20260523-140530.kml`).
4. Open **Google Earth Pro** (desktop) or **web Google Earth** and load the `.kml` — drag-and-drop the file onto the Earth window, or use **File → Open** (desktop).
5. In the left **Places** panel, expand the imported document and double-click the **Tour** entry — Google Earth starts the flythrough automatically.
6. Use the **play / pause / speed** controls in the bottom-left tour bar to scrub through the route.

## Tips

- Adjust per-leg cruise altitude *before* exporting; the camera flies at the leg altitude, not a fixed AGL. Re-export after any altitude change.
- The route polyline is ground-clamped, so it stays visible no matter the terrain underneath the camera.
- Re-export after editing the route — the `.kml` is a snapshot, not a live link.
- On macOS Google Earth Pro, set **Tools → Options → Touring → "Camera tilt angle"** to ~70° for a good cockpit-style view of the flythrough.

## Compatibility

- **Google Earth Pro** (desktop) on macOS / Windows / Linux — full `gx:Tour` playback, recommended.
- **Web Google Earth** ([earth.google.com](https://earth.google.com)) — drag-and-drop the `.kml` onto the page; tours play in the browser.
- **Mobile Google Earth** (iOS / Android) — supports `.kml` import from cloud storage (Drive / iCloud); the tour plays but the on-device controls are limited.

## What gets exported

The `.kml` file contains exactly:

- One `gx:Tour` element with one `gx:FlyTo` per leg (camera altitudes in metres MSL, `altitudeMode=absolute`).
- One `LineString` Placemark for the route polyline (ground-clamped via `<tessellate>1</tessellate>`).
- One `Placemark` per waypoint (ground-clamped `Point`, labelled with the waypoint name).
- A single document-level `<Camera>` so Earth opens already framed on the start waypoint.

Notes, the nav-waypoint overlay, the chart base map, and any other NavAid UI state are **not** exported — just the planned route.

## See also

- [Flight Plan](Flight-Plan) — set the per-leg altitudes the camera will fly.
- [Print and Export](Print-and-Export) — PNG, JSON, and the rest of the export menu.
- [Features](Features) — full feature tour.
