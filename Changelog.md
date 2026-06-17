# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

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
  "approval required" result (exit 2) previously logged and proceeded. It now
  honors an approval wait on `.loki/signals/POLICY_APPROVED|POLICY_REJECTED`
  (same mechanism as staged autonomy) when `LOKI_STAGED_AUTONOMY=true` or
  `LOKI_POLICY_APPROVAL_ENFORCE=1`. With neither knob set, behavior is unchanged
  (advisory log + proceed).

Gates: local-ci 78/78, full pytest + bun test + bash/Bun parity matrix green,
3-reviewer council unanimous APPROVE (2 Opus adversarial + 1 Sonnet).

## [7.50.0] - 2026-06-16

### Spec-robustness, enterprise depth, and verification breadth (10-stream batch)

All default-on or zero-config-intelligent; opt-out knobs only. Each stream built
in an isolated worktree, council-reviewed.

- **Acceptance oracle triangulation (P2-3).** The checklist now cross-checks the
  spec against actual codebase reality (e.g. spec says Postgres, repo wired to
  Mongo) and surfaces the conflict as evidence to the council instead of silently
  letting the spec win. Opt out: `LOKI_CHECKLIST_ORACLE=0`.
- **Spec-structure validation (P2-5).** A malformed, unparseable, or
  missing-referenced-file spec is now flagged early with an actionable message in
  `.loki/prd-observations.md`.
- **Spec-drift is now blocking (P2-6).** When a spec is locked (`loki spec lock`),
  real drift emits High and blocks `loki verify` instead of a soft concern.
- **Contradiction detection (P2-4).** Spec contradictions (internal, and spec vs
  the repo's declared dependencies) are tagged as a distinct class that cannot be
  assumed away and must be resolved (never auto-acknowledged).
- **Spec-independent invariant detector (P1-4).** New detector flags secrets in
  source and PII in logs regardless of what the spec says. Available now.
- **Stronger secret scanning (P3-4).** `loki verify` secret scan hardened with a
  documented high-confidence pattern set (AWS, private keys, GitHub/Slack/cloud
  tokens) that blocks, with low false positives (placeholders and env refs
  ignored). Also fixed a latent bug where PEM private-key blocks were never caught.
- **Static-analysis language coverage (P1-6).** Auto-detected C/C++ (cppcheck),
  Kotlin (ktlint/detekt), and Java (checkstyle) static analysis, with honest
  pass-through when the tool is absent. No new flags.
- **Approval workflows (P3-3).** The policy-engine approval gate is now a tested,
  usable pause-and-await gate; zero-config runs have no gate (engages only when a
  policy file declares one).
- **Org-level cost governance (P3-8).** Org/tenant spend rollup + ceiling on top
  of per-run budgets, auto-detecting org context; per-run behavior unchanged when
  no org ceiling is configured.
- **Unified audit trail (P3-9).** A cross-link + unified-verify capability for the
  dashboard (Python) and agent (JS) audit chains now exists and is tested: it can
  link the two chains and verify them together. Tamper-evidence here is SHA-chain
  integrity (detects truncation or in-place edits of a chain), not HMAC signing.
  The capability is not yet wired into a runtime auto-call path, and the
  append-only witness is off by default; wiring it into the live verify flow is a
  follow-up.
- **SIEM on-ramps (P3-10).** CEF and Splunk HEC export for security/audit events
  plus Datadog/Honeycomb OTEL templates; no egress unless an endpoint is set.
- **Bun parity-gap commands (P4-6).** `loki status` now renders the budget/context
  gauges identically on the Bun route; parity test extended.

## [7.49.0] - 2026-06-16

### Verification depth + enterprise isolation + parity guard

- **Evidence-gate loopholes tightened (P1-1).** A project with no test runner no
  longer counts as affirmative "done" evidence; it is recorded inconclusive and
  routed to the completion council's explicit vote instead of a silent pass.
  Every evidence-gate decision is now persisted to
  `.loki/council/evidence-gate-details.json` for audit. Opt out:
  `LOKI_EVIDENCE_NO_TESTS_AFFIRMATIVE=1`.
- **Tenant isolation enforced (P3-7).** API-level cross-tenant access is now
  blocked: project, run, and task endpoints are scoped to the caller's tenant
  (derived from the trusted token, never a client header); a global admin may
  still cross tenants. Closes a real cross-tenant read/write/delete gap.
- **LSP diagnostics verification gate (P1-5).** A new opt-in
  `LOKI_GATE_LSP_DIAGNOSTICS` gate on the Bun route blocks on language-server
  errors in changed files (pass-through when no LSP server is available; a
  diagnostics writer is a tracked follow-up).
- **Automated bash/Bun parity test (P4-2).** A new local-ci check asserts the
  load-bearing runtime invariants stay identical across routes (autonomy-override
  text, phase keys, effort-per-tier, model fallback, gate toggle set), so route
  drift fails the gate instead of shipping silently.
