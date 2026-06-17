# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.61.0] - 2026-06-17

### Verification-gate honesty + correctness (6 MEDIUM findings)

Lead theme: gates that silently pass when they should fail (the on-brand-critical class).
- **Coverage gate fails loudly on parse drift** (.github/workflows/coverage.yml):
  an unparseable coverage line printed a warning and exit 0, silently disabling
  the 70% threshold. Now exit 1 (::error::).
- **License audit checks the PINNED version, not @latest** (scripts/license-audit.sh):
  the audit queried the bare (latest) package license and used the pinned range
  only as a fallback, so it could pass a non-permissive version that actually
  ships. The pinned/resolved range is now queried first.
- **Benchmark patch-validation is no longer a no-op** (benchmarks/run-benchmarks.sh):
  `has_changes = "+" in patch or "-" in patch` was always true (every diff has
  +++/--- headers), so the empty-patch QA gate could never fire. Now counts real
  change lines only.
- **Memory retrieval correctness** (memory/retrieval.py, token_economics.py):
  detect_task_type crashed on a present-but-None goal/action/phase; skills step
  joins crashed on null/non-str steps; and a token budget threw away task-aware
  ranking (optimize_context re-ranked on raw score, ignoring the computed
  weighted score). All fixed; weighted-score order now preserved under budget.
- **emit.sh now writes events.jsonl** (events/emit.sh): events emitted via the
  shell helper landed only in the pending dir and were invisible to the
  dashboard (which reads .loki/events.jsonl). Now appends the flat-schema record
  the dashboard consumes.
- **get_logs lines param bounded** (dashboard/server.py): a negative/zero lines
  value inverted the tail contract; now Query(ge=1, le=10000) -> clean 422.

Each fix ships with a non-vacuous regression test. Full pytest gate: 1176 passed.

## [7.60.0] - 2026-06-17

### Security hardening: 5 HIGH findings from the adversarial sweep

- **Policy enforcement now fails CLOSED on a malformed policy file**
  (src/policies/check.js, engine.js): a corrupt .loki/policies.json previously
  caused check.js to return ALLOW with a misleading "No policies configured"
  reason, silently disabling all policy enforcement. A present-but-unparseable
  policy file now denies (exit 1). A genuinely absent policy file still allows.
- **Tenant lifecycle ops are global-admin-only** (dashboard/api_v2.py):
  create_tenant required only the control scope and skipped tenant enforcement,
  so a tenant-scoped (non-admin) token could create arbitrary tenants outside
  any isolation boundary. create/update/delete tenant now require global admin.
- **Authorization/Cookie headers are now redacted** (autonomy/lib/proof_redact.py):
  a negative lookahead + Bearer-only rule meant `Authorization: Basic ...`,
  lowercase auth headers, and `Cookie:`/`Set-Cookie:` leaked their credentials
  in proofs and crash reports. A header-line rule now redacts the value (scheme
  word preserved) without over-redacting normal lines.
- **Dockerfile.sandbox dead-image fixed** (Dockerfile.sandbox): the runtime
  stage never put the claude binary on PATH (loki start died "No AI provider CLI
  found"), the claude install was unvalidated, and loki-ts/data/ was missing
  (stale fallback pricing). All three fixed and verified with a real build +
  `claude --version` in-container.
- **cmd_magic python-literal injection closed** (autonomy/loki): magic
  generate/update interpolated raw --description/--tags/--name into a python -c
  body; now passed via environment variables (the established LOKI_MEM_QUERY
  pattern) plus --name validation. cmd_memory export filename hardened too.

Each fix ships with a non-vacuous regression test. Full pytest gate: 1172 passed.

## [7.59.2] - 2026-06-17

### Fix: release gate broken by test-isolation pollution (v7.59.0/.1 stranded)

- tests/dashboard/test_control_app_auth.py (added in v7.59.0) called
  importlib.reload(dashboard.auth), which rebinds auth.get_current_token to a
  new function object. FastAPI dependency_overrides are keyed by callable
  identity, so after the reload all 20 tenant-isolation tests overrode a stale
  callable and hit real auth (401) instead of the tenant check (403), failing
  the full-suite Release gate (v7.59.0 and v7.59.1 tags stranded; npm stuck at
  7.58.1). Fixed by running the enterprise-auth assertions in subprocesses so
  the parent interpreter never reloads dashboard modules. Full pytest tree now
  1167 passed, 0 failed (verified locally, the exact release-gate command).

## [7.59.1] - 2026-06-17

### Fix: v7.59.0 release gate broke on numpy-less CI env

- tests/test_embeddings_edge_cases.py hard-imported numpy, which the Release
  gate's Python env does not install, so pytest collection errored and failed
  the whole release (v7.59.0 published to npm at 7.58.1, the Release workflow
  went red). Guarded the import with a clean pytest skip when numpy is absent,
  matching the optional-dep treatment of the embeddings module itself.

## [7.59.0] - 2026-06-17

### Reliability hardening wave (20-agent fleet: bug-hunt + fixes across all subsystems)

Real bugs found and fixed, each with a non-vacuous regression test:
- Bun code-review reviewer dispatch defaulted to an always-PASS stub (verification
  theater); now dispatches the real reviewer with honest unavailable handling
  (loki-ts/src/runner/quality_gates.ts).
- Completion-council devil's-advocate veto was a silent no-op for councils of size
  3+ (the decrement never dropped below the 2/3 threshold); now forces CONTINUE
  on a non-confirming DA (autonomy/completion-council.sh).
- Memory engine crashed on partial disk state (KeyError on missing index
  'topics', ValueError on a non-ISO episode timestamp); both hardened (memory/engine.py).
- MCP server telemetry stack leak + IndexError on malformed co-changes data fixed
  (mcp/server.py).
- Event-bus import dropped run.sh event payloads via a schema mismatch (events/bus.py).
- Provider invoke crashed under set -u on stock macOS bash 3.2 when an optional
  flag array was empty (providers/claude.sh, cline.sh, codex.sh).
- Dashboard UI: keydown-listener leak on re-render + spec textarea lost focus/caret
  every 3s poll (broke multi-line browser PRD input) (dashboard-ui/components).
- loki status rendered blank counts on an empty-but-valid state file (autonomy/loki).
- Migration hook block_and_rollback used a blanket git checkout that could nuke
  unrelated uncommitted edits; now snapshot-scoped (autonomy/hooks/migration-hooks.sh).
- Standalone dashboard control app exposed unauthenticated state-mutating endpoints;
  now require_scope-gated (dashboard/control.py).
- Memory embeddings crashed on a 1-D corpus vector; hardened (memory/embeddings.py).

New features: App Runner now detects Next.js standalone + reverse-proxy URLs and
Spring Boot multi-port stacks (autonomy/app-runner.sh, dashboard/server.py); PID
liveness uses process start-time identity to avoid PID-reuse false positives
(dashboard/server.py); run-start cost estimate + budget-cap disclosure on the
non-TTY path (autonomy/run.sh). Docs accuracy + license-honesty corrections.

## [7.58.1] - 2026-06-17

### Fix: doctor bash-route crash off a TTY (Bun Parity green)

- The v7.58.0 doctor progress helpers (doctor_probe_note / doctor_probe_clear)
  ended in `[ -t 2 ]`, which returns 1 when stderr is not a TTY. Under
  `set -euo pipefail` that non-zero return aborted the entire bash `loki doctor`
  before the Summary line, on CI / headless / non-TTY runs only (it was masked
  on an interactive Mac TTY). The GitHub Bun Parity workflow caught it. Fixed by
  returning 0 from both helpers. TTY progress feedback is unchanged.

## [7.58.0] - 2026-06-17

### Reliability + data-durability + repo hygiene wave (12 fixes)

This release is a quality/reliability pass: dashboard concurrency hardening,
memory data-integrity fixes, durable SWE-bench instance persistence, doctor UX,
healing-hook safety, and test-suite hygiene (no more leaked branches/temp dirs).
No user-facing behavior changes; everything is additive or a bug fix.

#### Memory data integrity
- **Consolidation merge no longer drops entries** (`memory/consolidation.py`):
