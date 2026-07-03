# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## v7.120.0

### Trust / accuracy (#139)
- **fix(engine): detect + run root-level Python `test_*.py` so validated work reads
  verified.** A Python CLI with a ROOT-LEVEL `test_invoice_cli.py` (no `tests/` dir, no
  config) had its genuinely-passing 16-test suite read as "tests not run" ->
  "VERIFIED WITH GAPS" -- the founder's exact false-negative class (validated work reads
  unvalidated), hitting every Python build of that shape. Fixed in BOTH mirrors (run.sh
  `enforce_test_coverage` + verify.sh `verify_gate_tests`):
  - Detection now sees a shallow root-level `test_*.py`/`*_test.py` (was config-or-tests/
    -dir only).
  - When pytest is absent, falls back to `python3 -m unittest discover` (stdlib, zero
    deps) so a real unittest suite is VERIFIED, mirroring pytest's exact recording path.
  - ANTI-FAKE-GREEN: a zero-discovery unittest run ("Ran 0 tests"/"NO TESTS RAN") is
    inconclusive, never a pass (new `unittest` case in both zero-test guards). A failing
    suite -> failed.
  - Pinned by `test-python-test-detection.sh` (7/7, non-vacuous), 44/44 proof-generator
    unchanged, receipt-flip proven end-to-end. Known bounded edge (documented): the
    fallback's `-p test_*.py` does not match a `*_test.py` naming with pytest absent.

## v7.119.0

### Trust / Evidence Receipt honesty (#47)
- **feat(engine): honest build applicability -- N/A is not a gap.** The Evidence Receipt
  showed "Build: not run" on EVERY build, dragging the headline to "Working, with gaps" even
  when tests and security genuinely passed. A sophisticated user read that and concluded
  nothing was validated. Root cause (systemic, every build, every customer): `build-results.json`
  had NO writer, so `facts.build` was permanently `not_run` and counted as a gap by
  `_compute_degraded`.
  - New `run.sh enforce_build_check()` -- the missing writer, a sibling to
    enforce_static_analysis/run_secure_scan. Detects the stack's build command (npm/go/cargo);
    if one exists it RUNS the build (verified/failed -- a real gap stays a gap); if the stack
    genuinely has no build step it records `applicable:false` (status `not_applicable`), an
    honest N/A that is NOT a gap.
  - ANTI-FAKE-GREEN (INVERTED, after 3 council rounds each caught a fake-green hole in a
    leaky allowlist): `not_run` (honest gap) is the SAFE CATCH-ALL; `not_applicable` (N/A)
    fires ONLY on a POSITIVE proof-of-no-build -- a package.json present with NO build-ish
    script and no build-tool devDep (the founder's CLI). ANY project without that positive
    signal -- a foreign build manifest (Make/Maven/Gradle/.NET/autotools/meson/bazel), a
    build-ish npm script, OR no package.json at all (Zig, bare C, anything unenumerated) --
    stays `not_run`. This fixes the whole CLASS: a forgotten stack fails in the HONEST
    direction (under-claim), never fake-green. Pinned by test-build-check-applicability.sh
    (23/23, incl. the exact stacks 3 council rounds found). A build that FAILED stays
    NOT VERIFIED (the mirror-image guard). Known bounded edge (documented, non-blocking): a
    polyglot repo with a no-build package.json co-present with an unlisted foreign manifest.
  - COST-SAFE: detection is always cheap; build EXECUTION runs AT MOST ONCE per build run
    (freshness marker), never every iteration. `LOKI_BUILD_CHECK=0` opts out.
  - Companion (autonomi-saas SPA): renders `not_applicable` as "N/A - no build step" (neutral
    tier), not the alarming "not run".
  - Tests: 4 new proof-generator cases, non-vacuous (the N/A case fails on old code); existing
    40 stay green (44/44). Writer proven by function-extraction on 3 real scratch repos.

## v7.118.0

### Build speed (measured before/after on a real SaaS build)
- **fix(council): tier-aware MIN_ITERATIONS floor -- simple builds converge at iteration 1,
  not a forced 3 (#122).** A small invoice app was FORCED through ~2 idle iterations (~15min)
  before the council could approve, a top cause of 28-minute timeouts. `_council_effective_min_iter()`
  resolves the floor from DETECTED_COMPLEXITY (explicit env override wins; simple->1; else 3).
  Accuracy-preserving: the floor only stops FORCING more iterations after done-is-claimed -- every
  gate (evidence, council, provenance, boot smoke, devil's advocate) still runs. MEASURED on a real
  build through the deployed stack: 28m52s+timed_out -> 8m25s+passed (3.4x), gates+council still ran,
  app 15/15 tests pass. test-council-convergence-floor.sh 24/24.

### Trust / Evidence Receipt honesty
- **fix(proof): report real quality gates + council from on-disk artifacts (#125).** A real build's
  proof recorded quality_gates:{0,0} and blank council reviewers EVEN THOUGH the gates ran+passed and
  the council voted 3-0 -- a receipt understatement reading as "no verification ran." The generator
  now reads `.loki/quality/*.pass` + test-results.json (gates) and expands the nested
  `council/votes/round-N.json` {verdict, votes:[...]} shape into per-reviewer rows. NOT a verification
  change; fixes the PROOF's reporting only. Regression tests fail-on-old/pass-on-new; proof-generator
  38/38, redaction 28/28 intact.

### Accuracy instruments (Rank 12 / Rank 4)
- **feat(bench): scored mergeability benchmark instrument (held-out grader, instrument-only).**
- **feat(heal): golden-master boundary-equivalence gate for healing (per-boundary stdout+exit
  characterization; blocks undocumented boundary changes after modernization).**
- **fix(test): boundary-equivalence gate test uses stdlib unittest (portable to CI without pytest).**

## v7.117.2

### Build speed + trust (measured; RED/GREEN gated)
- **fix(engine): skip the architecture-doc suite for simple-tier builds (F52 generator+gate).**
  A trivial CLI was generating a 9-file architecture suite (~270s of agentic `loki docs
  generate` burn). `auto_generate_docs_if_needed` and the doc-coverage gate now honor
  DETECTED_COMPLEXITY: simple -> README + USAGE only; standard/complex keep the full suite.
  MEASURED on a real build: docs 9 -> 3, ~450s -> 250s (~45% faster), verdict UNCHANGED
  (VERIFIED WITH GAPS both, zero accuracy cost). test-doc-scope-generator.sh 6/6; parity
  test still 12/12 (DOC_SCOPE prompt strings unchanged).
- **chore(hooks): pre-push identity guard.** Aborts a github.com push unless the repo identity
  is asklokesh <lokeshmure@live.com> (github.disney.com/murel002 exempt). Prevents the Disney
  identity leaking onto github.com. Skippable with PRE_PUSH_SKIP=1.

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
