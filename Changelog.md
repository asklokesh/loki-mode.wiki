# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.66.0] - 2026-06-17

### Completion-council trust-surface hardening (wave-7 bug-hunt)

Hardening pass on the completion-detection trust surface (autonomy/completion-council.sh,
autonomy/run.sh) plus forward-looking fixes on the dormant Bun-route quality gates
(loki-ts/src/runner/quality_gates.ts). Reviewed by a 3-reviewer council (2 Opus + 1
Sonnet) to unanimous approve, with a non-vacuous behavioral test (before/after proof).

Live trust fix (the real HIGH):
- An unverified force-stopped run was reported as a verified-complete product. The
  completion council's `council_should_stop` returns 0 both from a genuine approval
  AND from two safety valves (stagnation flood, repeated done-signals), and the
  runner treated all three identically as "PROJECT COMPLETE" / council_approved,
  even opening a "done" PR (when LOKI_DELEGATE_PR=1). A force-stop is not a verified
  completion. A sentinel (`COUNCIL_FORCE_STOPPED`, reset at function entry, set only
  at the two valves) now disambiguates: the runner reports `force_stopped` (honest
  "stopped without approval" summary, no PR) for a force-stop and keeps the genuine
  council-approval path byte-for-byte unchanged. The run still stops in both cases.
  This upholds the core "does not call work done until verified" contract.

Reliability fixes (live bash route):
- All 10 council reviewer / devil's-advocate provider subcalls are now wrapped in
  `timeout` (LOKI_COUNCIL_REVIEW_TIMEOUT, default 600s), so a hung provider CLI can
  no longer stall the whole council. A timed-out call yields an empty verdict that
  flows to the existing conservative fallback (member to heuristic, devil's-advocate
  to REJECT). Mirrors the Bun route's reviewer timeout.
- The heuristic-fallback aggregate-vote path could never report COMPLETE because
  log lines on stdout polluted the captured verdict (exact-match never succeeded),
  causing a false-BLOCK on the degraded path. The caller now reads the verdict
  token via `tail -n1`, neutralizing all current and future log-line pollution.

Forward-looking fixes (Bun route, currently dormant / tree-shaken until `loki start`
routes through runAutonomous):
- The Bun code-review aggregation was fail-OPEN when every reviewer returned
  non-empty but unparseable output (zero parseable verdicts passed the gate with
  zero approvals). It now blocks by default (fail-closed) in that inconclusive case,
  matching the bash route's behavior (LOKI_REVIEW_INCONCLUSIVE_BLOCK, default block).
- The Bun verdict parser now tolerates leading whitespace/markdown on the VERDICT
  line (`/^\s*VERDICT:/i`), matching the override-judge parser and the bash route,
  shrinking the unparseable surface that fed the fail-open path.
- Corrected a stale code comment that claimed a cross-process lock coordination with
  the bash phase1-hooks writer that does not exist.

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
