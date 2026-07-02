# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.116.0] - 2026-07-02

### Trust-core fixes surfaced by a live calibration build (RED/GREEN, council-gated)

A real bounded engine build (the shipped v7.115 artifact against a 3-item PRD)
produced a genuinely-working, fully-tested deliverable, and surfaced two real
defects that no fixture caught. Both are fixed here with RED/GREEN tests.

- **TRUST DEFECT: passing tests were recorded as `tests: not_run`, so
  genuinely-correct, fully-tested work got a NOT VERIFIED headline (false
  negative).** The test-runner detection did not recognize Node's built-in
  `node --test` runner (stable since Node 18, runs `*.test.{js,mjs,cjs}` with
  zero config and NO package.json). A deliverable of slug.js + slug.test.js
  (9/9 passing) fell through to `runner:none / status:not_run /
  verification_gap:source_without_tests`, so the proof honestly derived NOT
  VERIFIED -- a false negative that is as corrosive to a trust-as-product engine
  as fake-green. The detection lives in BOTH paths (the in-loop test gate in
  autonomy/run.sh AND the `loki verify` gate in autonomy/verify.sh); both are
  now fixed. A `node --test` branch was added as a FALLBACK below every explicit
  path (a package.json declaring vitest/jest/mocha still selects that runner):
  it fires only when `node` is on PATH and matching test files exist, records
  the REAL result (runner="node-test", pass from exit code, parsed counts), and
  a FAILING suite records pass:false (never swallowed). Source without test
  files still records source_without_tests (no over-fire); no node still falls
  through to the honest inconclusive path (never fabricates a pass). Test:
  tests/test-node-test-detection.sh (9/9 incl. both-paths + failing-honesty +
  jest-no-regression cases).
- **BUG: double-`.loki` path when writing the COMPLETED / orchestrator state
  markers.** `autonomy/loki` sets `LOKI_DIR="${LOKI_DIR:-.loki}"`, and two sites
  in autonomy/run.sh defined `loki_dir` with the `/.loki` OUTSIDE the `:-`
  default (`"${LOKI_DIR:-${TARGET_DIR:-.}}/.loki"`), so a set LOKI_DIR of `.loki`
  became `.loki/.loki` -- the build failed with
  `.loki/.loki/COMPLETED: No such file or directory`. Both sites
  (`_advance_current_phase` + `main`) are corrected to the sibling form
  `"${LOKI_DIR:-${TARGET_DIR:-.}/.loki}"` (the `/.loki` inside the default), so a
  set LOKI_DIR is used as-is. Behavior when LOKI_DIR is unset is unchanged. An
  exhaustive repo-wide audit confirms these were the only two buggy sites. Test:
  tests/test-loki-dir-double-path.sh (11/11).

Both tests are wired into run-all-tests.sh + local-ci.sh. No behavior change to
any shipping command surface beyond correctly recording a Node test run and
writing the marker to the right path.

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
