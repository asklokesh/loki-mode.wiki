# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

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
  make high-severity unconfirmed assumptions block completion (human-in-the-loop);
  default mode records and surfaces without blocking autonomous runs. Opt out with
  `LOKI_ASSUMPTION_GATE=0`. Degrades cleanly when no provider CLI is present (no
  fabricated questions).

### Honesty: license claims corrected (source-available, not open source)

- Loki is BUSL-1.1 source-available, not "open source". Corrected false
  "open source"/"OSS"/"MIT" claims about Loki across the product UI
  (web-app), the marketing site, and docs to "source-available (BUSL-1.1)". True
  statements about other tools being open-source are unchanged. The repo-wide
  honesty regression guard now also covers web-app and website surfaces.

Reviewed by a unanimous completion council. Each stream was built in an isolated
worktree and verified independently (OIDC 17/17, spec-robustness 22/22, P0 gates
non-regressing, local-ci green).

## [7.46.0] - 2026-06-16

### Verification-credibility sweep (the trust layer is now honest and real)

This release makes Loki's verification layer match its claims. An internal audit
found gates that were advertised but hollow, unwired, or described inaccurately.
The fix: make every gate real or stop claiming it. The deterministic gate set is
now an honest 8.

- **Mock-integrity and test-mutation detectors are now wired as blocking gates.**
  `tests/detect-mock-problems.sh` and `tests/detect-test-mutations.sh` existed but
  were never invoked by the build loop. They now run every iteration: HIGH-severity
  findings block; Medium/Low are advisory and injected into the next iteration.
  Opt out with `LOKI_GATE_MOCK=0` / `LOKI_GATE_MUTATION=0`. Both detectors honor
  `LOKI_SCAN_DIR` so they scan the target project, not the Loki install.
- **Anti-sycophancy now acts, not just logs.** On a unanimous code-review PASS, a
  Devil's-Advocate reviewer is dispatched; a Critical/High finding blocks
  completion. Previously this path only wrote an audit note. Opt out with
  `LOKI_GATE_DEVILS_ADVOCATE=0`.
- **Test-coverage gate honesty.** The gate ran tests for pass/fail but never
  measured a coverage percentage, while docs claimed ">80% coverage". Docs and
  log labels now state pass/fail accurately; the `min_coverage` JSON field is
  retained as a target. Real coverage measurement is a planned follow-up.
- **Phantom gates removed.** "Input Guardrails" and "Output Guardrails" were
  listed among the gates but had no implementation. Removed. The canonical count
  is now 8: static analysis, test suite (pass/fail), blind 3-reviewer code review
  with severity blocking, anti-sycophancy Devil's Advocate, mock integrity, test
  mutation, documentation coverage, and Magic Modules debate. Backward-compat is a
  conditional healing-mode auditor, not one of the 8.
