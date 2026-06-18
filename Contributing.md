🇮🇱 [עברית](Contributing-he)

# Contributing

NavAid is a small, opinionated project. Contributions are welcome — please keep them focused.

## Ground rules

- **No build step**. Plain HTML / CSS / JavaScript. No bundler, no transpiler, no JSX, no TypeScript. If you need a build for your idea, NavAid is the wrong project.
- **No new runtime dependencies** beyond Leaflet (CDN), the leaflet-rotate plugin (CDN), and `navaid-tiles.supino.org` (export tile mirror for chart layers).
- **Bilingual or nothing**. Every user-visible string lives in both `docs/i18n/he/strings.js` and `docs/i18n/en/strings.js`.
- **Persist via `navaid.*` keys only**. Document new keys in [LocalStorage Schema](LocalStorage-Schema).
- **Keep `?v=` placeholders consistent** in `docs/index.html`; CI enforces one shared value and Deploy rewrites it to the branch short SHA. Do not manually bump it per commit. Dataset fetch URLs such as `airfields.json?v=N` are bumped only when that dataset changes.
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
6. Run the relevant local checks. At minimum, run `node --check` on changed JS files; CI runs the full JS / JSON / XML / HTML lint suite.
7. Push to `dev`, confirm CI / Deploy ran, and test in https://msupino.github.io/NavigationApp/staging/.

## Reviewing

- Bug fixes ship straight to `dev` and get reviewed in the PR to `main`.
- Larger features get a code review on the `feature → dev` PR.
- The recurring multi-model code review is documented in the [recent agent runs](https://github.com/msupino/NavigationApp/issues?q=is%3Aissue+label%3Abug); take ~5 minutes to skim the open list before adding a new feature so you don't compound a known bug.

## Issues

Have an idea for an enhancement or want to submit a bug?  
Open an issue at **[github.com/msupino/NavigationApp/issues](https://github.com/msupino/NavigationApp/issues)**.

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

The source app version intentionally stays at `1.0`. Deploy appends the
branch short SHA in the published app, for example `v1.0-abc1234`, so the
toolbar identifies the exact deployed commit without requiring manual version
bumps. Updates to `CHANGELOG.md` still accompany promotion batches.

## Code of conduct

Be kind. The project is a hobby; reviewers respond fastest to PRs that are scoped, well-described, and tested.