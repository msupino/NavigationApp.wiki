# Bilingual UI

NavAid ships a fully translated **Hebrew** (RTL) and **English** UI. Switch via the language picker in the toolbar (🌐).

![NavAid Hebrew UI](img/02-overview-he.png)

## How language is chosen

The choice (on every page load) is:

1. `?lang=he` or `?lang=en` in the URL, **else**
2. `navaid.lang` in `localStorage`, **else**
3. Default to Hebrew.

When chosen, the bootstrap sets `<html lang>` and `<html dir>`, persists the choice to `localStorage`, and adds `?lang=…` to the URL so the picked language is shareable.

## Where strings live

- `docs/he/strings.js` — Hebrew dictionary.
- `docs/en/strings.js` — English dictionary.

Both export a `window.S = { … }` object with keys like `tbAddWp`, `tbReverseTitle`, etc. The HTML uses `data-i18n="key"` / `data-i18n-title="key"` / `data-i18n-placeholder="key"` attributes. A small init pass walks the DOM and fills text / title / placeholder from `S`.

Adding a new translated string requires:

1. A new entry in **both** `he/strings.js` and `en/strings.js`.
2. A `data-i18n="newKey"` on the element.
3. A version bump (`?v=…`) on the affected files so the service worker fetches the new copy.

## RTL handling

- `<html dir="rtl">` is set when Hebrew is active.
- The toolbar swaps its handle / collapse icons via CSS logical properties (`inline-start` / `inline-end`).
- The Hebrew page uses an entry-point HTML at `docs/he/index.html` that redirects to `/?lang=he` to preserve a stable, indexable Hebrew URL.

## Nav waypoint names

All 238 nav waypoints carry both an English `name` and a Hebrew `he` field. The map label uses the locale's language; the search box matches both languages and renders `primary / alt`.

## Notes for translators

- The toolbar buttons and titles are user-visible and reviewed; pick the shortest natural phrasing — the toolbar is narrow.
- The inspector strings are also visible and frequently used.
- "Mag var" is a pilot term — in Hebrew use "נטייה מגנטית"; do not invent.
- "CVFR" stays as is in both languages (it's an internationally-recognised acronym).

## SEO

- The page exposes `hreflang` `he`, `en`, and `x-default` alternates so search engines route users to the right language.
- The page title is rewritten to a localized version on language switch; meta description / OG tags follow shortly (see SEO roadmap).
