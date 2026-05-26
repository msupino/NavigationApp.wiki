🇮🇱 [עברית](Home-he)

# Airfields dataset

## Overview

`docs/airfields.json` powers the **Show Airfields** overlay, airfield matches in the toolbar search box, snap-on-drop / snap-on-drag near published airfields, and airfield rendering in PNG export. It is separate from `docs/nav-waypoints.json`.

The current dataset contains **16 `LL*`** Israeli airfields. They render as blue triangle markers, with ICAO + localized name labels at higher zoom. A route waypoint placed on the same coordinates hides the airfield marker by proximity.

## Source and verification

The airfield list was assembled from the ForeFlight Israel Base Pack `02-25` / CAAI AIP snapshot and cross-checked against public airport metadata.

- `LLBG`, `LLHA`, and `LLER` were tightened to official AIP ARP coordinates.
- The other 13 entries currently use OurAirports or secondary public sources and should be re-checked against the official AIP during future refreshes.
- `LLEV` is **Ein Vered** (`עין ורד`). It is not Sde Dov. Sde Dov was `LLSD` and is closed.

## File location

`docs/airfields.json` - bundled with the deployed app and fetched lazily through `airfields.json?v=1` when the overlay, search, or snap logic needs it.

The dataset is not the same thing as the BYOP PDFs under `byop/`; those PDFs live at the repo root and are not served by GitHub Pages.

## Format

A single top-level object with an `airfields` array. Each entry is:

```json
{
  "name": "LLEV",
  "he": "עין ורד",
  "en": "Ein Vered",
  "lat": 32.2636,
  "lng": 34.9511,
  "elev_ft": 184,
  "plates": [
    "LLEV_airport_Chart.pdf",
    "LLEV_airport_Circuit.pdf",
    "LLEV_airport_Text.pdf"
  ]
}
```

Field semantics:

- `name` - ICAO code.
- `he`, `en` - localized airfield labels.
- `lat`, `lng` - decimal degrees, WGS84.
- `elev_ft` - field elevation in feet.
- `plates` - matching `byop/*.pdf` filenames for the charts viewer in the inspector.

The app validates every documented field and type. Extra fields are allowed for forward compatibility.

## How NavAid uses it

1. **Overlay** - **Show Airfields** draws each airfield as a blue triangle. Labels appear at zoom 10 and above.
2. **Snap** - dropping or dragging a waypoint within about 18 px snaps to the airfield and adopts the ICAO code. Airfields take priority over nav-waypoints when both are nearby.
3. **Search** - the search box matches ICAO, English name, and Hebrew name. Airfields are listed before nav-waypoint matches.
4. **Hide-on-overlap** - a placed route waypoint at approximately the same coordinates hides the airfield marker.
5. **PNG export** - airfields are drawn into the exported overlay when the toggle is on.
6. **Charts viewer** - clicking a waypoint that matches an airfield shows its BYOP charts grouped by category in the inspector.

## BYOP plates

The repo root `byop/` directory contains **141 PDFs** via Git LFS, about **133 MB**, sourced from the ForeFlight Israel Base Pack `02-25` / CAAI AIP snapshot.

They are **not served by GitHub Pages**. After a file is merged to `main`, direct PDF URLs use:

```text
https://media.githubusercontent.com/media/msupino/NavigationApp/main/byop/<file>.pdf
```

When you select a waypoint whose name matches an airfield ICAO code (e.g. `LLBG`), the inspector shows the airfield's charts grouped by category (Approach, SID, STAR, Ground, VFR/Airport, Other). Click a chip to open the PDF in a full-screen modal viewer with Close, Download, and Open-in-Tab buttons.

The PDFs are fetched via `fetch()` from the media CDN (CORS-enabled), wrapped in a `blob:` URL to bypass `x-frame-options: deny` on the CDN, and displayed in the browser's built-in PDF viewer inside an `<iframe>`.

## Updating the dataset

1. Refresh the source list from the latest CAAI AIP / ForeFlight Israel pack.
2. Verify ARP coordinates, especially for entries that still come from secondary sources.
3. Replace `docs/airfields.json` and keep all documented fields present.
4. Update `airfields.json?v=N` in the app strings/defaults when the dataset changes so installed PWAs refetch it.
5. Update this page and `byop/README.md` if the BYOP pack or plate filenames change.

## See also

- [Nav-waypoints dataset](Nav-Waypoints-Dataset)
- [Map Layers](Map-Layers)
- [Print and Export](Print-and-Export)