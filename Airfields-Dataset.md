🇮🇱 [עברית](Airfields-Dataset-he)

# Airfields dataset

`docs/data/airfields.json` currently contains **27** airfields under the
top-level `airfields` array. It powers map markers, search and snapping,
runways/elevation/frequencies/weather, inspector overlays, and chart plates.
It is separate from the layer-specific navigation-waypoint datasets.

Each record has `name` (ICAO or chart code), localized `he`/`en` names,
`lat`/`lng`, and optional reviewed enrichment such as `elev_ft`, frequencies,
runways, plate names, and georeferenced overlay bounds. Bare chart-only rows
may contain only labels and coordinates.

The source and validation contract is encoded in the file metadata and
`tests/airfields-dataset.spec.js`. After a coordinate update, run
`node scripts/sync-airfield-test-arps.js` and the airfield dataset/ARP suites.

## Prior parking coordination

A field the AIP requires parking to be arranged with **before departure** carries a `parking`
object: `rule` (`over1h`, `always`, `heli` or `landing`), and the published `email` / `opsEmail`
/ `phone` where one exists. The flight plan's **Request parking** button reads it — see
[Submit a flight plan](Submit-Flight-Plan#requesting-parking-at-the-destination). Fields that
ask nothing carry no `parking` key at all.

## BYOP plates

`docs/byop/` is a stable public Pages URL space. Deploy keeps one copy at the
production root; staging resolves plate URLs against that shared root to avoid
duplicating the large PDF pack. The inspector opens files named by an
airfield's `plates` data.

Update this page and `docs/byop/README.md` when the pack or filenames change.
Deploy rewrites dataset cache markers automatically, so do not manually bump
an individual `airfields.json?v=` value.
