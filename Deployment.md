🇮🇱 [עברית](Deployment-he)

# Deployment

NavAid is a static GitHub Pages application assembled by
`.github/workflows/deploy.yml`.

## Public URLs

| Target | URL |
| --- | --- |
| `main` production | https://navaid.supino.org/ |
| `dev` staging | https://navaid.supino.org/staging/ |

`docs/CNAME` configures the `navaid.supino.org` custom domain. The trusted
Pages artifact maps `main/docs/` to `/` and `dev/docs/` to `/staging/`.

Pull requests do **not** receive a public executable preview. For a PR, the
workflow adds that head under `/pr/NNN/` only inside the run-scoped artifact,
serves it from `127.0.0.1` for Playwright, and skips the Pages deploy job. This
keeps unreviewed JavaScript away from production `localStorage`, service
workers, and caches.

## Branch workflow

All changes use an issue and feature branch from updated `dev`, then a PR to
`dev`. Direct pushes to `main` or `dev` are not the normal workflow. A reviewed
`dev` release is promoted to `main` by maintainers through a separate PR.

## Workflow outline

1. `lint` mechanically runs `node --check` for every `docs/app/**/*.js` and
   `docs/i18n/**/*.js`, plus `docs/sw.js`; it also validates the current JSON,
   HTML, XML, spelling, and shared cache-bust placeholders.
2. `build` checks out `main` and `dev`, assembles production/staging, and
   rewrites `?v=`, dataset URLs, `NavAid.version`, and the service-worker cache
   name to each branch's short SHA.
3. On PRs, `build` adds only the current head to the run artifact for local
   artifact E2E. Checkout credentials are not persisted and the test job has
   read-only permissions.
4. On trusted non-PR runs, `deploy` receives only `pages: write` and
   `id-token: write` and publishes with `actions/deploy-pages`.

Pages publishes are serialized with `cancel-in-progress: false`.

## CI and rollback

`.github/workflows/ci.yml` runs the complete Playwright suite against a local
server. The Deploy PR job separately tests the rewritten artifact subset.

Rollback production by opening an issue and a revert/repair PR through the
same reviewed branch path. Do not bypass review with a direct `main` push.

## Cache busting

Source `?v=` values are equal placeholders. Deploy replaces them and the
source `NavAid.version: '1.0'` suffix with the short SHA automatically; authors
do not manually bump those values per change.
