# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.54.0] - 2026-06-16

### Tech-debt elimination + provider honesty + regression hardening

- **Dead-stub removal (P4-3)** (`loki-ts/src/runner/autonomous.ts`): the Bun
  runner carried logStub/noopCouncil/stubProvider fallbacks for modules that all
  exist and conform. These were unreachable dead code that silently degraded to
  wrong results if ever hit. Replaced with a fail-fast `requireModule()` (a
  missing load-bearing module now errors loudly at resolution time instead of
  producing a wrong build), while genuine runtime-error fallbacks are preserved.
- **Antigravity de-listed (P4-5)**: "Antigravity CLI" was advertised across docs
  as an upcoming Loki provider but had zero implementation, and was misattributed
  to Anthropic (it is Google's product). Removed from all provider tables/lists
  (README, SKILL, CLAUDE, wiki, docs/INSTALLATION). Honest competitor references
  in docs/COMPARISON.md are retained.
- **Bun semantic-findings consumer wired** (`loki-ts/src/runner/build_prompt.ts`):
  the Bun semantic-test gate persisted `.loki/quality/semantic-findings.txt` but
  nothing on the Bun route read it (a writer-with-no-reader). build_prompt.ts now
  reads and injects those severity-tagged findings into the next-iteration prompt,
  independent of gate-failures.txt, byte-parity with the bash route. Absent/empty
  injects nothing.
- **Policy-context quoting fix** (`autonomy/run.sh` check_policy): `${2:-{}}`
  brace-eating expansion turned a non-empty JSON context into invalid JSON
  (`{"a":1}}`), so the policy engine received garbage and returned DENY every
  iteration when a `.loki/policies.json`/`.yaml` existed (and made the P3-3
  approval-wait unreachable on the live path). Fixed to a split default yielding
  valid `{}`; non-empty contexts now pass through unchanged. Users with no policy
  file are unaffected.
- **Compliance snapshot scheduler (P3-11, optional)** (`src/audit/compliance-scheduler.js`):
  a default-disabled helper that periodically persists a compliance snapshot from
  the real audit chain (honest empty-state, never a fabricated verdict). Ships as
  a tested helper; not yet auto-invoked (documented).
- **Regression hardening**: added guards for the v7.51-v7.54 features, notably
  `tests/test-no-deprecated-codex-flag.sh` (fails if any live `codex exec
  --full-auto` is reintroduced), plus coverage-artifact, evidence-gate-consumer,
  approval-phase-gate, and semantic-gate-bash-route regression tests.

Gates: local-ci 83/83, full pytest + bun test (1009 Bun tests) + bash/Bun parity
green, 3-reviewer council unanimous APPROVE (after a round that correctly caught a
self-contradicting code comment, now fixed).

## [7.53.0] - 2026-06-16

### Verification depth + enterprise compliance surface (P1-2, P1-3, P3-6, P3-11)

- **Held-out checklist for small specs (P1-2)** (`autonomy/prd-checklist.sh`):
  small checklists (2 <= N < 4) previously reserved ZERO held-out items, leaving
  the entire checklist gameable. They now reserve exactly 1 held-out item via the
  same deterministic sha256 ranking used for larger sets. N=1 stays a no-op
  (cannot hold out from a single-item checklist); N>=4 is unchanged. Idempotent.
- **Semantic test-authenticity gate wired on both routes (P1-3)**: the semantic
  detector (`tests/detect-semantic-test-problems.sh`, which catches fake tests
  that regex detectors miss) is now an opt-in quality gate via
  `LOKI_GATE_SEMANTIC_TESTS` (default off). Wired on the bash route
  (`autonomy/run.sh`) and mirrored on the Bun route
  (`loki-ts/src/runner/quality_gates.ts`) with byte-identical blocking semantics:
  blocks only on CRITICAL/HIGH findings; clean/absent/timeout/malformed never
  fires (deny-filtered); default-off means the detector is not invoked (zero
  cost, cannot deadlock the loop). Documented as the opt-in 9th gate in
  `skills/quality-gates.md`.
- **Sandbox default kept opt-in, honestly documented (P3-6)**: sandbox mode is
  Docker-backed and hard-errors without Docker, so defaulting it on would break
  non-Docker users. It stays opt-in (`LOKI_SANDBOX_MODE=true`); the
  `loki start` CLI help now accurately states "default: off; requires Docker"
  instead of an ambiguous description.
- **Continuous compliance surface (P3-11)**: new `GET /api/compliance` dashboard
  endpoint returns the live SOC2/ISO27001/GDPR compliance report generated from
  the real audit chain (via `src/audit/index.js getReport` + a CLI shim),
  including the real `verifyChain()` tamper-evidence verdict. Auth/tenant-scoped
  (`require_scope("audit")`); returns an honest empty report (never a fabricated
  "compliant" verdict) when no audit data exists, and degrades to
  `available:false` if the audit engine is unavailable.

Gates: local-ci 78/78, full pytest + bun test (78/78) + bash/Bun parity (11
shared toggles, 0 fail) green, held-out evals 34/34, 3-reviewer council
unanimous APPROVE.

## [7.52.0] - 2026-06-16

### Codex CLI compatibility: --full-auto deprecation swept repo-wide + budget quoting hardening

- **Codex `--full-auto` -> `--sandbox workspace-write` (repo-wide)**: Codex CLI
  v0.125+ deprecated `--full-auto` (removed from `codex exec --help`, emits a
  deprecation warning; will hard-error in a future release). Every live
  `codex exec --full-auto` invocation across the codebase is now
  `codex exec --sandbox workspace-write` (the documented replacement;
  `codex exec` is non-interactive by default so the loop stays autonomous).
  `--skip-git-repo-check` is preserved where it already applied. Swept across
  both routes and all helpers: `autonomy/run.sh`, `autonomy/loki`,
  `providers/codex.sh`, `loki-ts/src/runner/providers.ts`,
  `autonomy/completion-council.sh`, `autonomy/grill.sh`, `magic/core/debate.py`,
  `magic/core/generator.py`, `autonomy/lib/wiki_llm.py`, plus all user-facing
  docs. The tier path and Bun route (which previously used the broader
  `danger-full-access`) now converge on `workspace-write`, matching what
  `--full-auto` always expanded to. Verified empirically against codex 0.132.0
  (new flag: no deprecation warning, runs at approval: never; old flag: warns).
- **Budget-file quoting footgun fixed** (`autonomy/lib/claude-flags.sh`): the
  remaining-budget computation interpolated a file path into a `python3 -c`
  program, so a path containing a quote raised a SyntaxError. The path and
  numeric values now pass via `os.environ` (single-quoted program), matching the
  established `run.sh` convention. Behavior-preserving; closes the injection
  footgun.

Gates: local-ci 78/78, full pytest + bun test + bash/Bun parity green,
3-reviewer council unanimous APPROVE (2 Opus adversarial + 1 Sonnet) after a
first round that correctly rejected on a test-assertion regression (now fixed).

## [7.51.0] - 2026-06-16

### Tech-debt closure: four inert/half-wired features made real (both routes)

This release removes scaffolding that read like a feature but did nothing,
honoring the no-tech-debt mandate. Each activation is advisory-first and
deny-filters clean results, so an activated gate can never false-fire and
deadlock the autonomous loop. Defaults are unchanged for existing users.

- **Coverage artifact honesty** (`autonomy/run.sh`): at the default (measurement
  off) the coverage block was skipped entirely, so no `coverage.json` was ever
  written -- a missing-artifact gap in the reproducibility manifest. The gate now
  writes `coverage.json` with `measured:false` even when measurement is off, with
  zero added runtime (no instrumented re-run) and no blocking. Measurement stays
  opt-in (`LOKI_COVERAGE_GATE=1`); default-on would double every test run.
- **LSP-diagnostics gate made real on both routes**: the gate read
  `.loki/quality/lsp-diagnostics.json` but nothing wrote it (inert). A
  route-neutral writer (`mcp/lsp_proxy.py --write-diagnostics`) is now invoked
  identically from the Bun gate (`loki-ts/src/runner/quality_gates.ts`) and the
  bash gate (`autonomy/run.sh`), with byte-identical blocking semantics: single
  knob `LOKI_GATE_LSP_DIAGNOSTICS` (default off); `count_errors > 0` blocks only
  when enabled; absent/malformed/clean never fires; no language server present ->
  writes nothing (never fabricates a clean verdict). `LOKI_GATE_LSP_WRITER=0`
  lets a caller supply a pre-built artifact. The bash/Bun parity test now
  validates these as genuinely shared toggles (prior bun-only carve-out removed).
- **Evidence-gate-details consumer** (`autonomy/run.sh`, closes P1-1): the
  completion council wrote `.loki/council/evidence-gate-details.json` but run.sh
  had no consumer. run.sh now surfaces the details advisory (WARN on block, INFO
  otherwise) without introducing a new block; the wrapper preserves the gate's
  exact return code, so completion detection is unchanged. Absent/malformed file
  degrades silently.
- **Approval phase-gate enforcement** (`autonomy/run.sh`): a policy
