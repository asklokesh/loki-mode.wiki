# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.68.0] - 2026-06-18

### Queued bug-hunt tail (wave-9) + CI test-isolation repair

A file-sharded verify-then-fix fleet cleared the WAVE8 queued MED/LOW findings.
Each finding was reproduced before fixing; STALE findings were refuted with
evidence rather than "fixed". Reviewed by a 3-reviewer council (2 Opus + 1
Sonnet) to unanimous approve. local-ci 84/84 on a quiet box.

CI / test-isolation:
- The two `loki internal phase1-hooks` H2 batch-abort tests stubbed
  learnings_writer via Bun's `mock.module`, a GLOBAL registry with no reliable
  per-test revert (`mock.restore()` does not touch it). Under cross-file test
  discovery ordering on Linux the throwing stub leaked into the learnings_writer
  suite, producing a nondeterministic CI red on the Tests and Coverage workflows
  (green on macOS where readdir order differs). Replaced with a module-local
  test seam reset deterministically in afterEach. Production behavior unchanged.

Memory subsystem:
- Consolidation no longer inflates pattern confidence on idempotent re-runs: the
  +0.05 merge boost is now gated on genuinely new source_episodes, so
  re-running consolidate() over an unchanged episode set is a no-op for
  confidence (was ratcheting +0.05 per run).
- Retrieval-time importance boost is now persisted to disk via a lock-spanning
  read-mutate-write keyed by id+source (mirrors the decay path), closing the
  "use it or lose it" asymmetry where decay persisted but the boost never did.
  Persistence is opt-in (persist_boost): only the autonomous RARV loop reinforces
  importance; manual surfaces (loki memory CLI, dashboard, MCP) do not silently
  inflate it. A failed boost-write never breaks retrieval.

Dashboard / migration:
- The terminal migration phase (verify) can now be advanced and completed via
  POST /api/migration/{id}/advance with only from_phase (it has no successor, so
  to_phase and the phase gate are meaningless for it). Previously the endpoint
  required to_phase and ran the gate for every phase, so verify could never be
  completed via the API and overall_status could never reach "completed". The
  409/idempotency semantics for already-advanced phases are preserved.

CLI / runtime (bash):
- `loki status --json` no longer crashes on a malformed status file: the
  JSON-error fallback was dead under `set -e` (a bare python3 call aborted the
  function before the fallback ran); it is now guarded so a parse error degrades
  to an honest error object.
- `loki explain --json`, `loki heal`, and `loki onboard` pass values to their
  python helpers via the environment instead of interpolating raw bash values
  into `python3 -c` heredocs, fixing a quote/apostrophe-injection class that
  silently degraded output (e.g. a project path containing an apostrophe).
- Removed the dead `invoke_with_timeout` helper and its unused spawn-config vars
  from run.sh (never wired to the provider invocation; kept route parity with
  the Bun side, which has no such wrapper).
- Checkpoint pruning now deletes the matching `refs/loki/cp/<id>` git refs (and
  their anchored stash commits) for pruned checkpoints, which previously leaked
  unbounded.

Refuted (verified STALE, no change): a PERPETUAL_MODE gate in run.sh (compounding
it would disable the completion council on every default run) and the crash.ts
global unhandledRejection handler (intentional, documented fail-fast).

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
