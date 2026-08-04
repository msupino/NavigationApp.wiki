🇮🇱 [עברית](Nav-Waypoints-Dataset-he)

# Navigation-waypoint datasets

NavAid loads a layer-specific reporting-point file selected by
`navDataPrefix`:

- `docs/data/cvfr-nav-waypoints.json`
- `docs/data/lsa-nav-waypoints.json`
- `docs/data/heli-nav-waypoints.json`

The CVFR file currently contains **172** points under `waypoints`. Its records
use `{name, en, he, lat, lng, report}`; `report` distinguishes mandatory and
on-request reporting points. LSA and helicopter files use their current
top-level `points` schemas.

The CVFR source of truth is the published IAA CVFR chart waypoint reference
table (page 113, 2025 edition). Airfield ARPs are intentionally excluded and
live in `docs/data/airfields.json` with richer metadata.

Verify the current count from the repository root:

```bash
node -e 'console.log(JSON.parse(require("fs").readFileSync("docs/data/cvfr-nav-waypoints.json","utf8")).waypoints.length)'
```

When refreshing data, preserve the current wrapper/schema, compare code and
coordinate changes manually, and run the waypoint/dataset Playwright suites.
Open an issue and submit the change through a feature-branch PR to `dev`.

Deploy rewrites `data/*.json?v=` cache markers to the commit SHA; do not bump
an individual dataset URL manually.
