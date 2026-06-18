# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.69.0] - 2026-06-18

### Deep bug-hunt sweep (wave-10): 9 fixes across council, app-runner, MCP, dashboard, memory, Bun runner, CLI

A 12-agent file-sharded verify-then-fix hunt over previously deep-un-hunted
surfaces. Every finding was reproduced before fixing; STALE findings were
refuted with evidence. Reviewed by a 3-reviewer council (2 Opus + 1 Sonnet) to
unanimous approve. local-ci 84/84; bun 1087, python 1336.

Trust surfaces (the headline fixes):
- Completion council (bash): a provider TIMEOUT on the force-review path yielded
  EMPTY output that fell through to the heuristic reviewer, which defaults to
  APPROVE on benign evidence -- so a full provider timeout could produce a 2/3
  or 3/3 APPROVE and mark the project COMPLETE. A timeout (rc 124/137/143) now
  forces VOTE:REJECT before the heuristic fallback. The legitimate no-provider
  degraded mode (rc 0, CLI absent) is untouched.
- Override council (Bun): two distinct blocking findings from the same reviewer
  whose raw text differed only after char 80 collapsed to one canonicalFindingId,
  so a finding with no counter-evidence of its own could be lifted on a sibling's
  evidence. Any findingId shared by more than one finding is now force-rejected
  (the BLOCK stays) without calling judges. The id formula (a dev-agent emit
  contract) is unchanged.

Memory subsystem:
- engine.py: cleanup_old and rebuild_index no longer crash on a record with an
  explicit-null source_episodes/timestamp (one bad record aborted the whole
  pass); get_stats total_memories no longer undercounts (the incremental updater
  disagreed with rebuild_index, now counts every episode).
- token_economics.py: optimize_context no longer crashes on a record with an
  explicit-null score (null-on-.get class, matching the existing confidence guard).
- vector_index.py: a missing numpy now raises a clear ImportError at construction
  instead of an opaque AttributeError deep inside save/add (the NUMPY_AVAILABLE
  flag was dead).

Server surfaces:
- MCP server: the per-tool timing stack leaked on early-return paths (file
  not found, empty input, path-traversal handlers) across 7 tools -- an unbounded
  slow memory leak in the long-running stdio server and a source of wrong timing
  signals under concurrency. Every orphan return now emits its completion event.
- Dashboard: the shared rate-limiter mutated its dict without a lock, so
  concurrent requests (sync handlers run in Starlette's threadpool) could raise
  "dictionary changed size during iteration" and 500 a trivial rate-limit guard.
  Now guarded by a per-instance lock.

App runner + CLI:
- app-runner.sh: two restart/cleanup paths removed app.pid without the paired
  app.token, leaving stale identity state; both now remove the token.
- loki: loki onboard --format json|yaml and loki cluster run no longer produce
  malformed output / silently skip work when a value (project name, cluster id)
  contains a quote or apostrophe (heredoc-interpolation injection class; values
  now passed via the environment). The inert spawn_timeout/spawn_retries config
  knobs (no consumer since the run.sh timeout-helper removal) are now marked
  deprecated and no longer export dead env vars.

Refuted (verified STALE, no change): app-runner BSD grep \\s portability and the
image-tag edge case, the completion-council no-provider heuristic-APPROVE mode
(supported degraded mode), and several memory/Bun candidates. Deferred as
separate scoped follow-ups (cross-file): codex LOKI_MAX_TIER case-normalization
parity, the quality_gates.ts stub-judge artifact check, and read-scope on GET
dashboard routes in enterprise mode.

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
