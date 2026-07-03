# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.117.1] - 2026-07-02

### Fixed

- **CI: fix ShellCheck RED on completion-council.sh and test-heal-assess-readiness.sh.**
  `autonomy/completion-council.sh` lines 1768-1774: a `python3 -c "..."` invocation
  had Python comment lines containing literal double-quotes (`pass:"inconclusive"`,
  `status:"no_tests_run"`, `runner=="none"`). Those unescaped `"` prematurely closed
  the shell double-quoted string, causing SC2140 + SC1078 warnings that failed the
  CI ShellCheck gate. Fixed by converting the invocation to a quoted heredoc
  (`python3 <<'PYEOF' ... PYEOF`) which makes ALL inner quotes safe. Behavior is
  identical: zero-test INCONCLUSIVE routing (anti-fake-green, #82) is preserved.
  `tests/test-heal-assess-readiness.sh` lines 100 and 240: `cd "$FIX"` inside
  subshells lacked `|| exit 1`, triggering SC2164. Fixed inline.
  Non-regression verified: 5 test cases (pass:true/PASS, pass:false/FAIL,
  pass:"inconclusive"+status:"no_tests_run"/INCONCLUSIVE, runner=="none"/PASS,
  malformed-JSON/INCONCLUSIVE) all produce outputs identical to pre-fix baseline.

## [7.117.0] - 2026-07-02

### Trust + adoption batch (zero-test hardening + rank 13; RED/GREEN, council-gated)

- **Anti-fake-green: a runner that executed ZERO tests now records INCONCLUSIVE,
  not pass.** Completing the v7.116 node --test arc: a `*.test.js` with no `test()`
  calls (node --test exits 0, "# tests 0") and `jest --passWithNoTests` with no
  suites previously recorded pass:true / passed_count:0 -- a mini fake-green.
  Fixed across ALL runners in BOTH the recording paths (autonomy/run.sh in-loop
  test gate + autonomy/verify.sh) AND the READING path (autonomy/completion-council.sh
  evidence gate): a real runner that ran zero tests records
  {pass:"inconclusive", status:"no_tests_run"}, and the completion gate routes
  that to INCONCLUSIVE (pass-through, NOT affirmative green, NOT a block) rather
  than counting the string as pass. A real test file with >=1 passing test still
  records pass (unchanged); a failing suite still blocks (unchanged). This is a
  shipping-contract change (a repo with jest --passWithNoTests and no tests goes
  from VERIFIED to inconclusive -- intended, honest, source_without_runnable_tests).
  Tests: tests/test-zero-test-inconclusive.sh (13/13) + Case 8 in
  test-evidence-gate-no-tests.sh (29/29; a targeted revert of only the gate proves
  the gate fix is load-bearing).
- **rank 13 -- `loki heal --assess` read-only modernization readiness triage.** A
  new read-only subcommand that scans a codebase and emits a readiness report:
  LOC / language mix, technical-debt signals, maintenance-risk indicators, a
  modernization maturity-level placement, and ranked candidate targets with
  rationale -- all from real deterministic scans (never fabricated numbers).
  Proven READ-ONLY: `git status` stays clean and no .loki dir is created in the
  target after --assess. Test: tests/test-heal-assess-readiness.sh (9/9, incl. the
  read-only assertion).

Both tests wired into run-all-tests.sh + local-ci.sh. The zero-test verdict-path
change was confirmed by a live calibration of the shipped artifact: a real repo
with a `*.test.js` containing zero `test()` calls recorded runner:node-test,
status:inconclusive ("runner ran but executed zero tests"), verdict CONCERNS -- no
fake-green. Reviewed by a 3-reviewer council; a third item (grill-report wiring)
was deferred because it widened the surface of a separate, pre-existing no-HITL
hang on spec-internal contradictions.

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
