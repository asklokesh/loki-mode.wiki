# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.5.17] - 2026-05-04

PATCH release. 7 bugs found via end-to-end testing of v7.5.16 against the real
loki CLI (Bun route). Each bug was tasked individually under the one-agent-one-bug
model, with 3 blind reviewers per fix (correctness + boundary + anti-fabrication).
All 21 reviewers returned APPROVE unanimously.

### Fixed

- **BUG-001 since validation order** (`dashboard/server.py`). The `/api/council/transcripts`
  endpoint short-circuited on missing transcripts dir BEFORE validating the `since`
  query param, so `?since=garbage` returned 200 with empty list when no transcripts
  on disk. Fix: move ISO8601 parsing to run before the missing-dir early return.
- **BUG-002 Bun Python 3.12 micro version** (`loki-ts/src/commands/doctor.ts`). The
  Bun-route Python 3.12 probe requested only `major.minor` and displayed `3.12`
  instead of full `3.12.X`. Fix: probe also requests `micro`. Restores parity
  with bash route which already shows `3.12.13`.
- **BUG-003 iter_min negative values** (`dashboard/server.py`).
  `?iter_min=-5` returned ALL records (no validation). Fix: add
  `Query(default=None, ge=0)`. Now returns 422 on negative; positive and zero
  still accepted.
- **BUG-004 sentrux setup hint redirected to wrong subcommand** (`autonomy/loki`).
  When sentrux binary not on PATH, `loki sentrux gate` said "Run 'loki sentrux
  baseline' for setup hints" -- but baseline ALSO needs sentrux. Fix: every
  not-installed branch now shows `brew install sentrux/tap/sentrux` + curl install
  line + GitHub URL. `init-rules` correctly does NOT show install hint.
- **BUG-005 bash transcript writer hardcoded threshold** (`autonomy/completion-council.sh`).
  `council_write_transcript()` hardcoded `'threshold': 2` in its python3 heredoc
  instead of reading the dynamic `effective_threshold` from `council_vote()` scope.
  Fix: pass effective_threshold as 5th arg (default 0 backward-compat); 5 call
  sites updated.
- **BUG-006 single-record corrupt JSON returns 500 vs list skips** (`dashboard/server.py`).
  List endpoint silently skipped corrupt JSON; single-record raised
  HTTPException 500. Fix: single-record returns 410 Gone with detail naming the
  iteration_id.
- **BUG-007 latest_id KeyError on missing iteration_id** (`dashboard/server.py`).
  `records[0]["iteration_id"]` could KeyError if a transcript shipped without the
  field. Fix: per-file loop now skips records with missing or non-string
  `iteration_id` (with logger.warning); return uses `.get()` defense-in-depth.

### Verified locally

- All 7 bug-fix test suites green (totals after merge: 17 dashboard pytest,
  720 Bun, 200 bash council threshold, 155 sentrux setup hints, plus pre-existing).
- `bash scripts/local-ci.sh` 21/21 PASS.
- 21 blind reviewers (3 per fix x 7 fixes) all returned APPROVE; zero CONCERNs.
- Bun dist rebuilt; bun-parity matrix passes.
- 13 version files at 7.5.17 (vscode-extension intentionally skipped per
  CLAUDE.md v7.2.0 deprecation).

### Verified end-to-end on the real loki CLI before push

- All 4 v7.5.14/15 sentrux features work after `bun install -g loki-mode@7.5.16`:
  help, init-rules, doctor --json sentrux entry, web/dashboard help cross-refs.
- `/api/council/transcripts` endpoint returns correct shape on empty + seeded
  state; 404 on missing single record; 422 on bounds violations.
- The 4 dashboard/server.py merges (BUG-001, 003, 006, 007) had one trivial
  conflict in the test file (different methods at same line); resolved by
  keeping both methods.

### NOT in this release (honest list)

- Dashboard panel visual smoke (Dev C couldn't browser-test); covered indirectly
  by the new component being present in `dashboard/static/index.html`.
- Real-PRD end-to-end exercise of the v7.5.16 council writer (would burn
  provider credits); only synthetic transcripts have been written via the
  test harness.
- The 3 retrospective docs (audit, postmortem, failure-modes) still pending
  unanimous reviewer approval; will ship in a separate retro bundle.

### Migration / rollback

No migration. Each fix is additive or strict bug correction. Rollback:
`npm install -g loki-mode@7.5.16`. No state migrations.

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

