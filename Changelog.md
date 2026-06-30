# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.97.0] - 2026-06-29

### Wave-5 hardening: memory, events, healing, provider parity + FIX A rework

- **Memory** (`memory/storage.py`, `memory/engine.py`): importance calc clamps a
  non-numeric/negative access_count (was a TypeError on stored strings); shared
  namespace charset validation so __init__ and with_namespace cannot drift, and
  with_namespace rejects empty/whitespace/non-string (was silently resolving to
  root); a corrupt ISO timestamp on one record no longer crashes the whole
  retrieval batch (tolerant parse keeps the record retrievable).
- **Memory namespace + RAG** (`memory/retrieval.py`, `memory/rag_injector.py`):
  unstamped legacy entries are EXCLUDED from a namespaced query by default
  (closes a silent cross-namespace read leak; opt-in escape hatch retained);
  memory fields are sanitized before entering the prompt (prompt-injection
  hardening: control-char strip, newline collapse, markdown-header/code-fence
  defang, length cap).
- **Events** (`events/bus.py`, `events/emit.sh`): widened the deterministic
  dedup id from 32-bit to 64-bit (collisions could silently drop distinct
  events); event-file write is now temp-file + atomic rename (was non-atomic,
  could expose truncated JSON to readers); removed dead/malformed sed escape
  entries (the awk pass already emits valid JSON for control chars).
- **Healing** (`autonomy/hooks/migration-hooks.sh`): snapshot pairing contract
  enforced (a revert with no matching snapshot fails loudly instead of silently).
- **Provider parity** (`autonomy/run.sh`): Claude parallel-worktree invocations
  now apply the same auto-flags (effort, max-budget, fallback model, mcp-config)
  as the main invocation.
- **FIX A rework** (`loki-ts/src/runner/autonomous.ts`): the Bun runner honors
  the quality-gate verdict with CORRECT bash parity - it refuses completion only
  on a real code_review BLOCK (gated on hardGates), not on the broad
  blocked||escalated that over-blocked clean runs in the reverted first attempt.
  Clean runs still complete (autonomous.test.ts 17/17, not edited to pass).

  The mcp code-index staleness finding was investigated and REFUTED (the path
  already uses an atomic manifest rename); no change made.

## [7.96.0] - 2026-06-29

### Trust moat: council force-review path fails closed

- **Council force-review path now fails CLOSED** (`autonomy/run.sh`): the
  interval force-review gate chain had the same fail-open hole fixed on the
  default route in v7.95.0 (a missing gate fn silently skipped), letting a
  partial council-library load force-approve completion ungated. It now probes
  the core gate functions first and refuses the force approval if any is missing.
  Found by the wave-4 adversarial bug-hunt.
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
