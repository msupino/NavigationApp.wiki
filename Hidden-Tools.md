🇮🇱 [עברית](Hidden-Tools-he)

# Hidden and hard-to-find tools

NavAid keeps a few surfaces out of the normal UI. Some are **URL-gated** — they do not exist at all until a parameter is present. Others are visible but easy to never notice, because they hang off a small unlabelled icon.

## URL-gated (invisible without the parameter)

| URL | Opens | Notes |
| --- | --- | --- |
| `?tune=1` | [Tuning Panel](Tuning-Panel) — every drawing constant as a live slider | Also `?tune`, `?dev=tune`, `#tune`. See its own page. |
| `?editor=1` | Map-data editor — digitize points and polygons by hand, export JSON to paste back | Exact form only: `?editor=1`. |
| `?align=1` | Overlay-align mode — reveals the "Align overlays" checkbox in **Extra layers** for nudging chart plates into position | Exact form only: `?align=1`. |

Example: `https://navaid.supino.org/?editor=1`

None of these are persisted. Reload without the parameter and the tool is gone, along with its toggle.

### Map-data editor (`?editor=1`)

A small floating panel with two modes:

- **Point** — click the map to drop draggable point markers (waypoints).
- **Polygon** — click to add vertices; double-click or **Finish** closes the ring (LSA bubbles, airspace areas).

It exports JSON for pasting back into a dataset. Deliberately self-contained — its own Leaflet layer and localStorage, no coupling to the route model — so it cannot corrupt a real route. Points and polygons are tagged with the active base layer and are only shown and exported for that layer.

### Overlay align (`?align=1`)

Turns on a checkbox in Extra layers. With align mode active, a plate overlay can be selected and nudged/scaled so its features line up with the chart underneath.

## Not hidden, but easy to miss

These are always present; they just have no text label.

| Surface | Where |
| --- | --- |
| **Simulator** ([Simulator Connect](Simulator-Connect)) | ✈ icon at the far right of the menu bar — SimConnect bridge for MSFS / Little NavMap |
| **AI assistant** ([AI Assistant](AI-Assistant)) | Round chat bubble, bottom-right of the map |
| **GPS recording** ([GPS Track Recording](GPS-Track-Recording)) | ⏺ footer icon — Stop saves the flown track to your routes |
| **Live location** | 📍 footer icon — own-ship on the map, no recording |
| **Magnifier settings** | Appears only while the magnifying glass (**M**) is on — drag its header to move |
| **Mosaic** | Inside **Charts**, hidden until its manifest loads |
| **Reference links** (repo, wiki, issues, about, privacy, terms) | Behind the **⋯** button on the desktop menu bar; hidden entirely on phones |

## Related switch, not a tool

| URL | Effect |
| --- | --- |
| `?nogist` (or `?gist=0`) | Skip the remote tuning gist and run on the baked-in defaults alone — for reproducing a bug without the live gist's overrides, or testing shipped defaults |

---

See also: [Tuning Panel](Tuning-Panel) · [Keyboard and Touch](Keyboard-and-Touch) · [Settings and Persistence](Settings-and-Persistence)
