# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.6.5] - 2026-05-24

PATCH release. B-3c + B-3d fixes complete the memory enrichment chain
started in v7.6.4. After this release, episodes, index, and economics
all reflect real session activity end-to-end.

### Fixed

- **B-3c**: `.loki/memory/index.json topics: []` always empty after a
  fresh session because the topic update path was only triggered by
  consolidated patterns. Users had to run `loki memory consolidate`
  manually for `loki memory index` and the Dashboard Memory Files panel
  to show anything. Fix: `MemoryEngine.store_episode` now also calls
  the new `_update_index_with_episode()` which stamps a lightweight
  topic into `index.json` derived from the episode's phase + goal +
  files_modified. Multiple episodes in the same phase share a topic and
  aggregate cost / tokens / files_touched. Consolidation still refines
  topics from patterns afterward.
- **B-3d**: `loki memory economics` said "No token economics data" while
  `loki kpis` correctly read `.loki/metrics/efficiency/iter-*.json`.
  Two readers, two sources. Fix: `loki memory economics` now prefers
  the canonical kpis source -- aggregates all `iter-*.json` files into
  totals (input/output tokens, cost, duration, by_model, by_phase) and
  prints as JSON. Falls back to legacy `token_economics.json` for
  pre-v7.6.5 sessions. Verified: 2-iteration fixture -> 18,733 tokens,
  $2.077, model + phase breakdown.

### Verified

- Synthetic episode store -> `index.json.topics` has 1 topic with
  `episode_ids`, `files_touched`, `total_tokens`, `total_cost_usd`
- 23/23 local-ci PASS
- No regression: `_update_index_with_pattern` (the consolidation path)
  unchanged

### NOT tested in this release

- End-to-end with a real loki start session (validated next user-test).
- Behavior on .loki/memory dirs with >10k existing episodes (no scale
  test; the per-episode index write is O(1) so should hold).

## [7.6.4] - 2026-05-23

PATCH release. B-3a + B-3b combined fix: episodes now capture real
`files_modified`, `tokens_used`, `input_tokens`, `output_tokens`,
`cost_usd`, and `artifacts_produced` instead of all-zero / empty.

### Fixed

- **B-3a**: Episode writer's `git diff --name-only HEAD` always returned
  empty because loki's per-iteration auto-commit had already rolled the
  new files into HEAD. Fix: capture `_LOKI_ITER_START_SHA` at the top of
  the retry loop (before the provider invocation), then diff against that
  baseline. Adds unstaged changes too (in case auto-commit didn't run).
  Falls back to `HEAD~1` and to `git ls-files --others` for the very
  first iteration.
- **B-3b**: Episode `tokens_used: 0` even when `loki kpis` reported
  thousands. Fix: episode writer now reads
  `.loki/metrics/efficiency/iter-N.json` (same source `loki kpis` uses)
  and populates `tokens_used`, `input_tokens`, `output_tokens`, and
  `cost_usd` on the EpisodeTrace. setattr is wrapped in try/except so
  schema fields that don't exist on older versions are ignored.
- Adjacent: `artifacts_produced` is shadow-populated from
  `files_modified` when the schema field exists and isn't already set.

### Verified

- `bash -n autonomy/run.sh` clean
- 23/23 local-ci PASS

### NOT tested in this release

- End-to-end with a real loki start session (would cost ~$1.50 and
  ~3 minutes). Will validate in the next user-test cycle.
- Schema-level test that `EpisodeTrace.input_tokens` and `.cost_usd`
  fields exist on the current schema (the writer uses setattr +
  try/except so missing fields are safe).

## [7.6.3] - 2026-05-23

PATCH release. B-11 fix.

### Fixed

- **B-11**: `loki quick --help` hung for 10+ seconds because the no-args
  guard at `cmd_quick` only checked `$# -eq 0`, then fell through to
  provider invocation with `task_desc="--help"`. Added explicit
  `--help|-h|help` guard at function entry. Now returns in ~0.4s with
  proper help text.

### Verified

- `time loki quick --help` -> ~0.4s, exit 0, "Usage:" + examples printed
- 23/23 local-ci PASS

### NOT tested in this release

- Whether other `cmd_X` functions have the same fall-through-then-invoke
  pattern (audit deferred to v7.6.4+)

## [7.6.2] - 2026-05-23

PATCH release. Critical real-user bug fixes surfaced by a live `loki start`
session on a fullstack project (EC2Renter). Plus CLI `--help` correctness
fixes from the v7.6.1 bug-hunt.

### Fixed (critical real-user bugs)

- **B-15 CRITICAL**: Dashboard server was killed mid-session by
  `kill_provider_child()`'s `pkill -KILL -P $$` cascade. Dashboard PID
  (started via nohup) remained a direct child of the run.sh until the OS
  reparented it, so the SIGKILL caught it. User saw 200+ browser
  `ERR_CONNECTION_REFUSED` errors and "Dashboard server is not running"
  after just one iteration. Fix: `kill_provider_child()` now reads
  `.loki/pids/*.pid` and `.loki/dashboard/dashboard.pid`, builds a
  protected-PID set, and skips those PIDs in both SIGTERM and SIGKILL
  passes. Provider pipeline children still get killed normally; dashboard
  and app-runner survive.

- **B-17 CRITICAL**: Completion council fired "COMPLETION PROMISE FULFILLED"
  on the very same iteration that "CODE REVIEW BLOCKED" with
  Critical/High findings. False success signal. Fix: completion-check
  inspects the `gate_failures` accumulator; if it contains `code_review`
  or `code_review_ESCALATED`, the completion claim is rejected with a
  clear log and the iteration continues. Memory consolidation and notify
  are NOT triggered on a blocked iteration.

- **B-18 HIGH**: Static analysis silently skipped every `.ts` / `.tsx`
  file with "tsc not on PATH; node --check cannot parse" when the
  project didn't have `typescript` on PATH. Real-world JS/TS projects
  shipped zero static-analysis coverage. Fix: fallback chain --
  `tsc` (if installed) -> `bun --check` (Bun has built-in TS) ->
  `npx --yes -p typescript@latest tsc`. Files are now actually checked.

- **B-16 HIGH**: APP RUNNER tile in Dashboard Overview showed status
  text but wasn't clickable. User couldn't open the running app from
  the tile. Fix: `loki-overview.js _renderAppRunnerCard` now wraps the
  tile in an `<a target="_blank">` when `appRunner.url` is set (or
  falls back to `http://localhost:<port>` when status is running and
