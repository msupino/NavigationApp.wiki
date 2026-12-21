🇮🇱 [עברית](Keyboard-and-Touch-he)

# Keyboard and Touch

NavAid is primarily a **map** app — most interaction is mouse / touch on the canvas. The keyboard shortcuts that exist are noted here.

## Mouse

| Action | Result |
| --- | --- |
| Click waypoint / note / kite / leg line | Selects on the press; the inspector opens **on the release**, and only if the pointer never moved. See [Inspector](Inspector#opening-and-closing). |
| Double-click route leg | Split the leg at the clicked map coordinate and select the inserted `WP #` waypoint. |
| Double-click the map, a waypoint or a chart point | Zoom in. It does not open the inspector, and a panel already open stays. |
| Drag waypoint / note | Move it. Drag a waypoint near a published navigation waypoint or airfield to snap it. |
| Drag map (no element under cursor) | Pan. |
| Wheel | Zoom. |
| Right-click | Quick actions for whatever is under the pointer — see [Right-click menu](#right-click-menu). **Shift** + right-click opens the browser's own menu. |
| Click in **Add Waypoint** mode | Drop a new waypoint. |
| Click in **Add Note** mode | Drop a new note. |
| Drag the toolbar handle (⋯) | Move the menu bar (computer, when `featureMenubarDrag` is on). On a phone the menu is in the [deck's](Phone-Layout) sheet. |
| Drag the rotate dial | Rotate the map. |
| Tap the rotate dial | Cycle bearing 0° / 90° / 180° / 270°. |

### Right-click menu

On a computer with a mouse, a right-click on the map opens a small menu at the pointer for what is under it:

| Under the pointer | Menu |
| --- | --- |
| Open map | Add to route (*Start route here* on an empty route) · Direct to · Add note here · What's here · VOR course from here · Distance from the aircraft |
| Route waypoint | Insert waypoint after · Rename · then the waypoint panel's own buttons: reset name, add / delete frequency change, hotspot, turning point, Direct to, start the clock, reset the clock, Delete |
| Leg | Insert waypoint here (where you clicked) · then the leg's own buttons |
| Leg kite (heading / time box) | The leg's menu, as on the leg line |
| Chart point, airfield, VOR | Its panel's buttons: Direct to, Add to route, … |
| Note | Edit text · Delete note |

- Right-clicking an item **selects it**, as a click does, so its [inspector](Inspector) opens beside the menu. The menu carries that panel's own buttons with the same icons, the same pressed look (red with a white ring) and the same dimming, so the two always agree.
- **Dimmed, never hidden:** a dimmed item says why when pressed — the route is locked, the last point has no leg after it, no position for *Direct to* or the distance.
- **VOR course from here:** two dropdowns under the item: the station (those in reach, nearest first, with their distance; VOR 1 first choice when it is in reach) and **TO** or **FROM**. Press the item and *What's here* opens for the spot with the course — FROM is the radial the spot is on, TO is that radial −180, the course to fly to the station — e.g. `077°M TO NAT · 13.8 NM`. The map shows it as a dashed arrow: TO from the spot to the station, FROM out of the station through the spot, with a filled circle on the spot — drag the circle to move the spot, and the course follows. When the spot is farther than the station's published coverage, an amber note under the course says it is out of range, with both distances (e.g. *Out of range: BGN covers 40 NM, this spot is 50.0 NM away*); the course is still given. A station that publishes no range (Ramon) gets a note at any distance: *RAM publishes no range: reception here is not assured*. The menu shows the same note under its dropdowns, following the station you pick. Change the station or TO / FROM in the panel; the arrow goes when the panel closes. *What's here* opened any other way (the menu, a long press, a typed coordinate) has the same **VOR course** row, set to *none* until you pick a station. Its spot is a filled dot on the map either way; drag it to move the spot, and the panel's satellite picture follows.
- **Keyboard:** ↑ / ↓, Home / End, Enter. **Esc**, a click elsewhere, a pan or a zoom closes it.
- Mouse only. On a touch screen a long press opens *What's here* ([Phone Layout](Phone-Layout#press-and-hold-the-chart)).

## Touch

Touch parity matches mouse for selection, dragging, pan, zoom, and toolbar controls. Leg splitting is currently a mouse double-click gesture only. Specifics:

- A press only becomes a drag past a few pixels of travel (`touchDragPx`), so a fingertip that never lands quite still still reads as a tap and leaves the waypoint where it is. The rotate dial has its own 8 px threshold (`rotDragPx`) so a sloppy tap still cycles.
- A drag never opens the inspector, and a panel open when the drag starts is hidden for the duration and comes back on release — on a phone it covers the half of the map the point is being dragged towards.
- While a fix is driving the map (recording, **Location**, or a connected simulator) the route layout is locked: waypoints, kites, notes and comm callouts do not move.
- The toolbar scrolls smoothly on iOS (`-webkit-overflow-scrolling: touch`) and stops at its edges (`overscroll-behavior: contain`) so you don't accidentally scroll the page underneath.
- The toolbar uses `100dvh` so iOS Safari's collapsing address-bar doesn't eat the bottom of the menu.

## Keyboard

Closing an inspector during a trackpad scroll keeps the remaining scroll samples from zooming the map exposed beneath it. Map wheel zoom resumes after the gesture pauses or you deliberately move the pointer or press on the map.

| Key | Action |
| --- | --- |
| **Ctrl-F / Cmd-F** | Reveal the nav-WP search and put the caret in it. On a desktop the search is a panel under the menu bar (left in English, right in Hebrew), pinned there unless the gist's `featureSearchDrag` lets it be dragged; on a phone it is a summoned overlay. Escape clears the query, results and examples but keeps the search bar visible, even when already empty. On a desktop the panel stays: it has no ✕ unless the gist's `featureSearchClose` gives it one, and then only ✕ dismisses it. A summoned search always has its ✕. If Enter opened a point's inspector, Escape also closes that inspector, even after scrolling it while focus remains in search. |
| **?** | Open the in-app **keyboard-shortcuts cheat-sheet** (also reachable via the **Shortcuts** button in the toolbar footer). |
| **Ctrl-Z / Cmd-Z** | Undo the last edit, move, or delete. |
| **M** | Toggle the magnifying-glass loupe (zoomed view at the cursor). |
| **+ / − / =** | Zoom the map in / out (numpad ± too). While the magnifier is on, adjusts the loupe zoom instead. |
| **F** | Fit route to view. |
| **A** | Toggle add-waypoint mode. |
| **N** | Toggle add-note mode. |
| **C** | Clear the map (all waypoints and notes). |
| **R** | Reverse route direction. |
| **B** | Toggle show return path (both directions). **Off by default** — the feature ships disabled, so this key does nothing and is not listed in the in-app cheat-sheet until `featureShowReturn` is turned on. |
| **Esc** | Clear search without hiding its bar; close a modal or the current selection's inspector; leave **Add** modes. |
| **D** | Delete the selected waypoint or note (never deletes a frequency-change callout alone). |
| **X** | Delete the frequency-change callout on the selected waypoint. |
| **Z** | Add a frequency-change callout to the selected comm-change waypoint. |
| **Delete / Backspace** | Delete the selected item — frequency callout, waypoint, or note. |
| **Tab** | Move focus across editable inputs in the inspector and flight plan. |
| **Enter** | Commit an inspector / plan field; jump to the first search result. |
| **Arrow keys** | Move focus inside the toolbar where it's a `role=button`. With the rotate dial focused they turn the map instead — see below. |

A key does what its button does — and says no the same way. When the button is dimmed (nothing to fit yet, nothing to undo, the route locked), the key shows the button's reason and does nothing; **D**, **Delete**, **X** and **Z** refuse on a locked route, like the panel's buttons.

### The rotate dial

Tab to the dial and it answers the keys a slider answers: **↑ / →** and **↓ / ←** turn 1°,
**Page Up / Page Down** turn 10°, **Home** puts north up, and **Space / Enter** steps 90° the
way a tap does. See [Bearing dial](Bearing-Dial#from-the-keyboard).

Modals (Flight Plan, charts viewer, plate viewer) close on **Esc** or via the corner **✕** button. The flight-plan modal is also draggable by its title bar.

## Accessibility notes

- The inspector input boxes and toolbar `role="button"` elements have keyboard focus and titles.
- The rotate dial is a real `role="slider"`: it reports its heading as `aria-valuenow` and is
  operable from the keyboard, and it announces separately from the heading field beside it.
- Screen-reader support is partial: the canvas overlay is graphical; the toolbar and inspector are HTML and announce normally.
- Colour palette is high-contrast dark UI; map content contrast depends on the chosen base layer.

## Performance tips

- For very long routes (50+ waypoints) on a low-end device, turn **Highlight diff** off — the halo render is the most expensive draw call.
- The export PNG render is the heaviest operation. NavAid locks map interaction while it is running so the tile grid and overlay stay aligned.
