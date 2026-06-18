# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.65.0] - 2026-06-17

### Memory subsystem hardening (wave-6 bug-hunt)

A dedicated hardening pass on the memory subsystem (storage.py, engine.py,
retrieval.py, consolidation.py, token_economics.py). The headline is a real
data-integrity fix; the rest is defensive robustness against corrupt or
hand-edited records. Reviewed by a 3-reviewer council (2 Opus + 1 Sonnet) to
unanimous approve. Full Python test suite: 1248 passed, 11 skipped.

Data-integrity (the real HIGH):
- Lost-update under concurrent writes: `storage._decay_semantic` /
  `_decay_episodic` / `_decay_skills` and `engine._update_index_with_episode` /
  `_update_index_with_pattern` previously read a JSON state file under one lock
  scope, mutated in memory, then wrote under a separate lock scope. A concurrent
  `save_pattern` / `store_episode` landing between the read and the write was
  silently clobbered (dropped patterns, under-counted index totals). All sites
  now hold ONE exclusive file lock across the full read-modify-write, mirroring
  the already-correct `save_pattern` template. This completes the v7.58.0
  lost-update fix, which had been applied unevenly. Cross-process safe (fcntl
  flock on the sidecar lock file).

Defensive robustness (corrupt / hand-edited records; no live writer emits these
values, schema validation enforces ranges):
- Null-field guards across every score/keyword path that does arithmetic or
  `.lower()` on a raw record field: `boost_on_retrieval`, `apply_decay`,
  `calculate_importance` (importance, phase, category), `_score_result`,
  `_keyword_search_semantic` / `_anti_patterns` / `_skills` / `_episodic`,
  `optimize_context` (confidence, usage_count), and the engine search /
  update-pattern confidence + usage_count paths. An explicit `null` field no
  longer crashes a query with TypeError / AttributeError. The guard preserves a
  legitimate stored `0.0` (is-None check, not truthiness) where 0.0 is
  meaningful (importance, confidence).
- Path-traversal hardening: `engine.store_skill` and `storage.save_episode`
  now sanitize the filename / validate the date component before building the
  on-disk path, matching `save_skill`. A poisoned skill name or episode
  timestamp (`../../../tmp/evil`) can no longer escape the memory root.
- `_cleanup_stale_locks` now probes a stale lock with a non-blocking flock
  before unlinking, so a long-running (>5min) live writer's lock is not removed
  out from under it.

Correctness:
- consolidation: cluster-merge dedup now appends the saved pattern to the
  in-memory set so two similar clusters in one run dedup correctly (no more
  near-duplicate patterns); zettelkasten link-count is incremented only for
  links that actually persisted.
- retrieval Layer-2 progressive budget now trims topic summaries to the
  remaining budget (mirroring Layer 3) instead of all-or-nothing admission.
- retrieval topic-relevance ranking now reads the keys the writer actually
  emits (`id` / `summary`), so the previously-inert layer-1 ranking works.
- token_economics `optimize_context` is now strict-by-default (never exceeds
  the stated budget); a previously-hardcoded 10% overage is now an explicit,
  documented, opt-in `slack_ratio` parameter (default 0.0).

Test infrastructure:
- pytest.ini now collects hyphen-named Python test files
  (`python_files = test_*.py test-*.py`). The repo had long carried hyphen-named
  tests (e.g. test-memory-retrieval-bugs.py, test-memory-consolidation-merge.py)
  that the default `test_*.py`-only pattern silently skipped, so their
  regression guards never ran under `pytest tests/`. They now do.

## [7.64.0] - 2026-06-17

### Wave-5 bug-hunt fixes (server.py, mcp, app-runner) + coverage gate repair

Eleven bugs found by a read-only adversarial sweep of previously un-hunted live
surfaces, each re-verified against source and fixed with a non-vacuous regression
test (proven to fail pre-fix). Plus the every-release Coverage check, red since it
gained a threshold, root-caused and fixed.

- **Coverage CI gate repaired** (.github/workflows/coverage.yml): the job ran
  `bun test --coverage --coverage-reporter=lcov`, which writes lcov.info but pipes
  NO text summary, so the `^All files` line-% parse found nothing and the gate
  failed every run ("could not parse line coverage"). Now emits BOTH `text` (for
  the parse) and `lcov` (for the artifact), and strips ANSI before parsing.
- **/api/logs secret redaction** (dashboard/server.py): the endpoint returned raw
  session-log lines while its sibling /api/app-runner/logs redacted; now both run
  through the same redactor (sk-ant-/ghp_/Bearer/AWS secrets no longer leak).
- **WebSocket broadcast backpressure** (dashboard/server.py): one stalled client
  could freeze the broadcast + the 2s state pusher for all clients; sends now run
  concurrently with a per-client timeout and a dead client is dropped.
- **Cost/metrics/budget endpoints hardened** (dashboard/server.py): a corrupt
  efficiency or budget file (non-object JSON, non-numeric value) returned 500;
  now guarded (isinstance + AttributeError) and degrades cleanly.
- **MCP telemetry start/complete balance** (mcp/server.py): loki_findings and
  loki_counter_evidence_template emitted 'start' but skipped 'complete' on
  early-return paths, leaking start-times and corrupting execution-time signals;
  now balanced on every path.
- **MCP async loop no longer blocked** (mcp/server.py): loki_code_search ran a
  synchronous reindex subprocess (up to 300s) and a blocking ChromaDB query
  directly on the event loop; both offloaded via asyncio.to_thread.
- **MCP robustness** (mcp/server.py): loki_get_co_changes coerces mixed-type
  counts before sorting (was a TypeError crash); loki_task_queue_add uses
  setdefault (was a KeyError on a malformed queue).
- **app-runner PID-reuse + restart** (autonomy/app-runner.sh): health-check and
  watchdog now verify a process-identity token (ps lstart+comm) before trusting a
  reused PID (a foreign process is no longer reported healthy, and the watchdog no
  longer signals an innocent stranger); a failed restart now logs an error and
  returns non-zero instead of silently leaving the app stopped.

Gate green: pytest 1196 passed, bun typecheck clean, bun --coverage 1067 pass/0 fail.

## [7.63.1] - 2026-06-17

### Hotfix: doctor install-hint bash/Bun parity (GH Bun Parity went red on v7.63.0)

v7.63.0 added the per-provider doctor install hint on the Bun route's STDOUT to
match bash. That matched the local-ci parity harness (which captures 2>&1) but
broke the canonical GH bun-parity gate, which captures STDOUT only
(`>out 2>/dev/null`): the bash route emits the hint to STDERR, so on a runner
with all providers absent the Bun route showed four extra stdout lines and the
gate went red. Fix: emit the hint on STDERR (matching bash run.sh `>&2`), so it
is invisible to the stdout-only gate and aligned under 2>&1. Added a regression
test that captures stdout only (mirroring the gate) and asserts the Bun route
emits no per-provider Install line on stdout. Verified parity under BOTH capture
modes (stdout-only and 2>&1).

## [7.63.0] - 2026-06-17

### PRD-reuse on rerun + Docker UX (features) plus wave-4 crash/data fixes

Two coherent batches, each developed in parallel with non-vacuous regression tests
and each cleared by an independent 3-of-3 reviewer council. Full local gate green:
pytest 1181 passed, bun typecheck clean, bun 1064 pass (1 known non-hermetic flake
that passes in isolation), all bash syntax OK.

#### Features

- **PRD-reuse: `loki start` continues from the last PRD on rerun.** First run with a
  PRD/spec file persists it to `.loki/generated-prd.md` (source=user); first run with no
  file generates one from codebase analysis (source=generated, unchanged). A later run
  with NO file continues from the persisted PRD instead of re-analyzing. A later run WITH
  a file makes that the new PRD (brownfield: the app exists, a new spec applies). This is
  an intelligent default auto-decided from the file argument plus persisted state, not a
  new flag. Identical semantics on both the bash route (`autonomy/run.sh`) and the Bun
  route (`loki-ts/src/runner/prd_reuse.ts`). A user-provided PRD is always reused as-is
  and never triggers the generated-PRD update path; `--fresh-prd` / `LOKI_PRD_REGEN`
  re-runs analysis.
- **`loki docker start` opens the dashboard on a host port.** It now starts (or reuses)
