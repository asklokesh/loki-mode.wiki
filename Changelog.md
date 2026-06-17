# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.57.0] - 2026-06-17

### App Runner shows running apps + URLs, intelligent tasks, default-on advisory gates

- **App Runner now detects externally-launched apps (compose stacks) and shows
  the service URL** (`dashboard/server.py`, `dashboard/static/index.html` via
  `dashboard-ui/`): previously the panel showed "Not Started / No app yet" even
  when a full docker-compose stack was running (e.g. web on :3000 + api on :8000),
  because the app-runner only recorded state for apps IT launched. The dashboard
  now discovers a running compose stack for the active project (bounded, fail-open
  docker probes; ~2.5s cache; offloaded off the event loop), identifies the
  primary web service, and surfaces a clickable URL + a live-preview iframe with
  honest status (running/starting). Never fabricates a URL for a non-running
  container. `autonomy/app-runner.sh` also persists url/primary_service/runtime
  port for its own compose launches so both paths look consistent.
- **App Runner UI polish**: one panel instead of three redundant headings, fixed
  the right-edge content clipping, friendlier empty states, clearer "Agents
  running / Tasks queued" labels, sidebar name tooltips.
- **Intelligent task enrichment** (`autonomy/run.sh`, `autonomy/lib/prd-enrich.sh`):
  PRD-derived tasks no longer show placeholder junk (description == title,
  "...so that the product delivers its core value" boilerplate). A deterministic
  fix routes the real spec section body into the description, and an LLM
  post-pass synthesizes a real description, acceptance criteria, and user story
  grounded in the spec. Degrades gracefully to the deterministic output when the
  provider is unavailable; never blocks queue population, never fabricates.
- **Default-on advisory verification gates**: LSP diagnostics, semantic
  test-authenticity, and invariant/property gates now run by DEFAULT (advisory
  surfacing into the next iteration's prompt), extending the mock/mutation
  precedent, on both routes. Blocking is opt-in via `*_BLOCK` flags. A clean run
  never newly blocks (deny-filtered); coverage measurement stays opt-in.
- **Honesty fixes**: removed the CodeQL claim from the static-analysis gate docs
  (we run ESLint/Pylint/type-checkers, not CodeQL); corrected the Codex CLI flag
  in README (`--sandbox workspace-write`, the deprecated `--full-auto` replacement).

Gates: local-ci 83/83, bash/Bun parity 6/6, 97 Bun gate tests + full pytest
green, 3-reviewer council unanimous APPROVE (after rounds that correctly caught a
built-vs-source divergence and stale docs, both fixed).

## [7.56.0] - 2026-06-17

### Reachable audit helpers + invariant-findings prompt surfacing

- **Audit/compliance CLI commands** (`autonomy/loki`): the manifest tamper-evidence
  helpers (v7.55 linkManifest/verifyManifestLink) and the compliance snapshot
  scheduler (v7.54 maybeGenerateSnapshot) shipped as tested-but-not-invoked.
  They are now reachable on demand: `loki audit link-manifest [dir]` hashes the
  run manifest into the audit chain, `loki audit verify-manifest [dir]` checks it
  (detects tamper), and `loki compliance snapshot [dir] [--force]` generates a
  compliance snapshot (respecting the default-disabled interval unless --force).
  All are explicit on-demand commands (never gate or slow a run); honest no-op
  when the manifest is absent.
- **Invariant-findings surfaced into the prompt** (`loki-ts/src/runner/build_prompt.ts`):
  the invariant gate wrote `.loki/quality/invariant-findings.txt` but nothing read
  it into the next-iteration prompt (the actionable per-finding text was not
  surfaced). build_prompt.ts now reads and injects it, mirroring the semantic-
  findings consumer. Closes the writer-with-no-reader on the prompt side.

Gates: local-ci 83/83, bun tests + parity green, 2-reviewer council APPROVE (both
verified the CLI commands work empirically and the prompt injection reaches the
rendered prompt).

## [7.55.0] - 2026-06-16

### Verification depth: invariant gate + anti-sycophancy parity + manifest tamper-evidence

- **Invariant/property gate wired on both routes**: `tests/detect-invariant-violations.sh`
  (property/metamorphic checks: idempotency, round-trip, no-secrets-in-output)
  existed but was never invoked (inert). It is now an opt-in gate via
  `LOKI_GATE_INVARIANTS` (default off), wired on the bash route
  (`autonomy/run.sh` enforce_invariant_integrity) and the Bun route
  (`loki-ts/src/runner/quality_gates.ts` runInvariants) with byte-identical
  semantics: CRITICAL/HIGH (detector exit 1 under --strict) blocks; clean,
  timeout, absent, or any other result never fires (deny-filtered); default-off
  means the detector is not invoked.
- **Bun devil's-advocate auto-wired (anti-sycophancy parity)**: the Bun council
  had a built-but-uncalled devil's-advocate voter, so a Bun-route completion
  council lacked the anti-sycophancy re-review the bash council performs. It now
  fires automatically on a unanimous APPROVE (mirroring the bash trigger), as a
  blind review (not shown the base voters' verdicts), and folds in conservatively
  (only a clean APPROVE upholds; REJECT/CANNOT_VALIDATE flips to CONTINUE). If the
  LLM dispatch fails it falls back to the deterministic file-scan check, so it
  never hangs and never silently drops scrutiny.
- **Run-manifest tamper-evidence (additive)** (`src/audit`): `linkManifest` /
  `verifyManifestLink` hash the run manifest (`loki-run.json`) and record it into
  the unified audit chain so the build bill-of-materials becomes tamper-evident
  and verifiable against the evidence chain. Honest no-op when the manifest is
  absent; verification fails if the manifest is tampered after recording. Ships
  as a tested API; not yet auto-invoked (documented).

Gates: local-ci 83/83, bash/Bun parity 6/6 (LOKI_GATE_INVARIANTS now a genuine
shared toggle, no allow-list exception), 595 Bun tests + 75 audit tests + full
pytest green, 3-reviewer council unanimous APPROVE.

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
