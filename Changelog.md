# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.95.0] - 2026-06-29

### Trust moat: completion gates now fail CLOSED

- **Fail-closed completion gates** (`autonomy/run.sh`): each completion gate was
  armed as `type <gate_fn> && ! <gate_fn>`, so if the council library failed to
  source, the `type` probe was false and the gate was silently skipped - a
  completion claim could then reach the accept branch UNVERIFIED (a fake-green).
  The gate chain now verifies the core gate functions are loadable before running;
  if any is missing, the completion claim is refused and the loop keeps iterating
  rather than passing ungated. Never fires in a healthy install (functions are
  sourced); only triggers on a genuinely broken/partial load, exactly when
  failing open is unsafe. Found by the cycle-3 adversarial bug-hunt.

## [7.94.0] - 2026-06-29

### Reuse done-recognition: a no-PRD reuse run no longer rebuilds finished work

- **The bug**: a `loki start` with NO PRD over a project Loki already built and
  completed reverse-engineered (reused) the prior generated PRD and then rebuilt
  a full task queue and re-ran the RARV loop, re-doing finished work. The reuse
  path never asked "is this reused PRD already satisfied by the current code?"
  Observed live: a completed project (completion signal present, all tests green,
  advisor said stop) still got an 11-task `prd-*` queue and fresh iterations.
- **The fix**: a single localized gate (`reuse_done_recognition_gate`, in the new
  `autonomy/lib/done-recognition.sh`) runs in `run_autonomous()` between
  `load_state` and the queue/loop, only on a no-PRD reuse of an existing
  generated PRD. It model-verifies whether the codebase already satisfies the
  spec and routes to one of three outcomes:
  - **done**: re-runs the tests now, re-checks each requirement, refreshes the
    verified-completion record, finishes through the normal completion path, and
    tells the user clearly ("This project already satisfies its spec ... To
    rebuild from scratch run `loki start --fresh-prd`; to extend it, edit the
    spec or pass a new/changed PRD."). No wasted iterations, no stray delegate
    branch (the gate runs before the start-sha/delegate block).
  - **incomplete**: writes a `prd_sha`-guarded satisfied-requirements manifest so
    `populate_prd_queue` builds ONLY the unsatisfied requirements (no full
    replan).
  - **inconclusive**: falls through to the normal full build (safe default).
- **Trust moat intact (no fake-green)**: the positive `done` verdict is always
  the model's, grounded in re-run reality, never asserted from a stale artifact.
  A model `done` is DOWNGRADED to build if the fresh `test-results.json` is red or
  any requirement is unmet/uncertain. The `update` action (PRD stale by
  definition) may never fast-stop as done; it only feeds the incremental queue.
  The only deterministic shortcut is NEGATIVE (cheap signals that route to
  BUILD, e.g. no completion footprint at all, or a provider that cannot verify).
- **Rollout**: DEFAULT-ON. `LOKI_DONE_RECOGNITION=0` disables the gate (legacy
  reuse-then-build behavior). Trust-safe because any uncertainty falls through to
  build, so the worst case is today's behavior.
- **Tests**: `tests/test-reuse-done-recognition.sh` (registered in
  `tests/run-all-tests.sh` and `scripts/local-ci.sh`) exercises the gate with a
  stubbed model seam across done+green, done+red-downgrade, inconclusive,
  incremental-only-unsatisfied, opt-out, update-never-fast-stops, the negative
  fast-paths, and a static no-emoji/no-em-dash scan.

## [7.93.0] - 2026-06-29

### Dashboard fixes: sidebar rebalance, honest App Runner status, stable version

- **Sidebar rebalance**: the left sidebar is now clean navigation that breathes;
  the System Status panel + session controls move into a new COLLAPSIBLE right
  sidebar (remembered state; a 48px rail with a live connection dot when
  collapsed; a11y + responsive). This also fixes a real reachability bug where
  the tall status panel starved the left nav to ~88px, leaving only 2 of 16 tabs
  clickable - all 16 are now reachable.
- **App Runner honest status**: a skill/CLI-built app (no app-runner.json) was
  always reported "stopped" even while serving. The dashboard now probes the
  recorded port (real TCP connect, off the event loop) and reports running with
  the real URL ONLY when it genuinely answers - never fabricated; excludes the
  dashboard's own port and compose-owned detections; honest "stopped" when the
  port is not serving.
- **Stable version display**: the System Status version flipped between a stale
  per-project value (baked into a project's state file by whatever engine last
  built it) and the live version. All status paths now read the single live
  engine version, so it no longer flips.

## [7.92.0] - 2026-06-27

### Zero-friction adoption: fail-open preflight, honest failure diagnosis, CLI polish

First-run and error-diagnosis improvements so a new user gets unblocked fast and a
failed build explains itself, with every check fail-open and honest.

Added (first-run preflight, advisory):
- `validate_api_keys` now does a fast preflight before a build: git presence (a
  genuine hard requirement - the build inits a repo - so a missing git blocks with
  a copy-paste fix), plus ADVISORY node-version and provider-reachability checks
  that WARN and continue (never block a working user; the real call is the test).
  Opt out of the network probe with `LOKI_SKIP_NET_PREFLIGHT=1`.

Added (failure diagnosis):
- On any failed/empty iteration or a mid-run crash, the engine writes a classified
  `.loki/state/LAST_ERROR.json` ({iteration, error_class, brief, timestamp}),
  cleared at the start of every fresh run. `loki why` now surfaces it (text +
  `--json`) only when the current run actually failed - never beside a success.
- On any failed build exit, a one-line "run loki why" hint + a `.loki/NEXT_STEPS.txt`.
- Rate-limit waits now log the human wait/reset time (not a silent backoff) and
  write a best-effort `.loki/signals/RATE_LIMITED` record (forward-laid).

Added / changed (CLI + doctor):
- npm global-bin PATH guidance after a provider CLI install that isn't on PATH.
- Consistent first-run onboarding between bare `loki` and `loki help`; deprecated
  `run` demoted out of main help into `loki run --help`.
- Bash route now has the update-available nudge (parity with the Bun route),
  surfaced via `loki doctor`; friendlier unknown-command pointer + grouped
  "more commands" footer.
- `loki doctor` Python check reworded honestly: Python 3.12 is recommended for
  memory vector search; core memory and the rest of Loki work without it (WARN,
  not a hard fail).

## [7.91.1] - 2026-06-27

### Fix: green the CI shell suite (caveman moat-audit false positive)

The v7.91.0 fail-fast auth preflight added an error-message line that prints
`claude login` as a fix hint. The caveman moat-audit (`test-caveman-flags.sh`)
does a tree-wide scan for unsuppressed `claude` subcalls and matched that literal
string, failing the CI "Shell tests" job. Whitelisted `claude login` in the audit
(it is a user-instruction string, not a spawned subcall - same class as the
already-whitelisted `claude auth status` / `command -v claude`). No runtime
behavior change; all other v7.91.0 features intact.

## [7.91.0] - 2026-06-26

### Zero-friction adoption: per-build workspace + fail-fast auth + honest phase state

- **Per-build workspace param + workspace-scoped endpoints**: optional path-guarded
  `workspace` param on `/api/control/start` and workspace-scoped `/api/status`,
  `/api/cost`, `/api/proofs`, `/api/proofs/:id` (validated against the workspace-root
  allowlist, traversal-safe, deny-by-default), so a host can run and correlate a
  per-build proof by exact run_id. Proven: `proof.run_id == trust-run-id`.
- **Fail-fast auth preflight**: an expired Claude login used to pass the key-presence
  check and then 401 on the first call, leaving the build stalled at BOOTSTRAP with
  no clear cause. `validate_api_keys` now does a zero-network, zero-token local
  expiry check and stops immediately with a `claude login` fix. Fail-open on any
  unknown schema; opt out with `LOKI_SKIP_AUTH_PREFLIGHT=1`.
- **`loki doctor` expired-login warning**: mirrors the preflight so a user catches an
  expired login BEFORE starting a build.
- **Honest phase state**: `currentPhase` now advances BOOTSTRAP -> BUILDING ->
