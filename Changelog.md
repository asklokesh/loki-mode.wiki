# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.115.0] - 2026-07-02

### Adoption-friction + accuracy batch (ranks 6, 7, 10; RED/GREEN measured)

Driven from docs/research-2026-07/gap-analysis-backlog.json. Built in isolated
worktrees, each proven with a fixture RED/GREEN test, wired into run-all-tests.sh
AND local-ci.sh. All three are bash/python-only (no loki-ts mirror exists for
`loki verify` or the proof generator), so no Bun-parity surface is touched.

- **rank 10 -- code-scope / locality record (accuracy, ADVISORY-first).**
  `loki verify` now emits a structured scope record in evidence.json:
  {files_changed, net_lines, verdict, advisory:true, thresholds}. Verdict is
  "ok" under soft thresholds, "warn" over them, and "block" ONLY when an operator
  explicitly sets a hard cap (`LOKI_SCOPE_MAX_FILES` / `LOKI_SCOPE_MAX_NET_LINES`)
  and it is exceeded. Critically, the record NEVER feeds verify_compute_verdict and
  never emits a gate, so by default it CANNOT change the exit code or block a build
  (zero friction regression, verified). Greenfield builds are byte-identical by
  construction (the helper is reachable only via `loki verify`, never `loki start`).
  Test: tests/test-verify-scope-record.sh (4/4).
- **rank 7 -- deterministic setup-recipe writer (adoption-friction).** After a
  verified runtime boot, `loki verify` now writes .loki/setup-recipe.json
  {install, seed, env_keys, start, port, health_path} so later verify/e2e runs
  replay the exact steps instead of re-detecting heuristically (Devin's saved-setup
  pattern; the CONSUMER already existed). SECURITY: env_keys are variable NAMES
  ONLY -- the writer never reads the value side of any env line, proven by a test
  that plants a secret value and asserts it is absent from the recipe. A failed
  boot writes no recipe. Test: tests/test-verify-setup-recipe.sh (3/3, incl. the
  secret-leak assertion).
- **rank 6 -- work-based engineering-hours estimate in proof.json
  (adoption-friction).** proof.json gains a top-level `effort_estimate`
  {hours, low, high, method, model, inputs_hash, calibrated, label,
  estimator_version}. It is a work-based estimate (diff insertions/deletions +
  files + tests + brief size), so two builds of different scope get materially
  different hours (a 1-line tweak vs a full-stack feature differ by >3x -- the old
  flat "iterations x 15min" gave both the same 30min). HONESTY: it FAILS OPEN to
  the deterministic heuristic when no model is available (method="heuristic",
  model=""), and method="llm" ONLY when an opt-in `LOKI_EFFORT_LLM=1` model call
  actually returned a parseable number -- it never fabricates an LLM figure. Every
  estimate is labeled `calibrated:false` ("uncalibrated") until a real
  ground-truth calibration dataset exists (tracked follow-up). effort_estimate is
  a TOP-LEVEL key, kept out of the facts block, so the LLM opinion can never leak
  into the deterministic proof headline. inputs_hash is a sha256 over the canonical
  inputs (recomputable from the written receipt) for auditability. The existing
  `loki metrics` iterations-based report is unchanged. Test:
  tests/test_effort_estimate.py (7/7); no proof-verify change needed (re-hashes the
  whole dict; 50 proof pytests still pass).

## [7.114.0] - 2026-07-02

### Accuracy + speed moat batch (4 research-grounded items, RED/GREEN measured)

Driven from docs/research-2026-07/gap-analysis-backlog.json (ranks 2, 8, 9, 15).
Each built in an isolated worktree, proven with a fixture RED/GREEN test, parity-locked
with the loki-ts runner where a mirror exists, and gated by a full 3-reviewer council.
No trust-core gate weakened; the deterministic evidence gate and anti-sycophancy
devil's-advocate remain authoritative.

- **rank 15 -- council convergence floor (speed).** For the convergence-detection
  path ONLY (a run with NO explicit completion claim), the council may now evaluate
  as early as `LOKI_COUNCIL_MIN_ITERATIONS` when affirmative evidence is already green
  (tests present + passing; checklist has items and none failing), instead of waiting
  for the next `LOKI_COUNCIL_CHECK_INTERVAL` boundary. MEASURABLE: on the fixture a
  genuinely-complete no-promise run stops at iteration 2 instead of grinding to
  iteration 5. This changes only WHEN the council evaluates, never WHETHER it approves:
  an early evaluation flows into the SAME council_evaluate (hard checklist gate +
  evidence gate + aggregate vote + devil's-advocate-on-unanimous); there is no
  green-evidence shortcut that returns DONE bypassing the vote. Stagnation and evidence
  gates still block premature/unverified stops; the explicit-claim and circuit-breaker
  paths are byte-unchanged. New knob `LOKI_COUNCIL_CONVERGENCE_EARLY` (default ON --
  this IS a live default behavior change to the no-claim stop path); set 0 to restore
  interval-only checking. Bash-only (the loki-ts council shouldStop is a stub). Test:
  tests/test-council-convergence-floor.sh (14/14; the early branch reverted makes 3
  positive cases fail = non-vacuous).
- **rank 8 -- mode-aware RARV instruction (speed).** The build_prompt "RALPH WIGGUM"
  instruction emitted "There is NEVER a 'finished' state - always find the next
  improvement" in EVERY mode, including finite PRD/checkpoint runs that carry a
  completion promise -- a self-contradiction that drove unrequested extra iterations.
  Now gated: perpetual / no-completion-promise runs keep the never-finished directive;
  finite runs instead get "when the PRD requirements are implemented and completion
  gates pass, claim done and STOP; the completion gates are the authority on done." The
  unverifiable "2-3x quality improvement" clause is removed from ALL modes.
  Parity-locked with rarvInstruction() in loki-ts.
- **rank 16 -- parallel independent tool calls (speed).** build_prompt now instructs
  the inner agent to issue independent read-only lookups (reads, greps, file lookups,
  LSP checks) in a single message so they run in parallel. No new env knob.
  Parity-locked in loki-ts. (Applies to every prompt-carrying mode; the deliberately
  minimal legacy-degraded escape-hatch prompt is unchanged.) Ranks 8+16 test:
  tests/test-rarv-parallel-build-prompt.sh (18/18); loki-ts build_prompt parity 60/60.
- **rank 9 -- maintainer-mergeability reviewer + weighted quality score (accuracy).**
  run_code_review gains an always-on "would a maintainer merge this" reviewer (rubric:
  scope creep, dead/duplicated code, convention-conformance) alongside
  architecture-strategist. NOTE: this makes the review council spawn 4 reviewers
  instead of 3 (roughly +33% review LLM cost; the unanimous-approve + devil's-advocate
  path now keys on 4/4). The aggregator emits a numeric `quality_score` in aggregate.json:
  0 if any blocker, else 100 - 5*medium - 2*low (floored at 0). MEASURABLE: a tight fix
  with no non-blockers scores 100; one Medium non-blocker scores 95; any blocker scores
  0. Existing Critical/High = block, Medium/Low = non-blocking is UNCHANGED -- the score
  is reported, and only ADVISORY unless the opt-in `LOKI_REVIEW_MERGEABILITY_MIN` floor
  is set (default OFF, so no new blocking behavior). Parity-locked in loki-ts
  quality_gates.ts. Tests: tests/test-mergeability-review.sh (10/10) + loki-ts
  quality_gates (105/105).
- **rank 2 -- source-grounded acceptance checklist (accuracy, critical).**
  checklist_oracle_triangulate now triangulates the acceptance checklist against actual
  codebase source, not spec prose alone: (1) each spec'd HTTP endpoint must map to a
  real route/handler in source across express/fastify/flask/fastapi/django/spring/
  jax-rs/go/rails, path-params normalized (unmatched -> High `oracle-route-missing`,
  mirroring the existing oracle-datastore-conflict shape); (2) spec'd public API symbols
  are verified to EXIST via the LSP proxy (new additive `mcp/lsp_proxy.py --check-symbols`
  one-shot probe that mirrors the existing --write-diagnostics contract), NOT via LLM
  grep -- and fail-open to inconclusive (never a fabricated exists) when no language
  server is reachable; (3) a plaintext-password domain-invariant check (positive-evidence
  only; suppressed when a hash primitive is present). MEASURABLE: on 3 clean fixtures the
  false-positive count is 0; a spec naming an absent /orders endpoint yields a High
  finding; a plaintext password store yields an invariant finding. Bash-only (no loki-ts
  oracle mirror exists). Test: tests/test-oracle-source-grounded.sh (16/16, FP rate 0).
  HONEST LIMITATION: the LSP symbol-miss High path needs a live fast language server; in
  environments without one (or a cold server past the timeout) the LSP leg fail-opens to
  inconclusive, which the test covers explicitly.

All four tests are wired into tests/run-all-tests.sh AND scripts/local-ci.sh. No
behavior change to any shipping `loki` command surface.

## [7.113.0] - 2026-07-02

### Wave-4 bug-hunt fixes (4 real, reproduced, RED/GREEN-tested)

- **Healing friction gate: two HIGH fail-open bugs closed** (trust-adjacent).
  The friction safety gate in `hook_pre_healing_modify` (`autonomy/hooks/migration-hooks.sh`)
  decides whether an autonomous healing edit may remove catalogued friction.
  Two independent fail-open holes let a removal through that should have been
  blocked: (A) type-coercion -- `safe_to_remove` was read with Python truthiness,
  so the JSON string `"false"` (truthy) wrongly cleared the block; (B)
  blacklist-only -- the gate blocked only the two labels `business_rule`/`unknown`,
  so any LLM-invented classification with `safe_to_remove:false` slipped past.
  Fix: strict-boolean whitelist -- `safe = (friction.get('safe_to_remove') is True)`
  then block unless explicitly cleared, regardless of classification label. Only
  a real JSON boolean `true` clears; strings, ints, null, and missing keys all
  block. Not over-blocking: the healing protocol's prescribed clearance path
  (`safe_to_remove:true`) is preserved, and heal-mode-off / non-matching frictions
