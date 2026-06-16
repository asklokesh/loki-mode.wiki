# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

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
- **Severity-blocking documented accurately.** Code-review blocks on Critical/High
  only; Medium/Low are advisory. Docs and the dashboard-served gate list now match
  the code (previously several surfaces said Medium blocks).
- **Bun-route parity** for the new gates and the Devil's-Advocate toggle in
  `loki-ts/src/runner/quality_gates.ts`.
- **Regression guards** added (`tests/test-p0-verification-sweep.sh`,
  `tests/test-p0-gate-behavior.sh`, wired into local-ci) so gate-count and
  severity-blocking claims cannot silently drift again.

Reviewed by a 3-of-3 unanimous completion council. No runtime behavior changes
beyond the gates now actually blocking on the conditions documented.

## [7.45.1] - 2026-06-15

### Fixed
- Project registry concurrent-write race: `dashboard/registry.py` `_save_registry`
  now writes atomically (temp file in the registry dir + `os.replace`) so a reader
  never sees a torn file, and the leaf mutators (register_project,
  unregister_project, update_last_accessed, mark_project_stopped) take a
  best-effort advisory file lock (graceful fallback when fcntl is unavailable).
  Matters most now that multi-repo `loki docker` makes concurrent registration the
  common path.

### Changed
- DOCKER_README.md documents that the dashboard Stop for a `loki docker` project is
  honored at the next iteration boundary (writes `.loki/STOP`, the runner polls
  it), so Stop is reliable but not instant for containerized builds;
  `docker stop loki-<hash>` stops immediately.

### Notes
- The published v7.45.0 image was validated end-to-end: `loki docker start`
  against the published `asklokesh/loki-mode:7.45.0` built a working app and
  committed as the correct GitHub identity (asklokesh), confirming the v7.45.0
  Docker fixes work in the real artifact.

## [7.45.0] - 2026-06-15

Docker is now a first-class way to run Loki. The published image could not run a
single build (it shipped the runtime but no AI provider CLI), so this release
makes the image buildable, adds a zero-friction `loki docker` host wrapper, and a
docker compose .env workflow, plus a security fix for a tracked empty .env.

### Fixed
- Docker image could not run builds. The published `asklokesh/loki-mode` image
  shipped the Loki runtime (bun/node/python) but NO AI provider CLI, so
  `docker run ... start` died at the first provider call with "No AI provider CLI
  found; cannot prompt to install in a non-interactive shell." The Dockerfile now
  installs `@anthropic-ai/claude-code` (the Tier-1 default provider). Verified:
  `claude --version` (2.1.177) runs in the image and a `claude -p` call succeeds
  with valid auth.
- Security: a tracked empty `.env` defeated gitignore. An empty `.env` had been
  committed since v6.36.2, so `.gitignore` could not protect a user's real `.env`.
  Untracked it (`git rm --cached .env`) and added `.env`, `.env.*`, and
  `.loki-oauth-credentials.json` to `.gitignore` (with `!.env.example` kept
  tracked).
- Docker resume refused to restart in the same folder. Inside a `--rm`
  container the orchestrator is always PID 1, so a prior run recorded
  `loki.pid=1`. On the next `loki docker start` in that folder the stale-PID
  lock check ran `kill -0 1`, which always succeeds (PID 1 is the live init
  process), so the lock falsely read "another loki instance is running" and
  refused to resume. Fixed: a recorded pid of 1 from a prior container is now
  treated as stale unless it is the live container's own pid (`$$` == 1), so
  re-running `loki docker start` in the same folder resumes correctly with full
  memory and session continuity.

### Added
- `loki docker <any-loki-command>` zero-friction host wrapper. Runs loki inside
