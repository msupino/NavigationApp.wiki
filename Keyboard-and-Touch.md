# Keyboard and Touch

NavAid is primarily a **map** app — most interaction is mouse / touch on the canvas. The keyboard shortcuts that exist are noted here.

## Mouse

| Action | Result |
| --- | --- |
| Click waypoint / note / leg label | Select; open inspector. |
| Drag waypoint / note | Move it. Drag a waypoint near a published navigation waypoint or airfield to snap it. |
| Drag map (no element under cursor) | Pan. |
| Wheel | Zoom. |
| Click in **Add Waypoint** mode | Drop a new waypoint. |
| Click in **Add Note** mode | Drop a new note. |
| Drag the toolbar handle (⋯) | Move the toolbar. |
| Click the hamburger (☰) | Collapse / expand the toolbar. |
| Drag the rotate dial | Rotate the map. |
| Tap the rotate dial | Cycle bearing 0° / 90° / 180° / 270°. |

## Touch

Touch parity matches mouse for all of the above. Specifics:

- Tap-and-hold thresholds are tuned for stylus / finger use; the rotate dial uses an 8 px movement threshold so a sloppy tap still cycles.
- The toolbar scrolls smoothly on iOS (`-webkit-overflow-scrolling: touch`) and stops at its edges (`overscroll-behavior: contain`) so you don't accidentally scroll the page underneath.
- The toolbar uses `100dvh` so iOS Safari's collapsing address-bar doesn't eat the bottom of the menu.

## Keyboard

| Key | Action |
| --- | --- |
| **Esc** | Clear the current selection / inspector; leave **Add** modes. |
| **Delete** | Delete the currently selected waypoint or note. |
| **Tab** | Move focus across editable inputs in the inspector and flight plan. |
| **Enter** | Commit an inspector / plan field; close some search results. |
| **Arrow keys** | Move focus inside the toolbar where it's a `role=button`. |

Modals do not yet close on **Esc** — tracked in [issue #86](https://github.com/msupino/NavigationApp/issues/86).

## Accessibility notes

- The inspector input boxes and toolbar `role="button"` elements have keyboard focus and titles.
- Screen-reader support is partial: the canvas overlay is graphical; the toolbar and inspector are HTML and announce normally.
- Colour palette is high-contrast dark UI; map content contrast depends on the chosen base layer.

## Performance tips

- For very long routes (50+ waypoints) on a low-end device, turn **Highlight diff** off — the halo render is the most expensive draw call.
- The export PNG render is the heaviest operation. NavAid locks map interaction while it is running so the tile grid and overlay stay aligned.
