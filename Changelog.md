# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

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
- Documentation quality gate now auto-generates docs in the autonomous loop
  (LOKI_AUTO_DOCS=true default) instead of scoring the run down and telling the
  user to run a separate command.
- Cost-estimator comment corrected to reflect that a fable pin resolves to and
  quotes Opus (v7.39.1 behavior), and a narrow test-evidence freshness-marker
  ordering window was closed.

### Changed
- Caveman compression level is now inferred from the RARV tier instead of a fixed
  default: planning (architecture / design, highest nuance) -> lite; development /
  fast -> full; auto-inference never selects ultra. Conservative for accuracy
  (protects design nuance). LOKI_CAVEMAN_LEVEL still overrides as an opt-out, and
  the no-raise guard (never raise a user's lower global level) is preserved.
  Parity across the bash and Bun routes; also fixed a Bun-route case where a
  user's global "off" did not opt out of activation.
- Caveman moat coverage extended to the loki CLI surface: a new tree-wide audit
  (tests/test-caveman-loki-coverage.sh) asserts no captured-output subcall in
  autonomy/loki is left uncompressed-unsafe; free-form narration sites activate,
  the captured docs deliverable hard-suppresses (so generated docs are never
  compressed into terse output).

## [7.41.0] - 2026-06-14

### Added
- Optional output-token compressor integration (caveman). caveman
  (https://github.com/JuliusBrussee/caveman, MIT, vendor-less pin) is a Claude
  Code skill + SessionStart hook that instructs the model to compress its OUTPUT
  tokens only (prose style), keeping all technical substance. Loki ACTIVATES it
  on free-form generation (the main RARV development loop and parallel dev
  streams) to cut output-token cost, and HARD-SUPPRESSES it on every
  parsed-output trust-gate subcall so determinism is never affected: the
  completion-council votes (VOTE:), the code-review verdict (^VERDICT:), the
  adversarial probe, the merge-conflict resolver, and the USAGE.md regen all run
  with compression OFF (CAVEMAN_DEFAULT_MODE=off). The carve-out is DEFAULT-SUPPRESS
  by construction: a single `export CAVEMAN_DEFAULT_MODE=off` in
  `autonomy/lib/claude-flags.sh` (the one module every Loki process tree sources)
  makes EVERY claude subcall inherit suppression, so any parsed trust-gate call --
  existing or future, in any tree (run.sh, completion-council, council-v2,
  voter-agents, grill) -- is suppressed unless a site explicitly opts into
  compression. Activation (the compression level) is then set per-invocation ONLY
  at the known free-form generation sites (main RARV loop, parallel dev stream).
  This fails safe: a missed activation site only loses token savings, never
  corrupts a verdict. A tree-wide audit test asserts no parsed claude subcall is
  left unsuppressed.
  - Claude-provider-only. On Codex / Cline / Aider, caveman is unavailable and
    the run is byte-identical to before (clean degrade, honest stderr).
  - Default-on, opt out with `LOKI_CAVEMAN=0`. Level via `LOKI_CAVEMAN_LEVEL`
    (default `full`; also `lite`, `ultra`, `wenyan*`). Version pin via
    `LOKI_CAVEMAN_VERSION` (default `1.9.0`); vendor-less -- Loki ships no copy of
    caveman and bootstraps the pinned version on demand (idempotent, cached
    marker under `.loki/`, opt out with `LOKI_CAVEMAN_AUTO_BOOTSTRAP=0`).
  - NEVER applied to trust gates. When the legacy completion-prose match is in
    use (`LOKI_LEGACY_COMPLETION_MATCH=true`), main-loop activation is disabled so
    compression can never mangle the prose completion-promise grep. The default
    completion path (the `loki_complete_task` MCP tool / completion signal file)
    is immune to compression and keeps caveman on.
  - Savings are real but bounded (output tokens only, not input/thinking). There
    is no price API, so Loki discloses the savings CLASS, never a dollar figure.
  - Parity-locked across both routes (autonomy/lib/claude-flags.sh predicates and
    loki-ts/src/providers/claude_flags.ts mirror), with a determinism / moat
    carve-out proof in tests/test-caveman-flags.sh and
    loki-ts/tests/providers/caveman_flags.test.ts.

## [7.40.0] - 2026-06-14

### Added
- Autonomous, complexity-gated decision for the no-PRD codebase-analysis pass.
  When no PRD is provided, Loki reverse-engineers a PRD from the existing code.
  On the Claude provider, when the repo is detected as complex (file_count > 50,
  microservices, external deps, or a complex inferred spec), Loki now dispatches
  that read-only analysis pass as a Claude Code Dynamic Workflow (parallel
  fan-out, the `ultracode` trigger) for more thorough first-run analysis, and
  otherwise keeps the cheaper three-pass analysis. The decision is made once per
  run (not always-on) and is parity-locked across both routes
  (autonomy/run.sh and loki-ts/src/runner/build_prompt.ts), evaluated in the same
  order: non-Claude provider or degraded provider -> three-pass;
  `LOKI_USE_CLAUDE_WORKFLOWS=0` -> three-pass (escape hatch);
  `LOKI_USE_CLAUDE_WORKFLOWS=1` -> workflow (force on); variable unset ->
  workflow only when complexity == complex. Simple and standard repos keep the
  byte-identical default behavior. When the workflow path is taken autonomously,
  a one-time stderr disclosure names the higher cost class (no fabricated dollar
  figure; there is no price API) and the `LOKI_USE_CLAUDE_WORKFLOWS=0` opt-out.

### Fixed
- `detect_complexity()` was defined but never called on the bash route, so
  `DETECTED_COMPLEXITY` stayed empty and every complexity consumer
  (effort-for-tier, telemetry, phase selection, and the new analysis gate)
  silently fell back to "standard". It now runs once per run before the first
  prompt build, so the complexity signal is live on bash, matching the Bun route.
- parity-drift CI check: removed an over-normalization that blanked summary
  counts, which was hiding real count drift between the bash and Bun routes.
  The legitimate disk-space and route-specific Runtime normalizations are kept,
  so genuine drift is caught while the prior false positive stays closed.

### Docs
- Installation guide now leads with Bun as the recommended install
  (`bun install -g loki-mode`) with npm as a fully supported alternative,
  matching the README and clarifying that the core autonomous engine runs the
