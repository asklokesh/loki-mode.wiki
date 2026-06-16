# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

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

Each stream built in an isolated worktree, council-reviewed, local-ci green.

## [7.48.0] - 2026-06-16

### Fix: shellcheck SC2120 on spec-interrogation.sh (v7.47.0 workflow red)

- The v7.47.0 spec-interrogation module tripped SC2120 (optional-arg warning) on
  the GH shellcheck runner (a stricter shellcheck version than the local one).
  Added a targeted `# shellcheck disable=SC2120` with rationale (the `[path]`
  argument is optional by design). Tests workflow is green again.

### Enterprise: telemetry is now opt-in (P3-2)

- Telemetry and diagnostics no longer egress by default. Nothing is collected or
  sent unless explicitly enabled (`LOKI_TELEMETRY=on` or `loki telemetry on`).
  A default install, including air-gapped / GDPR / FedRAMP environments, sends us
  nothing. All prior opt-out flags still work and always win. Documented the exact
  (PII-free) data inventory in docs/PRIVACY.md.

### Verification depth: semantic test-authenticity detector (P1-3)

- New `tests/detect-semantic-test-problems.sh` catches fake tests that the
  existing mock/mutation detectors miss: assertions that echo a literal through a
  variable, assertions on a mock's own return value, and net-deleted assertions
  across commits. Conservative by design (never flags a genuine computed
  assertion like `expect(add(2,2)).toBe(4)`). Available now; wiring it as a
  blocking gate is a tracked follow-up.

### Verification depth: real coverage measurement + run manifest (P0-1 Fix A, P3-5)

- The test gate can now actually MEASURE coverage per language (vitest, jest,
  pytest-cov, go, cargo-llvm-cov) and records it honestly in
  `.loki/quality/coverage.json`. Measurement is opt-in (it re-runs the suite
  instrumented, so it is off by default to keep autonomous iterations fast): set
  `LOKI_COVERAGE_GATE=1` to measure-and-record (warn if below `LOKI_MIN_COVERAGE`,
  default 80), or `LOKI_ENFORCE_COVERAGE=1` to also block a below-threshold-and-
  measurable result. When no coverage tool is present the gate passes through and
  records "not measured" (never fabricates a number).
- Every run now emits `.loki/loki-run.json`, a bill-of-materials (spec path+hash,
  model tier used, provider, loki + tool versions, evidence hashes, git SHAs,
  outcome) so a run is auditable and reproducible. Best-effort, never aborts a run.

Each stream built in an isolated worktree, council-reviewed, local-ci green.

## [7.47.0] - 2026-06-16

### Security: OIDC RBAC bypass fixed (P3-1)

- **Every SSO/OIDC user previously became admin.** `validate_oidc_token` hardcoded
  `"scopes": ["*"]` for all OIDC-authenticated users, defeating the entire RBAC
  system. Now OIDC role/group claims are mapped to the existing roles
  (admin/operator/viewer/auditor) with the scope hierarchy. When no recognized
  role claim is present, the user defaults to least-privilege `viewer`, never
  admin. Recognized claim sources: a configurable `LOKI_OIDC_ROLES_CLAIM`
  (supports dotted paths), `roles`, `groups`, Keycloak `realm_access.roles`, and
  Cognito `cognito:groups`. Default role configurable via `LOKI_OIDC_DEFAULT_ROLE`
  (defaults to viewer). API-token auth is unchanged.

### Spec-robustness: interrogation gate + assumption ledger (P2-1, P2-2)

- **Loki now interrogates the spec before building and records its assumptions.**
  A Devil's-Advocate spec interrogation (built on `loki grill`) now runs by
  default in the DISCOVERY phase before the first iteration, classifying findings
  as ambiguous / contradictory / underspecified / missing. Opt out with
  `LOKI_SPEC_GRILL=0`.
- **Assumptions are a first-class, tracked artifact.** Spec gaps Loki fills become
  recorded entries under `.loki/assumptions/` (the gap, the assumption, why,
  severity, what it affects). A new `council_assumption_ledger_gate` surfaces them
  in the proof-of-done so "done" means "done, plus here are the places your spec
  was ambiguous and what I assumed." Set `LOKI_ASSUMPTIONS_REQUIRE_CONFIRM=1` to
