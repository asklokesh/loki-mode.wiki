# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [6.83.0] - 2026-04-24

### Added

- **Managed Agents Memory integration -- Phase 1 MVP (opt-in).** Loki can now
  mirror a whitelisted subset of RARV-C learnings to a Claude Managed Agents
  memory store, giving cross-project audited history. Fully embedded in the
  RARV-C cycle; no new commands. REASON phase augments context with related
  prior patterns/verdicts pulled from the managed store; REFLECT/VERIFY phase
  shadow-writes high-importance episodes and completion-council verdicts.
- Parent flag: LOKI_MANAGED_AGENTS=false (default). Child: LOKI_MANAGED_MEMORY=false
  (default). Both must be true for any managed path to activate. Child on with
  parent off fails fast at startup with a clear error and exit code 2.
- New package memory/managed_memory/ contains the single anthropic SDK import
  in the codebase. CI invariant: grep -r "^import anthropic" autonomy/
  providers/ mcp/ dashboard/ must remain empty.
- API unreachable falls back to local path with a managed_agents_fallback event
  to .loki/managed/events.ndjson (single-writer convention). No retry-storm;
  one WARN line per failure.
- Beta header pinned: managed-agents-2026-04-01. Centralized in
  memory/managed_memory/_beta.py::BETA_HEADER.
- FakeManagedClient (memory/managed_memory/fakes.py) for deterministic CI
  tests. Five new tests under tests/managed_memory/ cover the flag matrix,
  SDK isolation invariant, kill-switch fallback, shadow-write envelope + 409
  retry path, and retrieve/hydrate semantics.

### Not tested (honest disclosure)

- End-to-end roundtrip against a real ANTHROPIC_API_KEY + beta access
  (requires live API). Automated CI uses FakeManagedClient. The client module
  is validated only through the kill-switch test (unreachable URL + invalid
  key) which proves graceful fallback -- not successful round-trip.
- Long-horizon cross-project citation quality.
- Multiagent callable_agents (scheduled for Phase 3+, EXPERIMENTAL).

### Rollback

- LOKI_MANAGED_AGENTS=false (default) restores identical v6.82.0 behavior.

## [6.82.0] - 2026-04-24

### Added

- **S0.2 loki_complete_task MCP tool.** Structured replacement for the previous
  COMPLETION PROMISE FULFILLED string-match. Agents declaring task completion
  now call the tool with completion_statement, evidence, and confidence fields;
  a structured event and signal file drive run.sh detection. Legacy grep is
  available via LOKI_LEGACY_COMPLETION_MATCH=true for rollback.

### Changed

- **S1.1 build_prompt restructured to static-first with a cache breakpoint.**
  The 17 dynamic context blobs are now wrapped in a <dynamic_context> tail
  block; the stable RARV/SDLC/autonomy instructions form the prefix. A literal
  CACHE_BREAKPOINT marker sits between them, documenting the stable prefix
  boundary and preparing the codebase for Claude API cache_control when the
  CLI path is migrated. Expected cache-hit-rate improvement on multi-iteration
  sessions. Rollback: LOKI_LEGACY_PROMPT_ORDERING=true restores the previous
  concatenation order.

### Notes

Token-economics instrumentation now captures cache_read_input_tokens and
cache_creation_input_tokens from the Claude stream-json usage frames when
present; values stored in .loki/memory/token_economics.json. Cache hit ratio
can be computed as cache_read / (cache_read + cache_creation).

## [6.81.1] - 2026-04-24

### Fixes

- **loki plan estimator honors LOKI_SESSION_MODEL.** The cost/iteration estimator in `autonomy/loki` was still computing the old per-iteration tier rotation even after v6.81.0 pinned the main-loop model. With the default LOKI_SESSION_MODEL=sonnet, real cost is ~60% lower than the old estimate quoted. LOKI_LEGACY_TIER_SWITCHING=true restores the legacy rotation display for users who override.

### UX improvement

- **Plan auto-shown in `loki start` and `loki run`.** Users no longer need to invoke `loki plan` separately. The PRD analysis (complexity, iterations, token and cost estimate, time estimate) prints automatically at the start of `loki start` and `loki run`. Opt out with `--no-plan`. `loki plan` remains available as a standalone command for explicit analysis.
- Plan-analysis logic extracted to a reusable shell function -- no duplicated code.

### CI

- **Release workflow: Docker Hub description update is non-blocking.** Image publish and description-update are now independent; PATs lacking admin scope no longer fail the release. Image push still fully gates the workflow.

## [6.81.0] - 2026-04-23

### Tier 0 deletions — stop compensating for native Claude capabilities

First slice of the RARV-C lean-harness upgrade plan (see /Users/lokesh/.claude/plans/polished-waddling-stardust.md):

- **S0.1 Session-pinned model (cache hygiene).** Added `LOKI_SESSION_MODEL` env var (default `sonnet`); main loop no longer switches models per-iteration. `get_rarv_tier` preserved for subagent dispatch (S1.3 scope). Rollback: `LOKI_LEGACY_TIER_SWITCHING=true`. Fixes prompt-cache invalidation on every 4-iteration RARV cycle.
- **S0.3 Removed `CONTEXT_CLEAR_REQUESTED` signal.** Claude 4.6/4.7 manages its own context natively via compaction + context editing. Deleted `check_context_clear_signal()` and signal references across run.sh, SKILL.md, skills/troubleshooting.md, autonomy/CONSTITUTION.md.
- **S0.4 Removed PRE-ACT goal-drift scaffolding.** Documented as "Planned" with no automated enforcement — phantom feature. Deleted from SKILL.md Planned Features table and references/core-workflow.md RARV diagram.
- **S0.5 Removed proactive compaction reminder.** Per-iteration "PROACTIVE_CONTEXT_CHECK" block and `COMPACTION_INTERVAL` variable deleted. Claude handles compaction natively.

### Notes

Dead-weight deletion only — no functional additions. `skills/quality-gates.md`, completion council, RARV-C generator-verifier loop, and all existing safety gates preserved unchanged. Next release in the plan: S0.2 (completion-tool call) + S1.1 (prompt inversion) for prompt-cache recovery.

## [6.80.1] - Shellcheck fix for benchmarks/magic-ab/run.sh

v6.80.0's Release workflow shipped successfully (npm, Docker, Homebrew,
VSCode all green via the gate), but the separate Tests workflow matrix
failed on a shellcheck warning I missed locally: SC2034 -- unused
`REPO_ROOT` variable in `benchmarks/magic-ab/run.sh`. Removed.

Local shellcheck now clean on the file. Pre-push hook (pytest) did
not catch this because shellcheck is not currently part of the hook.
Adding it is a follow-up candidate.

## [6.80.0] - Magic Modules distribution fix (real bug found by running it) + A/B benchmark with first honest results

This release ships from a real end-to-end execution of `loki start` against
the Claude provider, not just unit tests. That run uncovered a previously
silent shipping bug and produced the first measured A/B comparison of the
magic debate gate.

### Fixed (real-world bug surfaced by actually running the orchestrator)
- **`magic/` Python package was missing from npm tarball**
  (`package.json` `files` field) and from both Docker images
  (`Dockerfile`, `Dockerfile.sandbox`). Every `npm install -g loki-mode`
  user since v6.76.0 silently skipped Magic Modules with the log line
  `[magic] Token extraction skipped: No module named 'magic'`. The
  feature compiled, the tests passed, but the package didn't ship the
  code. Found by running `loki start` end-to-end on a real PRD and
  noticing the skip message. Adding `"magic/"` to `files` and
  `COPY --chown=loki:loki magic/ ./magic/` to both Dockerfiles
  restores the feature for all distribution channels.

### Added
- **`benchmarks/magic-ab/`**: A/B benchmark harness (`run.sh`,
  `compare.py`, `prd.md`, `README.md`) that runs the same PRD twice
  -- once with `LOKI_GATE_MAGIC_DEBATE=true` and once with `false`
  -- and emits a side-by-side metrics report.
- **`benchmarks/magic-ab/RESULTS-2026-04-18.md`**: first measurement
  results with full honest interpretation. Headline: at 1-iteration
  scale on a small (single-component) PRD the gate did **not**
  visibly differentiate output -- both arms produced clean,
  accessible Counter implementations of comparable quality.
  Probable reasons documented (PRD scanner did not seed any specs;
  council declared completion in 1 iter; SDLC ACCESSIBILITY phase
  already pushes a11y in both arms). Worth re-running on a larger
  multi-component PRD over more iterations.

### Verification (executed live, not just static)
