# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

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

- Playwright screenshot baseline at `/lab/` (Merge-3 plan's T5/T6/T9).
  Acceptance gates relaxed for this release; baseline captured in
  Merge-8 phase per the SDLC fleet plan.
- Real browser end-to-end (only `curl` smoke tests passed). UI screenshot
  testing scheduled as part of the post-release real-user QA pass per
  the user directive on 2026-05-23.
- Cross-mount pixel diff against the merged dashboard route -- requires
  Merge-4 to land first. Tracked in Merge-8.
- Phase Merge-4 (FastAPI mount into dashboard), Merge-5 (state dedup),
  Merge-6 (sidebar entry), Merge-7 (deprecate `loki web` standalone)
  remain pending.

### Backward compatibility

`loki web` URL changes from `http://127.0.0.1:57375/` to
`http://127.0.0.1:57375/lab/`. The root `/` 307-redirects to `/lab/`
so existing `open http://127.0.0.1:57375/` workflows keep working
transparently. Rule 0 preserved.

## [7.5.28] - 2026-05-23

PATCH release. Phase K MVP + Phase F bug fix + CLI help refresh + token
rotation infra (NPM_TOKEN was rotated externally; v7.5.27 confirmed
shipping to npm + Homebrew after the arc-closing release).

### Phase K MVP (NEW): read-only KPI snapshot

The originally-deferred Phase K (measurable accuracy + efficiency
KPIs) ships an MVP layer today. No per-iteration emission, no
dashboard panel, no benchmark harness yet -- those remain follow-ups.
What ships today:

- **`loki kpis`** -- new subcommand. Pretty-prints accuracy +
  efficiency KPIs derived from existing `.loki/metrics/efficiency/*.json`
  and `.loki/council/votes/round-*.json` state. Zero new
  instrumentation; pure derivation. Missing files yield zero/null
  with explicit notes (no silent failure).
- **`loki kpis --json`** -- machine-readable snapshot. Schema:
  `{schema_version, generated_at, loki_dir, efficiency:{...}, accuracy:{...}, notes:[...]}`.
- **`loki kpis --help`** -- usage.

Efficiency KPIs: iteration_count, total_cost_usd, avg_cost_per_iter,
total_input_tokens, total_output_tokens, total_duration_ms,
avg_duration_ms_per_iteration, model_breakdown, phase_breakdown,
status_breakdown.

Accuracy KPIs: council_rounds, unanimous_rate, approval_rate,
iteration_success_rate.

### Phase F bug fix (CRITICAL)

Real user testing scenario 45 found that
`loki_project_graph_discover` returned EMPTY env vars when the
parent had `.loki/app.json` BUT member dirs had no thin pointers.
Root cause: at `autonomy/lib/project-graph.sh:401-419`, when
`explicit_members` from the parent manifest was non-empty BUT the
sibling walker found 0 discovered members, the intersection produced
an empty `final[]`, which then failed the `[ "${#final[@]}" -gt 0 ]`
guard, so the discovered-members list stayed empty and the function
returned 0 with empty env vars.

Fix: when `members[]` is empty AFTER the sibling walker, adopt the
explicit list from the parent manifest VERBATIM (no intersection
needed). When discovered members exist, fall back to the existing
intersection-narrow semantics.

This unblocks the common "monorepo with one parent manifest, no
thin pointers in each member" pattern documented in the v7.5.23
migration notes. The bug was missed because the Phase F unit tests
use fixtures with thin pointers in EVERY member.

### CLI help refresh

`loki --help` was outdated -- missing `kpis` command and showing
stale examples. Updated:

- Added `kpis [--json]` to commands list (line 431).
- Replaced examples block with grouped 5-section examples (line 511):
  Starting a session / Session ops + observability / Providers + model
  routing / Cross-project context / Memory + learnings / Config +
  dashboard.
- Added Phase A-J feature note + opt-out env var summary at the
  bottom.

