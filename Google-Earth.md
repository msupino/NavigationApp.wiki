🇮🇱 [עברית](Google-Earth-he)

# Google Earth — fly your route

## What it does

NavAid exports your route as a Google Earth `.kml` tour — a `gx:Tour` containing one `<Camera>` waypoint per leg. Open the file in **Google Earth Pro** and Earth flies the camera along your route at the per-leg altitudes from your flight plan, while the route line and waypoint markers stay clamped to the ground for context.

The toolbar button (in the **Route** section) is labelled:

- English: **✈️ Open route in Google Earth**
- Hebrew: **✈️ פתח מסלול ב-Google Earth**

## When to use it

- Pre-flight visualisation of the terrain along the route.
- Briefing — showing passengers or students what the flight will look like from the cockpit.
- Sanity-checking obstacle clearance against terrain at the planned cruise altitudes.
- Teaching VFR navigation and pilotage.

## How to fly your route — step by step

1. Build a route in NavAid (see [Quick Start](Quick-Start)).
2. Open the **📋 Flight Plan** and set per-leg **Speed** and **Altitude** for each leg. The flythrough uses both — altitude for the camera height, speed (with leg distance) for how long Earth dwells on each leg.
3. In the toolbar **Route** section, click **✈️ Open route in Google Earth** and confirm the prompt.
4. NavAid downloads a timestamped file, e.g. `navaid-flythrough-2026-05-23.kml`.
5. Open the file in **Google Earth Pro Desktop** (free download: <https://google.com/earth/versions>) — double-click the `.kml` or use *File → Open*. Earth zooms to the route start.
6. In the **Places** panel on the left, find the imported `NavAid flythrough` document and expand it. Select the **Fly the route** tour, then press the **Play ▶** button at the bottom of the Places panel (the one with the clock icon). Earth flies the camera along the route.

## What's in the KML

NavAid writes a single `.kml` document containing:

- A **`<name>`** of `NavAid flythrough` (Hebrew: `NavAid טיסה`).
- A leading `<Camera>` so Earth opens already framed on the route start.
- A **route polyline** — `<Placemark>` named `Route` (Hebrew: `מסלול`) with a `<LineString>` of the waypoint coordinates. The line is **clamped to the ground** (`tessellate=1`, no `altitudeMode=absolute`), styled magenta-cyan (`ff3399ff`), 3 px wide.
- A **placemark per waypoint** — `<Placemark><Point>` at each waypoint, also at ground level (`,0` altitude in the coordinates).
- A **`<gx:Tour>`** named `Fly the route` (Hebrew: `טוס את המסלול`) containing a `<gx:Playlist>` with one `<gx:FlyTo>` per waypoint:
  - `<gx:flyToMode>` — `bounce` for the first waypoint, `smooth` for the rest.
  - `<gx:duration>` — derived from the leg's distance ÷ speed (in hours), then `× 60 × 4` to get seconds, clamped to **4 – 45 s** so very short legs don't blur past and very long legs don't drag.
  - `<Camera>` with `<longitude>`, `<latitude>`, `<altitude>` (the leg's `inboundAltitude` in **feet, converted to metres** via `× 0.3048`), `<heading>` (true bearing toward the next waypoint), `<tilt>` fixed at **70°**, `<roll>` 0, and finally `<altitudeMode>absolute</altitudeMode>` (MSL — order matters; if `altitudeMode` isn't last, Google Earth ignores it and the eye ends up miles up).

The MIME type on the download is `application/vnd.google-earth.kml+xml`.

## Tips & caveats

- **Altitudes are MSL**, not AGL — they are exactly the per-leg altitudes from your flight plan, just converted from feet to metres. If your flight plan is empty, NavAid falls back to **2000 ft MSL** per leg.
- **The route line itself is on the ground** — only the camera moves at altitude. This keeps the visual reference (where the line meets the terrain) honest while the camera shows what you'd see from the cockpit.
- **Google Earth Web** has limited and inconsistent tour playback. For a smooth flythrough, use **Google Earth Pro Desktop** (free).
- The **camera tilt is a fixed 70°** (a slightly tilted-forward view, balanced between forward visibility and terrain context). You can adjust it interactively in Google Earth (mouse-drag the orientation widget or use *Shift + arrow keys*).
- **High terrain** can momentarily clip the camera if a leg's altitude is below the terrain along that leg. Raise the leg's altitude in the Flight Plan and re-export.
- The **first waypoint** uses a `bounce` flyTo so Earth jumps to the start; subsequent legs use `smooth` for a continuous flythrough.
- Heading at each waypoint points toward the **next** waypoint; the last waypoint reuses the previous heading so the camera doesn't snap around at the end.

## Troubleshooting

- *"Tour does nothing in Google Earth Web"* — open the same KML in **Google Earth Pro Desktop** instead. The `gx:Tour` extension isn't reliably supported on Earth Web.
- *"Camera dives underground"* — a leg altitude is below the local terrain. Raise that leg's altitude in the Flight Plan and re-export.
- *"Tour is too fast / too slow"* — leg duration is `distance ÷ speed`, clamped 4–45 s. To slow a leg down, lower its speed in the Flight Plan; to speed it up, raise its speed.
- *"The eye ends up miles above the route"* — you may have edited the KML and reordered the `<Camera>` children; `<altitudeMode>` must come **last** for Google Earth to honour it.
- *"Play button does nothing"* — make sure the `Fly the route` tour entry (clock icon) is selected in the **Places** panel before pressing Play.

## See also

- [Flight Plan](Flight-Plan) — set the per-leg altitudes and speeds the camera uses.
- [Print and Export](Print-and-Export) — the broader export options (PNG, JSON, KML).
- [User Guide](User-Guide) — every toolbar button explained.