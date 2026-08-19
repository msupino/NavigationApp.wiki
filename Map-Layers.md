🇮🇱 [עברית](Map-Layers-he)

# Map Layers

NavAid ships six base-map layers. Pick one with the **Layer** dropdown in the toolbar's **View** section.

| Layer | Source | Notes |
| --- | --- | --- |
| **CVFR** | flight-maps.com | Default. Israeli combined VFR chart with airspace, NAVAIDs, terrain. |
| **Navigation** | flight-maps.com | Nav-focused chart series. |
| **Low Alt** | flight-maps.com | Low-altitude chart for ultralights. |
| **Helicopters** | flight-maps.com | Helicopter-relevant chart. **Not offered on the live site** — see below. |
| **Satellite** | Esri World Imagery | Satellite imagery, no labels. |
| **OpenStreetMap** | openstreetmap.org | OSM road / city base. |

> **Helicopters is not offered on the live site.** The layer is built and works, but it is switched off in the deployed configuration (`layerEnabledHelicopters`), so it does not appear in the Layer list. Anyone running their own copy can turn it back on from the tuning gist. The helicopter *route* overlays are a separate thing and still available — see [Extra Layers](Extra-Layers#helicopter-routes).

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
