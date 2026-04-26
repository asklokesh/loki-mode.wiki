# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [7.4.8] - 2026-04-26

PATCH release on `feat/bun-migration`. Closes one of the C5 merge-readiness
council findings ahead of the PR #157 merge to main.

### Fixed

- **`bin/loki-mode.js` now delegates to `bin/loki` (the runtime-aware
  shim) instead of `autonomy/loki` directly.** Pre-v7.4.8 the secondary
  npm `loki-mode` binary bypassed the Bun route entirely. Users who
  invoked `loki-mode <cmd>` instead of `loki <cmd>` got the bash route
  for every command -- defeating the purpose of v7.3.0+. Now both
  binaries route identically: ported commands -> Bun, unported -> bash,
  `LOKI_LEGACY_BASH=1` rolls back. Verified locally with both routes.

### Outstanding C5 council items deferred

- `loki doctor` does not probe for `bun` -- users have no built-in
  way to discover which runtime serves their commands. Fix needs
  edits to both `autonomy/loki cmd_doctor()` and
  `loki-ts/src/commands/doctor.ts`. Tracked.
- Brew tap has no `loki-mode@7.2.0` versioned formula for users
  needing a clean brew downgrade. Documented as gap in
  `UPGRADING.md`. Mitigation: `LOKI_LEGACY_BASH=1` flag still works,
  and `npm install -g loki-mode@7.2.0` is the supported revert path.

## [7.4.7] - 2026-04-26

PATCH release on `feat/bun-migration`. Hardens state.ts atomic writes
ahead of the merge-to-main of PR #157. Addresses two of the three
outstanding W2-R3 race-condition findings.

### Fixed

- **state.ts LOCK_TTL_MS bumped 30s -> 120s.** W2-R3 HIGH: under
  pathological host conditions (paused container, swap-thrashing,
  stalled disk) a legitimate writer holding the lock for >30s would
  see its lockfile stolen by a peer running stale-detection, putting
  two writers in the critical section. Sub-millisecond writes for
  typical .loki/ payloads (<10KB) were always safe in the common
  case; the bump pushes the only failure mode out to genuine writer
  death (>120s wall-clock without progress).
- **state.ts target.lock collision guard.** W2-R3 LOW: callers
  attempting to atomicWriteFileSync a path ending in `.lock` would
  collide with another writer's lockfile naming convention. No
  current callers do this; the guard throws at function entry to
  prevent future regressions. New defensive error message names the
  conflict explicitly.

### Tests

- `state_concurrency.test.ts:121` updated to backdate the stale
  lockfile by 200s (was 60s) so the new 120s TTL still detects it
  as stale.

### Verification

- `bun run typecheck`: clean
- `bun test`: **549 pass / 0 fail / 0 skip** (1475 expects, 42s)
- `bash tests/test-cli-commands.sh`: 14/14 (Bun route)
- `LOKI_LEGACY_BASH=1 bash tests/test-cli-commands.sh`: 14/14 (bash route)

### Bash baseline tag

Before merging PR #158 (v7.3.0) and PR #157 (v7.4.0..v7.4.7) to main,
the `v7.2.0-bash-final` annotated tag was created on
`origin/main@0e56e6c5` so users can revert via:
- `npm install -g loki-mode@7.2.0`
- `git checkout v7.2.0-bash-final`

### Outstanding W2 review items deferred

- W2-R3 MEDIUM: orphan-tmp sweep walks `.loki/` and `.loki/state/`
  only -- callers writing elsewhere are responsible for their own
  cleanup. Will be addressed if a real caller surfaces.
- W2-R6: SBOM source-tree vs published-tarball gap, license-audit
  transitive coverage, dependency-snapshot integrity hashes.
  Workflows ship; first nightly run will surface real findings.
- W2-R9: Dashboard E2E Playwright vs new state.ts -- contract test
  in `dashboard_parse.test.ts` covers parser correctness; full UI
  render gap remains.

## [7.4.6] - 2026-04-26

PATCH release on `feat/bun-migration`. Closes the four biggest real risks
the v7.4.5 status report named, plus the gaps the W2 reviewer council
surfaced. Two Wave 1 implementation agents (codex re-port and CI matrix)
fabricated their reports; the work was redone directly and is verified
real this time -- see RETRACTIONS below.

### Fixed -- the four named risks

- **Codex provider re-ported** in `loki-ts/src/runner/providers.ts`
  (was a STUB at lines 199-210 since v7.4.0; flagged in v7.4.5
  Honest table). Mirrors `providers/codex.sh:113-189`:
  argv `[cli, exec, --full-auto, prompt]`; tier->effort map planning=xhigh
  / development=high / fast=low (codex.sh:127-134); LOKI_MAX_TIER ceiling
  haiku|low->low and sonnet|high->high (codex.sh:163-171); both
  `LOKI_CODEX_REASONING_EFFORT` and `CODEX_MODEL_REASONING_EFFORT` env
  vars set in spawned process for forward + backward compatibility.
  9 new tests using a stub binary at `LOKI_CODEX_CLI` -- env-emission,
  argv shape, tier mapping, MAX_TIER clamping, exit-code propagation,
  captured-output writing.
- **build_prompt.ts: 3 known bugs fixed.** All 60 fixtures now pass
  sha256 parity (was 57/60, with 39+42+50 in `KNOWN_FAILING_FIXTURES`).
  - fixture-39: `index.json` env value for `LOKI_HUMAN_INPUT` was
    truncated to a single line at fixture-generation time; restored
    the full 4-line shell-string from `env.sh`.
  - fixture-42: `formatBmadTasks()` emitted compact JSON. Bash uses
    `python3 json.dumps()` defaults `(', ', ': ')`. Added
    `pythonJsonDumps()` that mirrors Python's separator defaults.
  - fixture-50: `readBytesSafe()` decoded bytes->utf-8 string before
    slicing, preserving NUL bytes that bash command-substitution
    strips. Now reads as Buffer, drops NUL bytes, then decodes.
- **state.ts EXDEV cross-device fallback.** `atomicWriteFileSync`
  catches EXDEV from `renameSync` and falls back to
  `copyFileSync + unlinkSync`. Refactored `renameSync`, `copyFileSync`,
  `writeFileSync`, `unlinkSync` to module-local mutable bindings with
  `__setFsForTesting()` (`@internal`) for test injection. 3 new EXDEV
  tests + 2 new disk-full ENOSPC tests (writeFileSync + EXDEV-fallback
  copyFileSync paths).
- **Multi-process flock on .loki/ atomic writes.** Per-target
  `${target}.lock` via `O_EXCL|O_CREAT`; 30s stale-lock TTL with steal
  via `statSync` + `unlinkSync`; 5s max-wait with exponential backoff.
  2 new concurrency tests: 10 `Bun.spawn` child processes racing on
  the same target (no torn writes); stale-lock recovery (60s-old lock
  proceeds successfully).
- **CI macOS matrix.** `bun-tests` job in `.github/workflows/test.yml`
  and `bun-parity` job in `.github/workflows/bun-parity.yml` now run
  on `[ubuntu-latest, macos-latest]`. hyperfine + jq install steps
  gated by `runner.os` (apt vs brew). This catches macOS bash 3.2 +
  BSD utility differences before users hit them.

### Added

- **6 new GitHub Actions workflows** authored by W1-A4:
  - `sbom.yml` (CycloneDX SBOM via `@cyclonedx/cyclonedx-npm`,
    attached to releases)
  - `security-audit.yml` (`npm audit --audit-level=high`, weekly +
    PRs; bun audit best-effort)
  - `coverage.yml` (`bun test --coverage --coverage-reporter=lcov`,
    artifact only, no threshold gate yet)
  - `parity-drift.yml` (nightly bash vs bun output diff for the 8
