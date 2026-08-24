🇮🇱 [עברית](Map-Layers-he)

# Map Layers

NavAid ships seven base-map layers. Pick one with the **Layer** dropdown in the toolbar's
**View/Set** section; the **Layer opacity** slider directly beneath it dims the one you
picked, and **Base map** (Display) chooses what shows through underneath.

| Layer | Source | Notes |
| --- | --- | --- |
| **CVFR** | flight-maps.com | Default. Israeli combined VFR chart with airspace, NAVAIDs, terrain. |
| **Navigation** | flight-maps.com | Nav-focused chart series. |
| **Low Alt** | flight-maps.com | Low-altitude chart for ultralights. |
| **Helicopters** | flight-maps.com | Helicopter-relevant chart. **Not offered on the live site** — see below. |
| **ATS routes (ENR 6.1)** | CAA AIP — **not** flight-maps.com | The enroute sheet: ATS routes, levels, designators, comm facilities. Amendment 2/25, eff. 02 OCT 25. |
| **Satellite** | Esri World Imagery | Satellite imagery, no labels. |
| **OpenStreetMap** | openstreetmap.org | OSM road / city base. |

> **Helicopters is not offered on the live site.** The layer is built and works, but it is switched off in the deployed configuration (`layerEnabledHelicopters`), so it does not appear in the Layer list. Anyone running their own copy can turn it back on from the tuning gist. The helicopter *route* overlays are a separate thing and still available — see [Extra Layers](Extra-Layers#helicopter-routes).

## ATS routes (ENR 6.1)

The one chart here that is **not** tiles from flight-maps.com. It is the CAA's own AIP sheet,
fetched from their index, reprojected and shipped in the app as a single raster
(`docs/ats-img/ats-routes.png`, bounds in `data/ats-chart.json`). Two consequences:

- **It does not sharpen as you zoom.** About 100 m/px, so it softens past zoom 11 — there is
  no tile set behind it. That is the sheet the CAA publishes.
- **It had to be reprojected.** The sheet is drawn on a conformal cone: on the paper, a degree
  of longitude takes 92.7 pt at the top edge and 96.6 pt at the bottom, tracking cos(latitude),
  which is the opposite of what Web Mercator does. Laid down as printed it would read about
  4 km out at the corners. `scripts/warp-ats-chart.py` rebuilds it from the sheet's own
  graticule — meridians are straight lines meeting at the cone's apex, parallels are circles
  about that apex — and lands within ~0.25 km of the drawn graticule.

Its reporting points ship as `data/ats-route-graph.json` (81 nodes, read off the sheet's own
printed coordinates by `scripts/extract-ats-waypoints.py`), so **Follow chart** hands them to
the route builder while it is showing. It carries no edges: the sheet's route structure —
designators, levels, one-way segments — is not extracted, so there is no auto-routing on it.

## Base map: what sits underneath

**Display → Base map** chooses the map drawn *below* the chart. It defaults to
**OpenStreetMap** (`defaultBaseLayer`), which is what fills in around a chart that covers only
the FIR — but any chart can take that place, which is how two charts are read together:

- **ATS over the satellite image** — Layer: ATS, Base map: Satellite.
- **ATS over CVFR** — Layer: ATS, Base map: CVFR.

Dim the top one with **Layer opacity** (View/Set) to see through it; `baseLayerOpacity`
(default 0.7) sets how strongly the base map itself is drawn. A chart is never laid under
itself, and only one base map is on at a time. Your choice is saved as `navaid.baseLayer`.

## Persistence

Your selection is saved in `localStorage` under `navaid.layer`. Older saved values (`Nav`, `Heli`) are migrated to the new names automatically.

## Tile sources and CORS

- **Only the live site draws from `flight-maps.com`.** The charts are hosted there
  as a courtesy, so every other deployment of this same code — a PR preview under
  `/pr/<n>/`, `/staging/`, a fork, a developer's laptop — draws the identical charts
  from our own mirror at `https://navaid-tiles.supino.org` instead. The check is the
  hostname plus the path, and anything it cannot identify falls back to the mirror.
- PNG export and offline downloads always use that mirror: it serves
  `Access-Control-Allow-Origin: *`, which the canvas export needs. Off the live site
  the displayed tiles are the mirror's too, so export can read them directly.
- **OSM** and **Esri** support CORS directly; PNG export fetches them from origin.

## Native zoom and PNG export quality

PNG export renders each layer at its **maximum practical native tile zoom** (z13 for CVFR), not the on-screen zoom. So even a zoomed-out map view exports at full chart detail. The Map opacity slider is honored in the exported base map, and flight-maps.com tiles outside published chart bounds are skipped as expected blank areas.

## Expanded satellite view

From a waypoint inspector you can open an **expanded satellite view** — a real Leaflet map centred on the point, with pan, a zoom control (the same black-on-white bottom-right control as the main map), a layer dropdown, and a recentre (⌖) button. The four flight-maps.com charts are only selectable up to their tile range; past that zoom they're disabled and the view falls back to Satellite. See [Inspector](Inspector).

## Attribution

Charts and imagery remain © their providers. NavAid is not affiliated with flight-maps.com / CAAI / Esri / OSM.
