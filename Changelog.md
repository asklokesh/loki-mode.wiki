# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.67.0] - 2026-06-17

### Trust-surface + data-integrity hardening (wave-8 bug-hunt)

A 12-agent read-only hunt across previously un-hunted surfaces, then a fix fleet.
The headline is a CRITICAL false-pass in the LIVE bash code-review gate. Reviewed
by a 3-reviewer council (2 Opus + 1 Sonnet) to unanimous approve (a council
CONCERN caught a regression in the first fix and was resolved before ship). Full
Python suite: 1261 passed, 7 skipped; bun: 1080 passed.

Code-review gate (live bash route, the CRITICAL fix):
- A code-review verdict of `VERDICT: FAIL` with ANY suffix ("FAIL - [Critical]
  SQLi", "FAIL.", "FAIL (3 criticals)") was exact-matched against the literal
  string "FAIL" and, failing that, counted as PASS. A real Critical/High review
  was silently waved through and completion proceeded. The verdict is now
  classified on its leading token with a safe default: any FAIL/REJECT/BLOCK
  token blocks, and any unparseable/ambiguous verdict is treated as non-passing
  (never silently passed), mirroring the completion council's parse-miss-to-REJECT
  contract. The token classifier also avoids the inverse error (a valid
  "PASS, no failures found" is no longer misread as FAIL).
- Severity detection no longer requires literal `[Critical]`/`[High]` brackets;
  it now also matches `**Critical**`, `Severity: High`, and `- Critical:` forms
  (without over-matching prose like "highly readable"), at both the council and
  Devil's-Advocate sites.
- A single reviewer whose verdict line is unparseable no longer has their dissent
  silently dropped while the gate passes on the surviving majority: any dropped
  reviewer now makes the review inconclusive (retry, then block).
- detect_complexity no longer misclassifies a simple PRD as standard: the
  `grep -c ... || echo 0` idiom emitted a two-line "0\n0" that broke the integer
  comparison; feature_count and section_count are now digit-sanitized.

App runner (live):
- The Dockerfile path built the image but never started the container: the method
  was launched as `bash -lc "exec docker build ... && docker run ..."`, and `exec`
  replaced the shell with `docker build` so `&& docker run` never executed (image
  rebuilt forever, dead preview URL). The `exec` optimization is now applied only
  to single commands; compound methods run in full. The Dockerfile image tag is
  now project-hashed (was a shared `loki-app` that clobbered across projects), and
  the verify/health/watchdog paths gained a Dockerfile-container branch.

CLI:
- `loki stop <session-id>` now performs the same process-group kill as the no-arg
  `loki stop`, scoped to that session's process group. Previously the by-id path
  returned early and left the autonomous agent (which shares the orchestrator's
  group and reparents to init) running and still editing files (the v7.7.34
  orphaned-agent bug, which had survived on the by-id route).

Memory data-integrity:
- storage.py delete_episode no longer unconditionally unlinks every lock file in
  the date directory (the flock+unlink inode-replacement race fixed in v7.66.1 for
  _file_lock); it now probes each lock and skips any held by a live writer.
- consolidation.py no longer crashes the whole run on an episode with an explicit
  null goal/tool (null-guard sweep of the remaining v7.61.0-class sites), and the
  cluster-merge now re-reads each target pattern fresh before merging so a
  concurrent usage-count bump is not clobbered from a stale snapshot.
- The Bun-route learnings writer (live via `loki internal phase1-hooks`) now holds
  a cross-process file lock across the full read-modify-write of
  relevant-learnings.json (was an in-process mutex only, dropping entries under
  concurrent phase1-hook processes); the reflect loop isolates per-finding
  failures so one bad finding no longer drops the rest; and the learning dedup key
  now includes the file so distinct same-worded findings in different files are
  not collapsed.

## [7.66.1] - 2026-06-17

### Memory file-lock concurrency fix + CI test deflake

Hotfix for two CI failures surfaced by the v7.66.0 test matrix (the shipped
v7.66.0 runtime is unaffected; both issues are in the memory locking primitive
and a test harness, not in v7.66.0's completion-council changes).

- memory/storage.py `_file_lock`: removed the `os.remove(lock_path)` on lock
  release. Unlinking the lock file on every release is a flock+unlink
  inode-replacement race: with 3+ contenders, a holder can unlink the inode a
  waiter just acquired, after which a third contender opens the path, finds it
  gone, creates a NEW inode, and flocks that -- entering the critical section
  while the waiter is still inside. This dropped index.json topics under
  concurrent store_pattern / store_episode. Reproduced deterministically on
  Linux CPython 3.13 (16 threads: 3/25 runs dropped a topic pre-fix; 25/25 pass
  after). Persistent lock files are the standard flock pattern; stale ones are
  GC'd by `_cleanup_stale_locks`, which is itself flock-safe (probe-before-unlink,
  v7.65.0). This completes the v7.65.0 lost-update hardening (the lock body was
  correct; the release path was not).
- loki-ts/tests/gate-failures-cap-parity.test.ts: removed the `execFileSync("head")`
  subprocess spawns. They were non-hermetic (returned 0 bytes on some CI runners,
  e.g. macos-latest + bun 1.3.13) and unnecessary -- the head-vs-tail semantics
  the test pins are fully captured by comparing Bun's cap against the
  deterministic expected slice. No loss of coverage.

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
