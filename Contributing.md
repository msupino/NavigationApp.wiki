# Contributing

NavAid is a small, opinionated project. Contributions are welcome — please keep them focused.

## Ground rules

- **No build step**. Plain HTML / CSS / JavaScript. No bundler, no transpiler, no JSX, no TypeScript. If you need a build for your idea, NavAid is the wrong project.
- **No new runtime dependencies** beyond Leaflet (CDN), the leaflet-rotate plugin (CDN), and `images.weserv.nl` (CORS proxy for chart tiles).
- **Bilingual or nothing**. Every user-visible string lives in both `he/strings.js` and `en/strings.js`.
- **Persist via `navaid.*` keys only**. Document new keys in [LocalStorage Schema](LocalStorage-Schema).
- **Always bump `?v=N`** in `docs/index.html` for any changed `core.js` / `draw.js` / `interact.js` / `io.js` / `ui.js` / `style.css` / `*/strings.js`. Stale-cache bugs are the most common Pages footgun.
- **`dev` is the default**. Push features to `dev`. Promote to `main` via PR when ready.

## Workflow

```bash
git switch dev
# ...code...
git add <files>
git commit -m "Short imperative description"
git push origin dev

# Open a PR dev → main when stable
gh pr create --base main --head dev --title "..." --body "..."
```

For larger features, branch off `dev`:

```bash
git switch dev
git switch -c feature/<topic>
# ...code, push...
gh pr create --base dev --head feature/<topic> --title "..."
```

## Code style

- 2-space indentation in JS / HTML / CSS.
- Single quotes in JS, double in HTML attributes.
- Avoid clever one-liners in hit-test / draw code — clarity beats brevity.
- Comments should explain **why**, not what.
- Don't add narrating comments (`// increment x`).

## Adding a feature

1. Open an issue describing the user-visible change.
2. If the change touches state, define the persistence key first (in [LocalStorage Schema](LocalStorage-Schema)).
3. Wire the toolbar control in `index.html` with `data-i18n*` attributes.
4. Add Hebrew + English strings.
5. Implement in the relevant module (`core.js` / `draw.js` / `interact.js` / `io.js` / `ui.js`).
6. Bump `?v=N` in `docs/index.html` (and the matching `he/index.html` / `en/strings.js` references where relevant).
7. Push to `dev`, test in https://msupino.github.io/NavigationApp/staging/.

## Reviewing

- Bug fixes ship straight to `dev` and get reviewed in the PR to `main`.
- Larger features get a code review on the `feature → dev` PR.
- The recurring multi-model code review is documented in the [recent agent runs](https://github.com/msupino/NavigationApp/issues?q=is%3Aissue+label%3Abug); take ~5 minutes to skim the open list before adding a new feature so you don't compound a known bug.

## Issues

Severity labels:

| Label | Meaning |
| --- | --- |
| `bug` | Confirmed bug. |
| `blocker` | Crash, broken core flow, data loss. |
| `high` | User-visible, frequent path. |
| `medium` | Real bug, less common path. |
| `low` | Minor / polish. |
| `enhancement` | Net-new feature. |
| `documentation` | Wiki / README / inline docs. |

Use **one severity label** for bugs.

## Releases / versioning

There is no semver. The footer in the toolbar shows a `v1.NNN` build number that's bumped on each meaningful `main` deploy. Updates to the `CHANGELOG.md` accompany each batch.

## Code of conduct

Be kind. The project is a hobby; reviewers respond fastest to PRs that are scoped, well-described, and tested.
