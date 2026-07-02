# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.107.0] - 2026-07-01

### Hardening + latent crash fix: loki mcp --transport http (loopback bind + optional bearer auth)

The HTTP transport path for `loki mcp --transport http` was fixed and hardened.

- FIX (latent crash): the previous `mcp.run(transport='http', port=...)` call could never
  work: FastMCP's run() has no 'http' transport literal (only stdio/sse/streamable-http) and
  takes no port keyword, so the http branch raised TypeError/ValueError. The command now runs
  via a supported path (streamable_http_app served by uvicorn), so `loki mcp --transport http`
  actually starts.
- HARDENING (explicit loopback bind): the server binds 127.0.0.1 explicitly (never an implicit
  default, never 0.0.0.0), so a future SDK default change cannot silently widen the bind.
- HARDENING (optional bearer auth): when LOKI_MCP_AUTH_TOKEN is set, every HTTP request must
  carry a matching `Authorization: Bearer <token>` or it is rejected 401 (constant-time compare
  via hmac.compare_digest, with WWW-Authenticate: Bearer). When the env var is unset or empty,
  NO auth middleware is installed, so the request path is the plain unauthenticated behavior.
- The default stdio transport path is untouched.
- Coverage: tests/mcp/test_http_auth.py (6 tests) + tests/test-mcp-http-auth.sh (boots a real
  server, verifies the 127.0.0.1 bind via lsof and the full no-bearer/wrong-bearer/correct-bearer/
  token-unset 401/200 matrix, including a real MCP initialize handshake that proves the middleware
  does not break the Streamable-HTTP lifespan/session manager).

## [7.106.0] - 2026-07-01

### Accuracy: reverse-classical test provenance (a green test suite must actually prove the change)

The strongest completion signal is "tests pass" -- but a test written to pass proves nothing.
Adopting the FrontierCode insight (grade like a tech lead, not a CI): a NEW test only counts as
affirmative evidence if it FAILS on the pre-change base and PASSES on HEAD. Tests that pass on
both are tautological.

- In council_evidence_gate, when a green test suite is an affirmative candidate (it ran and
  passed) and the run has a resolvable base (_LOKI_RUN_START_SHA), loki now runs the run's
  NEW/CHANGED test files against the base in an ISOLATED git worktree (never touching the live
  tree). If the full suite passes on the OLD code too, the new tests added no failing signal =
  tautological, and the test signal is DOWNGRADED from affirmative to inconclusive.
- SAFETY (the invariant, verified end-to-end): this can only DOWNGRADE unearned affirmative to
  inconclusive. It NEVER fabricates a "confirmed" (a base-suite failure is not attributed to the
  new test -> treated as unknown/no-op, never a false-positive), and inconclusive is pass-through
  so it NEVER blocks. A legitimate refactor whose regression test passes on base too, with a
  non-empty diff, still completes (proven by driving the real gate). No-op on greenfield (no base
  or no test files) and when LOKI_TEST_PROVENANCE=0.
- LIVENESS: the base run is always bounded (timeout 300s). If no timeout binary is on PATH
  (stock macOS without coreutils), the base suite is NOT run unbounded -- provenance skips and
  returns unknown (a safe no-op), so a hanging base suite can never stall the completion-time
  evidence gate. This can never cause false-green or false-block.
- SCOPE (honest): the base worktree is a bare checkout with no dependency install, so in practice
  the check fires for in-repo test runners (e.g. pytest against repo sources); ecosystems that
  need an install step on base map to unknown -> safe no-op. Coverage grows as the base-materialize
  step gains optional dep provisioning.
- Records the provenance verdict to .loki/state/test-provenance.json + a trust event.
- Adversarial regression coverage: tests/test-test-provenance-gate.sh covers a genuine fix
  (fails-on-base), a tautological test (downgraded), a broken-import base failure (harmless
  unknown, not a fabricated confirmed), a refactor that must still complete (real gate pass-
  through), the no-timeout-binary liveness path (base run skipped), and the greenfield/opt-out
  no-ops.

## [7.105.0] - 2026-07-01

### Faster convergence: the completion council evaluates the moment work is claimed done

Measured from real build telemetry (docs/SPEED-DIAGNOSIS-2026-07-01.md): a build could be
verifiably done at iteration 1 (code reviews non-blocking, tests green, checklist complete)
yet keep running needless "next improvement" iterations, because the completion council was
only allowed to evaluate every `COUNCIL_CHECK_INTERVAL` (default 5) iterations. One observed
build ran 14 iterations for a job finished in ~1, growing from 19 to 26 tests it never needed.

- **An explicit completion claim now triggers an immediate council evaluation** instead of
  deferring to the 5-iteration interval. When the agent invokes `loki_complete_task` (or the
  `COMPLETION_REQUESTED` fallback signal), `council_should_stop` evaluates on that iteration.
  This is a SPEED win that INCREASES trust alignment: the loop stops as soon as work is
  verified-done, rather than grinding past it.

- **No verification was weakened.** The fix changes only WHEN the council evaluates, never
  WHETHER it must approve. `COUNCIL_MIN_ITERATIONS` (a claim before the minimum still does not
  stop), the hard checklist gate, the verified-completion evidence gate, the aggregate vote,
  and the devil's-advocate re-review all run unchanged. A premature or unearned claim is still
  rejected and the loop continues -- never a forced green. The normal N-iteration cadence is
  unchanged when no claim is present.

- The claim signal is the STRUCTURED one (`loki_complete_task` / `.loki/signals/
  COMPLETION_REQUESTED`), not the fuzzy log-grep the circuit breaker uses, so it fires only on
  a real, intentional completion claim.

- Regression coverage: `tests/test-council-convergence-on-claim.sh` extracts the real
  `council_should_stop` and drives the full truth table (claim off-interval evaluates now;
  no-claim cadence preserved; claim before MIN_ITERATIONS does NOT stop; file-signalled claim
  path). Proven RED on the pre-fix code, GREEN on the fix.

Honest scope note: this fixes convergence CORRECTNESS (the loop stops at verified-done),
proven by unit test. End-to-end wall-clock before/after on a fixed spec is tracked separately
(benchmarks/speed-benchmark.sh) and depends on a surviving long-build run; the fat-iteration
cost (a couple of disproportionately long iterations) is a distinct, still-open investigation.

## [7.104.5] - 2026-07-01

### Fix: memory panel is correct and self-consistent on JSON-backed projects

Builds on the fix contributed in PR #178 by @iizotov (memory summary reporting 0
on a JSON-backed project) and closes the two gaps its review surfaced, plus the
same class of bug in the sibling endpoints.

- **`/api/memory/summary` no longer reports 0 on a JSON-backed project.** The
  SQLite fast path returned all-zero stats whenever the module imports even with
  no `.db` file, short-circuiting the JSON fallback. It now only trusts SQLite
  when it actually reports data, else falls through to the JSON counts (the core
  PR #178 fix). Episodes and skills are counted by recursing the dated
  subdirectories (`episodic/YYYY-MM-DD/*.json`, `skills/*/*.json`) instead of a
  flat glob that found nothing.

- **The summary count and the drill-in lists can no longer disagree.** PR #178
  fixed only `/api/memory/summary`; `/api/memory/episodes`, `/api/memory/skills`,
  the single-item lookups, and the JSON stats fallback still used a flat glob, so
  the panel showed a count of N but the list returned 0. All of them now go
  through two single-source-of-truth helpers, `_memory_episode_files()` and
  `_memory_skill_files()`, so the count and the list are always computed the same
  way. `.lock` files are ignored everywhere.

- **`latestDate` is the newest episode by recorded timestamp, not by filename.**
  The intra-day filename tiebreak is a hash, not a time, so a filename sort could
  report the wrong episode (observed hours off). The summary and the episodes
  list now select the newest by parsed `timestamp`, and an honest `null`/empty is
  preferred over a confidently-wrong value when no timestamp is readable.

- Verified against a real JSON-backed project (dated episodic subdirs, no `.db`):
  the summary count equals the episodes-list length and the reported latestDate
  matches the true maximum timestamp. Regression coverage:
  `tests/dashboard/test_memory_json_parity.py` (summary/episodes parity,
  summary/skills parity, timestamp-not-filename latestDate, `.lock` exclusion).

## [7.104.4] - 2026-07-01

### Fix: /api/tasks no longer 500s on a malformed dashboard-state.json

- **The task board never blanks out on a bad state file.** `dashboard-state.json`
  is user/agent-written and can be malformed or partially written. If its
  `tasks` value was not a dict, or a task group was not a list, or a group item
  was not a dict, `GET /api/tasks` raised an `AttributeError` (from
