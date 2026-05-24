# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.6.1] - 2026-05-23

PATCH release. Systematic bug-hunt against live v7.6.0 with empirical
validation per finding. Fixed 3 real bugs surfaced by the hunt; retracted
3 fabrications (test-script errors in my own audit); documented 5
deferred bugs with clear reasons.

### Fixed

- **B-7** `dashboard/server.py:3027` -- `get_learning_metrics` raised
  `TypeError: unsupported operand type(s) for +: 'int' and 'str'` when
  legacy events stored `confidence` as a string. Added `_as_num()`
  coercion helper. Endpoint now returns valid JSON 200 instead of 500.
- **B-10** `dashboard/server.py:6400` `serve_spa_catchall` -- requests
  to non-existent `/api/*`, `/lab/api/*`, or `/ws/*` paths previously
  fell through and returned the SPA `index.html` with `text/html`
  content-type. JSON clients silently failed. Now returns
  `JSONResponse 404 {"error":"Not Found","path":...}`. SPA fallback
  for actual SPA routes still works.
- **B-9** `autonomy/loki cmd_doctor_json` -- `loki doctor --json`
  was missing the `loki_mode_version` field that other surfaces
  (`status --json`, `kpis --json`, `--version`) all expose. Added.
  Tools parsing doctor output can now read which Loki version
  produced the report.

### Retracted (my own test-script fabrications)

- B-4, B-6, B-8 -- I previously claimed `loki nonexistent-cmd`,
  `loki start ./nonexistent.md`, and `loki provider set foobar` all
  exited 0. They actually exit 1 correctly. My test script used
  `${PIPESTATUS[0]}` after command substitution (which doesn't capture
  pipeline status) and `echo "exit: $?"` after a pkill chain (which
  captures pkill's exit code, not loki's). Re-tested with direct
  capture: all three return exit 1 as expected. Loki was never broken;
  my audit was.
- "v73.31 display bug" earlier -- visual misread of "v7.5.31" in a
  lower-resolution screenshot. v7.6.1 dashboard shows "v7.6.1"
  correctly. Never had a display bug.

### Deferred to v7.6.2

- **B-3** memory write/read pipeline disconnect (4 sub-bugs: empty
  action_log, tokens_used=0, topics never extracted, economics reads
  from different source than kpis). Needs a refactor of the episode
  writer + topic extractor + economics aggregator.
- **B-11** `loki quick --help` hangs until timeout.
- **B-12** `loki serve --help` actually starts the dashboard (terrible
  UX, not security-critical because dashboard binds 127.0.0.1).
- **B-13** 7 subcommands (`cleanup`, `import`, `pause`, `resume`,
  `setup-skill`, `stats`, `version`) ignore `--help` and execute the
  action. `cleanup` and `import` are mildly destructive.
- **B-14** audit `mcp/server.py` for the same SPA catch-all class as
  B-10 (not yet checked).

### By design (doc-only follow-up)

- **B-5** `LOKI_PROVIDER` env doesn't override `loki status` because
  the saved value in `.loki/state/provider` takes precedence. This is
  consistent across all 10 provider-resolution sites in `autonomy/loki`.
  Adding precedence-order docs to `loki provider --help` in a future
  release.

### Full report

See `artifacts/BUG-HUNT-REPORT-v7.6.1.md` for the empirical validation
table per bug, repro commands, root-cause traces, and fix verification.

## [7.6.0] - 2026-05-23

MINOR release. Real-user validation cycle for the v7.5.29-v7.5.31 Purple-Lab-
into-Dashboard merge arc, plus a critical route-ordering bug fix that real-
user Playwright testing surfaced.

### Critical fix: 22 Purple Lab API routes were dead code

`web-app/server.py` had `@app.get("/{full_path:path}")` (the SPA catch-all)
defined at line 7725, BEFORE the `/api/magic/*`, `/api/deploy/*`,
`/api/sessions/{id}/github/actions/*`, and `/api/sessions/{id}/docs/*`
routes (lines 7764+, 7939+, 8175+, 8484+). FastAPI registers in source order
so the catch-all matched first and the 22 specific endpoints never
registered. They silently returned `text/html` (the SPA index) instead of
JSON. Magic Modules, Vercel/Netlify deploy, GitHub Actions integration,
and docs-generation were all dead in `loki web` standalone AND the
dashboard `/lab/` mount.

Surfaced by: real-user Playwright session on `/lab/magic` captured
`SyntaxError: Unexpected token '<'` in the browser console.

Fix: moved `serve_spa` to the END of `web-app/server.py` (after all
`@app.<verb>` registrations). Verified: `/lab/api/magic/components` now
returns `application/json` `{"count":0,"components":[]}`; SPA fallback
still works for unknown paths.

### Real-user end-to-end validation (the user-test cycle)

Acted as a real user installing v7.5.31 from npm, writing a real fullstack
PRD (Express + HTML notes app), running `loki start`, then running the
generated app. Captured everything in `artifacts/USER-TEST-REPORT-v7.6.0.md`
and `artifacts/ut-screenshots/`.

| UT | Scenario | Result |
|---|---|---|
| UT-1 | Install latest via bun | PASS |
| UT-2 | `loki doctor` text + JSON | PASS (18 required checks) |
| UT-3 | `loki start` on real fullstack PRD | PASS in 180s, cost $1.48 |
| UT-3a | Run the generated app, verify 7 acceptance criteria | PASS 7/7 (curl + browser screenshot) |
| UT-4 | Playwright clicks all 14 dashboard sidebar entries | PASS 14/14, 0 console errors |
| UT-5 | Direct page.goto on 11 Purple Lab routes via /lab/ mount | PASS 11/11, 1 real error found (the route bug above) |
| UT-6 | `loki memory` on real data | PARTIAL (index + timeline OK; retrieve + pattern broken -- B-2 below) |
| UT-7 | `loki provider list/show` | PASS |
| UT-8 | `loki kpis` + JSON validation | PASS (real $1.48 from UT-3 reflected) |

### Other bugs documented (NOT yet fixed; v7.6.1 / v7.7.0)

- **B-2**: `loki memory retrieve` and `loki memory pattern` crash with
  `No module named 'memory'` when run from a project directory outside
  the Loki source tree. PYTHONPATH issue in `autonomy/loki cmd_memory`.
- **B-3**: After a real session, `loki memory index` shows empty topics
  and `loki memory economics` says "No token economics data" even though
  episodes ARE written to `.loki/memory/episodic/` and `loki kpis` correctly
  reports the cost. The enrichment / read path is disconnected from the
  write path.
- **B-4**: `loki nonexistent-cmd` exits 0 instead of non-zero
  (pre-existing, not a Merge regression).
- **B-5**: `LOKI_PROVIDER` env override does not reflect in `loki status`
  output (may be by design; needs clarifying log line).

### Feature requests captured for follow-up

- **F-1**: USAGE.md should be auto-generated for every `loki start`
  (not only when the PRD asks). v7.6.0 ships with the prompt-template
  approach OR a documented best practice in `templates/`.
- **F-2**: Memory browser in Dashboard -- users should be able to click
  through `.loki/memory/episodic/*`, `learnings/*`, `ledgers/*` and read
  individual records.
- **F-3**: "Intelligent, not static" -- nothing hardcoded for testing,
  higher-tier model decides scaffolding. Multi-release effort.

### Reviewer council + workflows
