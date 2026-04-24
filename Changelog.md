# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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
- `loki start --provider claude` ran twice end-to-end (gate ON and
  gate OFF arms). Both completed cleanly in 1 iteration with status
  `completion_promise_fulfilled`.
- BOOTSTRAP hook fired: `[magic] Extracted design tokens: 0 colors,
  0 spacing` -- confirming `magic/core/design_tokens.py` is reachable
  and runs (the 0/0 is the correct empty-codebase result, not a bug).
- `npm pack --dry-run | grep magic/ | wc -l` -> 20 files now in
  tarball (was 0 before this commit).
- Pre-push hook 567/567 pass.

### Known follow-ups (not blocking this release)
- Multi-iteration A/B (5-10 iters per arm) on a multi-component PRD
  to surface the gate's effect under realistic conditions.
- PRD scanner vocab does not match "Counter" -- the seeded specs were
  empty in both arms. Either widen `UI_COMPONENT_VOCAB` or document
  the contract more explicitly.
- Token cost tracking: `.loki/metrics/efficiency/` was empty after
  both runs, so cost-side comparison was not possible. Investigate
  whether the cost recorder is wired in for non-Cline providers.

## [6.79.0] - Release-gate dep fix, contributor docs, state-machine doc auto-regen, providers/models endpoint, model-catalog probe cron

v6.78.0 introduced a `gate` job in the Release workflow that successfully blocked
the publish jobs -- but the gate itself failed because its pip install was
narrower than the matrix Tests workflow, so v6.78.0 never reached npm/Docker
despite passing the full Tests matrix. This release fixes the gate and adds the
remaining Release 2 work: contributor policy, doc-staleness automation, the
backend half of the dynamic model catalog wiring, and a weekly cron that surfaces
new provider models for review.

### Fixed
- **Release gate dependency install** (`.github/workflows/release.yml`):
  the gate now installs the same package set as `python-tests` in
  `test.yml` (`fastapi httpx pydantic sqlalchemy[asyncio] aiosqlite uvicorn`).
  Previously it pip-installed only `pytest`, so the test collection failed
  with `ModuleNotFoundError: httpx / sqlalchemy` and blocked the publish.

### Added
- **`/api/providers/models` endpoint** (`dashboard/server.py`): returns
