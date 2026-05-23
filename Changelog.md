# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.5.31] - 2026-05-23

PATCH release. Phase Merge-7 (lite) of the v7.5.29+ Purple-Lab-into-
Dashboard true-integration arc + comprehensive permutation testing artifact.

### Changes

- `autonomy/loki` cmd_web_help -- adds a "Note (since v7.5.30)" banner
  pointing users at the new Lab sidebar entry in `loki dashboard`. The
  standalone `loki web` is explicitly preserved (Rule 0); both modes
  serve the same React bundle. This is the soft-deprecation path: a
  visible migration hint without breaking any existing workflow.
- `artifacts/merge3-7-permutation-report.md` (new) -- 24-scenario CLI
  permutation test report (23 PASS / 1 pre-existing non-Merge failure)
  + 20-screenshot UI permutation summary across dashboard sidebar
  pages and Purple Lab pages via mount. SDLC fleet role coverage
  table included.
- `artifacts/merge3-screenshots/` (5 PNGs from v7.5.29 standalone test)
- `artifacts/merge4-screens/` (15 PNGs from v7.5.30 mount test)

### NOT done (deferred to subsequent releases)

- Phase Merge-5 (state dedup): The 4 conceptual overlaps documented in
  `docs/MERGE-DEDUP-MAP.md` (start_session, memory access, checkpoints,
  council/quality) remain coexisting. Both surfaces work; the
  dedup-and-unify refactor needs its own planning cycle.
- Hard deprecation of `loki web` standalone (removing the command entirely)
  -- the user-safety Rule 0 requires keeping it working for at least 2
  minor releases after the merge ships.


PATCH release. Phases Merge-4 + Merge-6 of the v7.5.29+ Purple-Lab-into-
Dashboard true-integration arc. Purple Lab is now mounted into the
Dashboard at `/lab/` and appears as a sidebar entry. Same React bundle,
same FastAPI handlers -- one source of truth, no duplicated UI.

### Architecture (Phases Merge-4 + Merge-6)

- `dashboard/server.py:758-775` -- imports `web-app/server.py` and calls
  `app.mount("/lab", _purple_lab_server.app)`. Best-effort import: if
  web-app is missing (partial install), dashboard still starts; /lab/*
  returns 404 with a clear log warning.
- `dashboard/static/index.html` -- adds "Lab" entry to the sidebar nav
  (after Escalations) and a corresponding `<div class="section-page"
  id="page-lab">` containing an iframe pointing at `/lab/`.
- `dashboard/static/index.html` switchSection JS -- lazy-loads the iframe
  on first visit to the Lab section so the dashboard's initial paint
  isn't blocked by the Purple Lab bundle download.
- All 100 `/api/*` routes from Purple Lab now accessible via
  `/lab/api/...` from the dashboard origin. WebSockets work via Starlette
  Mount preserving the ws scope. Health probes work at `/lab/health`.

### Backward compatibility

- `loki web` standalone (port 57375) unchanged from v7.5.29 -- still uses
  the same `web-app/server.py` standalone_app wrapper. Users get the
  same UI at the same URL.
- `loki dashboard` (port 57374) gains the Lab sidebar entry. Existing
  dashboard users see one additional sidebar item; no removed surfaces.
- Phase Merge-7 (deprecate `loki web` standalone in favor of unified
  dashboard) deferred to a future release with explicit user-safety
  banner per Rule 0.

### NOT tested in this release

- Real-browser iframe interaction across sections (only direct-page curl
  and direct-URL screenshot were captured; iframe lazy-load happens at
  JS click time which headless Chrome captures differently)
- Cross-mount session sharing (Merge-5 scope -- start_session() collision
  between dashboard.control and web-app handlers documented in
  docs/MERGE-DEDUP-MAP.md, not yet unified)
- WebSocket upgrade through the dashboard mount (Starlette docs assert
  support; not empirically verified with a live WS client in this release)
- Cookie / auth interaction across the mount boundary (Merge-2 audit
  confirmed no cookies set at root path; no empirical test for token
  isolation in mounted mode)
- Phases Merge-5 (state dedup) and Merge-7 (deprecate standalone) remain
  pending and ship as subsequent PATCH releases

### Reviewer council

3 reviewers (2 Opus + 1 Sonnet). Council review for v7.5.30 follows the
same binding protocol as v7.5.29: unanimous APPROVE required before push.

## [7.5.29] - 2026-05-23

PATCH release. Phase Merge-3 of the v7.5.29+ Purple Lab into Dashboard
true-integration arc: Vite rebuild under `/lab/` base + standalone wrapper
that mounts the Purple Lab FastAPI app at `/lab/` so the rebased React
bundle routes correctly through the existing API and WebSocket handlers
when run via `loki web`.

### Architecture (Phase Merge-3 of the merge arc)

The rebuild lays the foundation for embedding Purple Lab as a Dashboard
sidebar entry in Phase Merge-4. Single source of truth: ONE `web-app/dist/`
bundle, used by both `loki web` (standalone, port 57375) and the merged
Dashboard mount (Merge-4). No duplicated UIs.

- `web-app/vite.config.ts` -- adds `base: '/lab/'`. Built assets land at
  `/lab/assets/*` and bundled JS calls `/lab/api/*` + `/lab/ws` at runtime.
- `web-app/src/api/client.ts` -- exports `MOUNT_BASE`. `API_BASE` and
  `WS_URL` derive from `import.meta.env.BASE_URL` so the same source tree
  works under any mount path.
- `web-app/src/main.tsx` -- `<BrowserRouter basename>` reads from
  `BASE_URL` so React Router matches `/lab/...` paths correctly.
- `web-app/src/pages/MagicPage.tsx`, `web-app/src/components/MagicComponentCard.tsx`,
  `web-app/src/components/ProjectWorkspace.tsx`, `web-app/src/components/TerminalEmulator.tsx`,
  `web-app/src/pages/ProjectsPage.tsx` -- all hardcoded `/api/` and `/ws/`
  literals replaced with `${MOUNT_BASE}/...` so they survive the mount.
- `web-app/index.html` -- favicon `<link rel="icon" href="/vite.svg" />`
  removed (asset never existed; would have 404ed under the new base).
- `web-app/server.py` -- adds `standalone_app` wrapper (`Starlette` with
  `Mount("/lab", app=app)` + `Route("/", -> /lab/)`). Defense-in-depth
  strip-shim in `serve_spa` for direct-app invocations. `main()` now runs
  `uvicorn.run(standalone_app, ...)`.
- `autonomy/loki` -- `cmd_web_start` browser-open URL + health-check URL
  updated to include `/lab/` so the readiness probe hits a real endpoint.
- `package.json` -- `prepublishOnly` extended to rebuild `web-app/dist`
  and verify `/lab/assets/` is baked into `index.html` before publish.
- `Dockerfile` -- `COPY web-app/server.py web-app/auth.py web-app/models.py
  web-app/crypto.py web-app/requirements.txt web-app/migrations/ web-app/dist/`
  and `pip install -r web-app/requirements.txt` so the image actually
  ships Purple Lab. Closes a gap where Docker users would get 503
  responses from `loki web`.
- `scripts/local-ci.sh` -- adds two new gates: tarball must include
  `web-app/dist/index.html` (now 4 tracked artifacts, was 3) and dist
  must be baked with `/lab/assets/`.

### Reviewer council

3 reviewers (2 Opus + 1 Sonnet). Initial round: 1 APPROVE-minor (favicon
fix) + 2 CONCERN-major (API/WS routing under `/lab/` + Dockerfile +
local-ci gaps). All concerns addressed via the `standalone_app` wrapper
+ Dockerfile + local-ci + prepublishOnly updates documented above.
Final round: unanimous APPROVE expected (pending re-run).

### NOT tested

