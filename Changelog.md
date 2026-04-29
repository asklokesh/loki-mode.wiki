# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [7.5.6] - 2026-04-29

PATCH release. Addresses 5-agent council findings against v7.5.5 (all
five reviewers approved-with-concerns; no rejects). Fixes the long-
standing CI Bun Parity failure (5 runs red since v7.5.1), hardens the
new file lock against fd leaks and symlink sentinel attacks, and adds
the Phase 1 env-var discovery surface to `loki internal --help`. No
behavior changes for users on the default flow.

### Code

- **R3 #1 HIGH (CI bun-parity 5-runs-red)**: ported the
  `scripts/local-ci.sh` doctor parity normalization into
  `.github/workflows/bun-parity.yml`. The local-only normalization had
  been masking a route-dependent diff on developer Macs since v7.5.1
  added the "Runtime route:" doctor section -- bash route reports
  `Bash`, Bun route reports `Bun`, and the block can never be byte-
  identical across the two routes. Workflow now strips the Runtime
  route block, the Phase 1 artifacts block (added in v7.5.5 #204), and
  normalizes Summary counts before diffing.
- **R1 #1 MED (file-lock fd / sentinel leak)**:
  `loki-ts/src/util/atomic.ts:tryAcquire` wrapped `writeSync` in
  try/catch so an ENOSPC / EIO / EBADF failure no longer leaks the
  open fd or leaves the sentinel on disk. Without this, a single
  failed write could block every future acquirer until `staleMs`
  elapsed.
- **R1 #2 MED + R4 #1 LOW (TOCTOU + symlink in stale-reap)**:
  `reapStaleLock` now opens the sentinel once, reads pid + mtime via
  `fstat`/`readSync` on the same fd (closing the same-inode-swap
  TOCTOU window), and refuses symlinked sentinels via `lstat`. A
  malicious local user with write access to `.loki/quality/` can no
  longer plant a symlink to make the lock look stale and steal it.
  Before reaping, the path is re-`stat`ed to detect a fresh holder
  who took over between the open and the stat.
- **R5 #1 MED (operator discovery)**: `loki internal --help` now
  documents the four Phase 1 env vars (`LOKI_INJECT_FINDINGS`,
  `LOKI_OVERRIDE_COUNCIL`, `LOKI_AUTO_LEARNINGS`, `LOKI_HANDOFF_MD`)
  plus the related override-council knobs. Operators have an on-CLI
  discovery path to the toggles that drive the RARV-C closure flow.

### Tests

- Added 2 tests to `loki-ts/tests/util/file_lock.test.ts`: sync-mode
  external-holder timeout and symlink sentinel rejection (with decoy-
  target preservation check).

### Process

- **R2 #1 LOW emoji sweep**: replaced 9 leftover emoji bullets in the
  historical CHANGELOG entries (v6.x patches) with `[OK]` text labels
  per the CLAUDE.md hard rule. No emoji remain in `CHANGELOG.md`.

### Council deferred (not blocking ship)

- R1 #4 corruption-logging in `readCounts`: the lock makes the
  corruption window much smaller, but a silently-reset counters file
  could still mask a same-instant disk failure. Tracked separately.
- R1 #5 sync-mode contention / stale paths: only happy-path + throw +
  external-holder timeout covered. Sync stale-takeover not yet
  exercised by tests.
- R5 #3 `findings_iters` field-name ambiguity: kept the v7.5.5 name
  to avoid a same-week public-API rename. Will revisit in v7.6.0
  alongside other phase1 schema work.
- R5 #4-#6: pause_signal as enum, full gate listing, bare-internal
  exit code -- all minor / nit; deferred.

### NOT tested in this release

- Real-user UAT against the v7.5.6 npm/Docker/brew tarballs (post-
  release distribution validation runs after the workflow completes).
- Telemetry SDK integration for the phase1 status fields.
- Phase 6 bash sunset still gated on the 30-day clean soak.
- The two flagged module bugs from v7.5.5 #203 (corrupt-JSON envelope
  in `loki_learnings`; unreachable `/` guard in
  `/api/escalations/{filename}`) remain deferred.

## [7.5.5] - 2026-04-28

PATCH release. Closes the four follow-ups left open in v7.5.4: a
cross-process advisory lock around the gate-failure counter, Phase 1
artifact summary in `loki status --json`, discoverable help for
`loki internal`, and end-to-end tests covering the MCP tools, dashboard
endpoints, and `loki start` autonomous loop. Doc + dead-code cleanup
swept in. No behavior changes for users running the default flow; new
status fields are additive.

### Code

- **#201 cross-process file lock for `gate-failure-count.json`**: added
  `withFileLock` / `withFileLockSync` to `loki-ts/src/util/atomic.ts`
  using POSIX `O_CREAT|O_EXCL` on a `<target>.lock` sentinel with
  stale-lock reaping (default 30s). Wired into
  `quality_gates.ts:trackGateFailure` and `clearGateFailure` so
  parallel-worktree invocations and the bash route's
  `loki internal phase1-hooks` writer cannot lose increments. Same-
  process serialization, stale-lock takeover, timeout error path, and
  fn-throw cleanup all covered by `loki-ts/tests/util/file_lock.test.ts`
  (6 tests).
- **#204 `loki status --json` Phase 1 artifact summary**: extended both
  the Bun route (`loki-ts/src/commands/status.ts`) and the bash route
  (`autonomy/loki:cmd_status_json`) to emit a `phase1` block with
  `findings_iters`, `learnings_count`, `escalations_count`,
  `pause_signal`, and `gate_failure_counts`. Lets dashboards / CI /
  operators confirm Phase 1 is wired without tailing files. Both
  routes share the same Python heredoc shape; parity test matrix
  passes both sides byte-for-byte.
- **#204 `loki internal --help` discoverability**: bare `loki internal`,
  `--help`, `-h`, and `help` now print a subcommand listing instead of
  failing silently. Unknown subcommands point at `--help` in the
  error.

### Tests

- **#202 e2e `loki start` with stub provider**:
  `loki-ts/tests/integration/loki_start_e2e.test.ts` (5 tests) drives
  `runAutonomous` end-to-end with a deterministic stub provider and
  asserts the loop iterates >= 2 cycles, gate firing happens through
  `runQualityGates`, state files (`session.json`,
  `dashboard-state.json`, etc.) are written, and `max_retries` halts
  cleanly. Two scenarios (structured-findings persistence and
  override-council BLOCK lift) are honestly skipped with a reason
  comment because `runQualityGates` does not currently expose a
  `ReviewerFn` injection seam; those paths are still covered at the
  `runCodeReview` boundary by existing unit tests.
- **#203 MCP + dashboard endpoint tests**: `tests/mcp/test_phase1_tools.py`
  (9 tests) covers the `loki_findings`, `loki_learnings`, and
  `loki_counter_evidence_template` MCP tools end-to-end against a
  pinned `LOKI_DIR`. `tests/dashboard/test_phase1_endpoints.py`
  (11 tests) covers `/api/findings/{iter}`, `/api/learnings`, and
  `/api/escalations` (list + read) via the FastAPI TestClient. Both
  suites flagged module bugs that are tracked separately and do not
  block this release: a corrupt-JSON envelope mismatch in
  `loki_learnings` and a now-unreachable `/` guard in
  `/api/escalations/{filename}` (FastAPI rejects path traversal at the
  router layer before our guard runs).
- **status --json phase1 fields**: 3 new tests in
  `loki-ts/tests/commands/status.test.ts` cover the missing-`.loki`
  zeroed shape, the populated shape with findings/learnings/
  escalations/PAUSE/gate counts, and the `{entries: [...]}` learnings
  shape variant.
- **`loki internal` help dispatch**: 5 new tests in
  `loki-ts/tests/commands/internal_help.test.ts` spawn the CLI as a
  subprocess so the dispatch path is exercised end-to-end (bare
