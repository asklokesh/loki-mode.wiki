# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.41.4] - 2026-06-14

Bun-route parity hardening. The autonomous live route is bash today, so these
are dormant in production, but the Bun route must agree with bash byte-for-byte
before the Phase 6 bash sunset wires it in, and the cross-route parity matrix is
an enforced gate. All fixes mirror the bash source of truth exactly.

### Fixed
- Bun `applyMaxTierCeiling` normalizes `LOKI_MAX_TIER` (lowercase + trim, empty
  means no ceiling) before comparing, matching claude.sh:352. A user-typed
  `LOKI_MAX_TIER="Sonnet"` / `" haiku "` is now honored instead of silently
  blown past. The sonnet ceiling now also caps a `fable` session tier down to
  development (claude.sh:358-362), not only `planning`.
- Bun `claudeTierToModel` reads `LOKI_ALLOW_HAIKU` with exact `=== "true"`,
  matching bash (claude.sh:294, claude-flags.sh:104) and Bun's own
  `fallbackForPrimary`. `LOKI_ALLOW_HAIKU=1` no longer dispatches haiku on one
  path while bash and the rest of the Bun route resolve sonnet.
- Bun caveman `cavemanActivateEnv` branches on whether `LOKI_CAVEMAN_LEVEL` is
  SET (not merely truthy), so an exported-empty `LOKI_CAVEMAN_LEVEL=""` resolves
  to the `full` override like bash (claude-flags.sh:543/709) instead of inferring
  `lite`. The wenyan-* compression ranks now mirror bash exactly so a user's
  global `CAVEMAN_DEFAULT_MODE=wenyan-lite` is honored (no-raise), not raised to
  full.

### Notes
- `applyCodexMaxTier` is intentionally left raw (no normalization): codex.sh
  also compares `LOKI_MAX_TIER` raw, so normalizing only the Bun codex side
  would create drift. Locked with a guard test.
- `getProviderTierParam` (rarv.ts) is unchanged: it mirrors bash's legacy
  fallback table, which applies no max-tier clamp; the clamp lives in
  `applyMaxTierCeiling` on the dispatch path.

## [7.41.3] - 2026-06-14

Accuracy + autonomy hardening from a 10-agent adversarial bug-hunt across the
trust-gate, app-runner, dashboard, healing, and memory surfaces. Every fix has a
concrete trigger and a regression test; latent / dormant-Bun-route / dead-code
findings were deferred (tracked in internal/v7413-bughunt-findings.md).

### Fixed
- Completion gate now blocks on the most-severe code-review state. The guard
  matched `code_review` (BLOCKED) and `code_review_ESCALATED` but not
  `code_review_PAUSED`, so an iteration that hit the PAUSE limit AND claimed
  completion could return "fulfilled", bypassing the human-intervention PAUSE.
- Council vote parsing no longer drops or misreads verdicts: (a) the verdict
  capture no longer `tail`-truncates, so a reviewer that lists many issues can no
  longer push its own `VOTE:` line out of the window and be silently counted as
  REJECT; (b) the matcher is word-bounded and markdown-tolerant, so `VOTE:
  APPROVED` / `VOTE: APPROVE_WITH_CONCERNS` no longer count as a clean APPROVE and
  `**VOTE:** APPROVE` now parses; ambiguous verdicts resolve conservatively.
- council-v2 now uses the ceiling(2/3) quorum like every other council path
  (was a flat threshold of 2, which approved at 2/5 when COUNCIL_SIZE=5); an
  explicit LOKI_COUNCIL_THRESHOLD is still honored.
- App-runner port reconcile liveness-verifies a reconciled port before
  committing it, so a metrics-server port (e.g. 9464) or a DB-connection port
  (5432) logged after the serving URL can no longer become the dashboard preview
  URL, and a correct recorded port is no longer clobbered when the fast-path
  health check flakes. Adds serving-keyword filtering and a Spring Boot
  `port(s): N` parser.
- Dashboard no longer freezes the event loop: `/api/wiki/ask` (up to 180s) and
  `/api/checkpoints` (git + copytree) now run via `asyncio.to_thread`, so one
  request can no longer stall liveness/status/WebSocket for every other client.
  The checkpoint git-sha is now read with the correct project cwd.
- `loki monitor --help` (and `loki assets --help`) now print help and exit 0
  even when Docker / python3 is unavailable, instead of erroring on a
  precondition before reaching the help arm.
- Healing test gate fails CLOSED: when a healing run has no detectable test
  command and LOKI_TEST_COMMAND is unset, the phase gate now BLOCKS with an
  actionable message instead of treating "no tests" as "tests passed" (the
  behavioral-preservation safety net was silently absent). Non-healing callers
  are unchanged.
- Memory consolidation preserves a merged pattern's importance, access_count,
  and last_accessed (previously reset to schema defaults on every merge, so a
  hot, high-importance pattern was repeatedly demoted to the floor, corrupting
  decay and retrieval ranking).

## [7.41.2] - 2026-06-14

CI integrity patch. The v7.41.1 release shipped to npm but its Tests workflow
went red on two test-only defects (the runtime code was unaffected). This patch
makes the suite green again and adds a permanent guard for the class of
regression that v7.41.1 introduced.

### Fixed
- Shell tests: `tests/test-completion-summary.sh` now accepts the v7.41.1
  pathspec-filtered `review_cmd` (`git diff <sha>..HEAD -- . ':(exclude).loki/'`);
  the glob previously required the command to end at `..HEAD`.
- ShellCheck: `_loki_caveman_infer_level` in `autonomy/lib/claude-flags.sh` is
  annotated `# shellcheck disable=SC2120` (its `$1` is intentionally optional with
  a global fallback). Older shellcheck on CI flagged SC2120 as a warning and
  failed the lint gate; newer shellcheck does not.

### Added
- `tests/test-plan-json-smoke.sh`: a fast direct regression guard asserting
  `loki plan --json` exits 0, emits valid JSON with a populated
  `cost.iterations_by_model`, and never prints "unbound variable" (the v7.41.1
  heredoc `$5`-unbound regression). Wired into `tests/run-all-tests.sh`.

## [7.41.1] - 2026-06-14

Accuracy + autonomy hardening. A real first-time-user E2E (published CLI, haiku,
greenfield + brownfield fullstack builds) confirmed both flows produce working,
tested apps, but surfaced verification-machinery gaps that are now closed. Every
fix makes Loki more accurate and more autonomous; all are intelligent defaults
with opt-out env knobs, never a required user decision.

### Fixed
- Code-review gate no longer runs blind on .loki/ churn. The reviewer-prompt diff
  (run_code_review) now excludes .loki/ and .git/ via git pathspec, mirroring the
  evidence gate. Previously, when .loki/ was git-tracked, the diff could balloon
  (observed 2.18 MB), the reviewer model returned empty, all reviewers recorded
  NO_OUTPUT, and the gate passed with zero real review. Additionally, a review
  that yields zero real verdicts (all NO_OUTPUT / unparseable) is now treated as
  INCONCLUSIVE and BLOCKS (bounded one-shot retry first; opt out with
  LOKI_REVIEW_INCONCLUSIVE_BLOCK=0). APPROVE / PASS-with-concerns still pass.
- Verified-completion gate no longer half-blind on missing test evidence. Loki
  now runs the project's own tests and persists .loki/quality/test-results.json
  before the completion evidence gate reads it, so absent test evidence can no
  longer silently pass the test axis. Default-on, opt out with
  LOKI_COMPLETION_TEST_CAPTURE=0; reuses the quality-ladder run (no double test
  execution per iteration).
- App-runner port accuracy. The app child now receives PORT (and HTTP_PORT /
  SERVER_PORT / APP_PORT) so it honors Loki's chosen port, AND Loki reconciles
  the actual bound port from the app's listen line in app.log, updating
  state.json / detection.json / the dashboard preview URL to the real port.
  Previously a guessed port could leave the dashboard Live Preview pointing at a
  dead URL while the app served elsewhere.
- Orchestrator no longer orphans on completion. A normal finish (council stop /
  max-iterations / completion promise) now authoritatively reaps this run's own
  process group (pgid-scoped to .loki/loki.pgid), matching the external `loki
  stop` path, so the orchestrator and its agent terminate cleanly instead of
  lingering. Foreign loki runs (different pgid / .loki) are structurally
  unreachable and untouched.
- Dashboard Live App Preview honesty. A running-but-unreachable app now shows an
  amber "Starting / not responding yet" state instead of a false green "Running"
  badge over a dead iframe; an iframe load failure surfaces an honest
  "could not show the app here" with Open-in-browser + Retry; and a run whose
  process is gone is reconciled to stopped/stale by /api/app-runner/status
  instead of frozen at "running".
