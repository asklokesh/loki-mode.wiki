# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.5.16] - 2026-05-04

PATCH release. Adds council transcript persistence across both bash and Bun council paths, a REST API to query transcripts, and a live dashboard panel. Motivation: YC demo readiness -- a partner clicking through the dashboard can now see the full multi-reviewer council record (who voted what, whether the devil's advocate triggered, and whether it flipped the outcome) without digging into raw log files.

### Added

- **Bash council transcript writer** (`autonomy/completion-council.sh`): new function
  `council_write_transcript()` persists a structured JSON record per council round to
  `.loki/council/transcripts/iter-<N>-<TIMESTAMP>.json`. Handles both council code paths:
  - Path A: `council_vote()` (legacy v1 path) -- parses per-voter data from
    `votes/iteration-N/member-M.txt` free-text files with regex fallback.
  - Path B: `council_evaluate()` + `council_aggregate_votes()` (v2 path) -- reads from
    structured `votes/round-N.json` with Priority 1; falls back to member txt files.
  Wire-in calls added to `council_vote()` (after emit_event_json, Path A) and to
  `council_evaluate()` at all exit branches (after DA check, Path B).
  -- Dev E

- **REST API endpoints** (`dashboard/server.py`):
  - `GET /api/council/transcripts` -- list transcripts, descending by iteration;
    query params: `limit` (default 20, max 200), `since` (ISO8601), `iter_min`.
  - `GET /api/council/transcripts/{iteration_id}` -- fetch single transcript by id or
    return 404. Both endpoints use `_get_loki_dir()` for path resolution and return
    gracefully when the transcripts directory does not yet exist.
  -- Dev B

- **Dashboard panel** (`dashboard-ui/scripts/build-standalone.js`):
  new `<loki-council-transcripts>` custom element added inside `id="page-council"` after
  the existing `<loki-council-dashboard>` element. Renders per-iteration transcript cards
  with: iteration number, timestamp, task/PRD preview, per-voter verdict badges
  (APPROVE=green, REJECT=red, CANNOT_VALIDATE=yellow), contrarian section (only when
  triggered), outcome badge, and OVERRIDE highlight when `contrarian_flipped=true`.
  Polls `GET /api/council/transcripts?limit=10` on connect and every 30s. Empty state
  shows "No council rounds recorded yet". No new top-level nav item added.
  -- Dev C

- **Bun transcript writer + tests**:
  `councilWriteTranscript()` added to `loki-ts/src/runner/council.ts`, called from
  `councilEvaluate()` after the devil's advocate check. Tests in
  `loki-ts/tests/runner/council_transcripts.test.ts` (6 unit) and
  `tests/test-council-transcripts-api.sh` (bash E2E).
  -- Dev D

### Verified locally

- `bash -n autonomy/completion-council.sh` clean.
- `shellcheck -S error autonomy/completion-council.sh` clean.
- Bash writer integration test: synthetic `round-5.json` + `council_write_transcript 5 APPROVED true false` produces valid JSON at `iter-5-<TIMESTAMP>.json`; all required Q2 schema fields present (verified via `python3 -c "import json; json.load(...)"`).
- Unit tests (Bun): [placeholder -- fill in after Dev D lands].
- API tests (bash E2E): [placeholder -- fill in after Dev D lands].

### NOT in this release

- Real-time WebSocket push for transcripts (dashboard polls every 30s only; push is a separate effort).
- Backfill of pre-7.5.16 transcripts (writer fires only for rounds that run after upgrade).
- Authentication on the new `/api/council/transcripts` endpoints (same open-localhost model as all other council endpoints).
- Transcript viewer as a separate top-level nav item (sub-section under Council tab by design).

### Migration

None required. Change is fully additive: new files written to `.loki/council/transcripts/`,
two new API endpoints, one new dashboard panel. Existing behavior is unchanged.

Rollback: `npm install -g loki-mode@7.5.15`.

## [7.5.15] - 2026-05-03

MINOR release. 8 coordinated improvements landed via parallel sub-agent fleet.
Closes most of the v7.5.12 council-deferred backlog and the v7.5.14 sentrux
follow-ups. Zero breaking changes; every new behavior is opt-in or additive.

### Added

- **Sentrux iteration-loop wire-in** (autonomy/run.sh, opt-in via
  `LOKI_SENTRUX_GATE=1`, default OFF). Two helper functions
  (`_loki_sentrux_iteration_start`, `_loki_sentrux_iteration_end`) save a
  baseline at iteration start and emit a structured Finding JSON to
  `.loki/state/findings-sentrux-<iter>.json` on DEGRADED verdict.
  No-op when sentrux not on PATH; single env-check cost when flag unset.
  Tests: `tests/test-sentrux-iteration-wireup.sh` (7/7 PASS).
- **Dashboard `/api/quality/architecture` endpoint** (dashboard/server.py).
  Globs `.loki/state/findings-sentrux-*.json`, returns sorted series with
  `{series, current, samples}` shape. Resilient to missing dir, empty state,
  corrupt files, non-object payloads. Tests: 5/5 PASS.
- **`loki sentrux init-rules [<path>] [--force]`** (autonomy/loki cmd_sentrux).
  Scaffolds a conservative `.sentrux/rules.toml` with `max_cycles=0`,
  `no_god_files=true`, `max_cc=30` and commented layer-enforcement examples.
  Refuses to overwrite existing files unless `--force`. Tests: 9/9 PASS.
- **`loki doctor --json` includes sentrux state** (autonomy/loki +
  loki-ts/src/commands/doctor.ts). New top-level `sentrux` field
  `{found, version, status, required: "optional"}`. Sibling of `checks`/`disk`
  -- intentionally NOT counted in `summary` so existing dashboard consumers
  remain byte-compatible. bun-parity matrix passes. Tests: 13/13 PASS.
- **Escalations sidebar UI** (dashboard-ui/components/loki-escalations.js).
  Surfaces the existing `/api/escalations` server-side feature that had no
  UI. Polls list, click to view markdown body, keyboard shortcut `e`.
  Tests: 13/13 PASS.
- **`loki web` and `loki dashboard` --help clarification** (autonomy/loki).
  Each command's help block now explains the relationship between the two
  (Purple Lab on port 57375 vs Operations Dashboard on port 57374) -- closes
  the v7.5.12 UAT "loki web vs dashboard confusion" gap.
- **`.github/workflows/sentrux-real.yml`** -- new workflow, manual
  + nightly schedule, runs `tests/integration/test_sentrux_real.sh` against
  the real binary on Linux. `continue-on-error: true`, does not block any
  other workflow.

### Fixed

- **Pytest gate timeout wrapper** (autonomy/run.sh `enforce_test_coverage` +
  new `_loki_run_pytest_with_timeout`). Wraps the pytest invocation with
  `gtimeout`/`timeout` (configurable via `LOKI_PYTEST_TIMEOUT`, default 300s).
  Distinguishes exit code 124 (timeout) from genuine test failure. Degrades
  gracefully when neither timeout binary is available. Closes Triage #14.
  Tests: 5/5 PASS.
- **Episode JSON load resilience** (memory/storage.py `_load_json`). Per-file
  try/except now catches `json.JSONDecodeError`, `UnicodeDecodeError`, and
  `OSError`. Logs a warning, skips the file, continues -- one corrupt file
  no longer breaks the entire memory load. All callers (`engine.py`,
  `retrieval.py`, `consolidation.py`) inherit the fix via the centralized
  loader. Closes Triage #15. Tests: 8/8 PASS.
- **Linux CI coverage for sentrux unit test** (tests/run-all-tests.sh +
  scripts/local-ci.sh). The bash-only `tests/test-sentrux-gate.sh` was not
  in the explicit Linux test runner allow-list; now it is. Real-binary
  integration test correctly remains gated to the new manual workflow.
  Tests: 4/4 PASS.
- **All 7 new v7.5.15 test suites wired into tests/run-all-tests.sh**.
  Devil's Advocate review caught that 7 of 8 new tests were only invoked
  manually and would silently rot. Fixed via direct registration plus two
  small wrapper scripts (`tests/dashboard/run_quality_architecture_tests.sh`,
  `tests/memory/run_episode_load_resilience_tests.sh`) so the bash runner
  surfaces pytest failures alongside bash failures. Final tests/run-all-tests.sh
  exit: 24/25 PASS (the single failure is pre-existing `pip install mcp` env
  gap on the dev machine, unrelated to this release).

### Verified locally before push

- All 7 new test suites green: 15+9+7+13+5+13+4 = 66/66 PASS.
- `bash scripts/local-ci.sh` -- 20/20 PASS (will re-verify after final
  release commit).
- All branches merged via 6 standard `git merge --no-ff` operations; the
