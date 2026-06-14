# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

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
  same on both routes (you lose no capability by choosing Bun).

## [7.39.1] - 2026-06-14

### Fixed
- Fable model (claude-fable-5) is not available at the Claude API ("Claude
  Fable 5 is not available, use Opus 4.8"). A session pin, mid-flight override,
  or architect opt-in to fable now resolves to opus consistently across all
  three readers: the dispatched model (providers/claude.sh resolve_model_for_tier,
  autonomy/run.sh static fallback and the final pre-argv backstop,
  loki-ts claudeTierToModel and rarv.ts getProviderTierParam), the `loki plan`
  cost quote, and the dashboard effective-model. A fable pin now both runs AND
  quotes opus ($5/$25), not fable ($10/$50), so the quote matches the dispatch
  (cost honesty). The fable tier label, session-pin parsing (fable stays a valid
  input alias), and pricing-table rows are preserved; only the resolved model
  changes. The 224-cell session-pin parity matrix stays green (dispatch == quote
  == dashboard for every fable cell).

## [7.39.0] - 2026-06-14

### Added
- Claude Code plugin and marketplace packaging. Loki now ships a plugin manifest
  (plugins/loki-mode/.claude-plugin/plugin.json) and a marketplace manifest
  (.claude-plugin/marketplace.json) so users can install via the Claude Code
  plugin marketplace: `/plugin marketplace add asklokesh/loki-mode` then
  `/plugin install loki-mode@loki-mode`. The plugin bundles the loki slash
  commands, wires the MCP server via `loki mcp --transport stdio` (PATH-resolved,
  install-location-independent, requires the loki CLI on PATH), and includes an
  opt-in Bash safety guard hook gated on LOKI_GUARD=1 (default OFF). License is
  BUSL-1.1 (source-available), declared as "SEE LICENSE IN LICENSE".

### Changed
- Review tool allowlist (LOKI_REVIEW_ALLOWLIST) is now default-ON. Council
  reviewers run with a least-privilege read/inspect tool surface by default.
  Opt out with LOKI_REVIEW_ALLOWLIST=0. The mutation-blocking denylist is
  unchanged and still takes precedence; the allowlist can only narrow the
  reviewer surface, never grant a mutating tool.
- Front-page `loki --help` trimmed: grill, spec, and cleanup moved to the
  collapsed "More commands" footer to keep the front page lean. All three remain
  fully dispatchable and documented via `loki <command> --help`.

## [7.38.0] - 2026-06-14

### Added
- Claude Code Dynamic Workflows adoption, opt-in and Claude-provider-only
  (issue: workflows-embed). Two surfaces, both additive; the council, the 11
  quality gates, the evidence gate, and the RARV loop are untouched (they stay
  hand-rolled, deterministic, and provider-agnostic by design).
  - `loki ultracode "<task>"`: a passthrough that prepends the `ultracode`
    keyword so a native Claude Code Dynamic Workflow (background multi-agent
    fan-out) runs for the task. Loki adds no orchestration of its own. Opt-in
    (explicit command), capability-gated (Claude provider AND claude CLI
    >= 2.1.154 AND workflows not disabled), with a cost-class disclosure printed
    every time (workflows spawn many agents and cost meaningfully more; no dollar
    figure is shown because there is no price API). Non-interactive without
    `--yes` refuses with exit 2 and zero invocation. On Codex/Cline/Aider or an
    older/disabled CLI it prints an honest message and exits cleanly.
  - `LOKI_USE_CLAUDE_WORKFLOWS=1` (default OFF): when set on the Claude provider,
    the first-run READ-ONLY codebase-analysis pass (the no-PRD reverse-engineer
    step) is dispatched as a workflow fan-out. Default behavior is byte-identical
    when the flag is off or the provider is not Claude (deterministic fallback to
    the existing three-pass analysis). Read-only; never gates "done".
