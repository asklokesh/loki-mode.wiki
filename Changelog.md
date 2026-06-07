# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.19.0] - 2026-06-07

### Added
- Failure-memory loop (default-on, opt out with `LOKI_FAILURE_MEMORY=0`). Loki
  now learns from its own failures within a run so it stops repeating the same
  mistake. When an iteration fails, the scrubbed crash record (or, when
  telemetry is off, a synthesized record from non-sensitive fields only) is
  mapped to an `ErrorEntry` on that iteration's episode. The next iteration's
  prompt then carries a "PAST FAILURES TO AVOID:" block built from the most
  recent failure lessons (sorted by true wall-clock timestamp, capped at 3), so
  the agent sees what it just got wrong. Local, zero new setup, zero network.
  Builds on the v7.18.2 crash capture; reuses the existing memory schemas,
  storage, and retrieval. No new scrubbing: every injected value comes from the
  already-whitelisted crash record or non-sensitive fallback fields, so
  docs/PRIVACY.md is preserved.

### NOT tested in this release (honest disclosure)
- No live multi-iteration autonomous run validating that the injected lesson
  measurably changes the next iteration's behavior; verification is via the
  module-level loop (crash -> ErrorEntry -> recency read -> injected block) and
  integration tests, not an end-to-end build.
- Lesson usefulness is heuristic. `ErrorEntry.resolution` is not auto-derived,
  so a lesson states what failed, not a proven fix.
- The cross-run `retrieve_anti_patterns` secondary rarely matches on local
  setups (documented); the within-run loop is closed by the recency read, not
  that secondary.
- Crash-file-to-episode matching uses the most recent crash file; not tested
  under many rapid same-iteration crashes.
- The Bun route build_prompt is an intentional stub; this is a bash-route
  feature with prompt parity preserved (no Bun change).

## [7.18.3] - 2026-06-06

### Changed
- First-run experience: `loki` with no arguments now leads with a "New here?"
  getting-started block (loki doctor, loki quick, loki demo, loki start) so a
  new user has an obvious next step instead of a wall of 30+ commands. Reduces
  time-to-first-value. Help text only, no behavior change.

### Fixed
- Honest `loki demo` description. The command help and the no-arg command list
  previously called demo a "~60s simulated session," but `loki demo` runs a
  real end-to-end build of a sample todo app. All three descriptions now say
  "Build a sample todo app end to end (real run)" so the copy matches behavior.
- The crash-report channel (`loki crash submit` prefilled GitHub issue URL, and
  the references in docs/PRIVACY.md) now resolves: GitHub issues were
  re-enabled on the repository, so the v7.18.2 crash-report promise works.

## [7.18.2] - 2026-06-06

### Added
- Crash reporting Phase 0 (local-only, zero network egress). On an uncaught
  exception, unhandled rejection, nonzero iteration exit, provider-spawn
  exhaustion, rate-limit failover exhaustion, or repeated quality-gate failure,
  Loki Mode writes a scrubbed diagnostic to
  `.loki/crash/<fingerprint>-<ts>.json`. Nothing is sent anywhere in this phase.
- `autonomy/lib/crash_redact.py`: the single scrubbing chokepoint. Whitelist-only
  emit (deny-by-default): only os, arch, loki_version, node_version, bun_version,
  error_class, stack_signature (symbol names only, no paths or line numbers),
  rarv_phase, exit_code, friction_kind, project_id_hash, fingerprint,
  rules_version, redactions_count, captured_at. Free-text fields (prompts,
  diffs, file paths, source) are dropped, not redacted. Layers the existing
  `proof_redact` rules plus crash-specific deny rules (emails, IPs, repo names),
  and sanitizes error_class / rarv_phase / exit_code so no secret can ride in a
  whitelisted field. Fail-closed: if python3 is unavailable, no file is written.
- `loki crash`: list, `loki crash show <id>`, `loki crash submit <id>` to
  inspect and manually file local reports. `submit` prints a prefilled GitHub
  issue URL and the exact scrubbed payload; it sends nothing automatically.
  Ported to both routes (bash `cmd_crash`, Bun `loki-ts/src/commands/crash.ts`)
  with byte-identical output. Path-traversal guarded (ids with `/`, `\`, `..`,
  or leading separators are rejected).
- First-run disclosure: a one-time notice on first `loki start` describing what
  is collected and how to opt out. Stored as a sentinel in `~/.loki/config`,
  never re-shown.
- `docs/PRIVACY.md`: honest disclosure of what is and is not collected.

### Changed
- Unified telemetry opt-out. `LOKI_TELEMETRY=off`, `loki telemetry off`,
  `DO_NOT_TRACK=1`, and `LOKI_TELEMETRY_DISABLED=true` now ALL disable both the
  new crash capture AND the existing PostHog usage telemetry
  (`session_start` / `session_end` / install events). Previously the PostHog
  client honored only `LOKI_TELEMETRY_DISABLED` / `DO_NOT_TRACK` and had no
  first-run disclosure. One switch now gates every collection path on both
  routes and in `bin/postinstall.js` and `dashboard/telemetry.py`.

### NOT tested in this release (honest disclosure)
- Network egress: none exists in Phase 0. The backend ingest, server-side
  second scrub, dedup, and private-issue creation are future phases (1-2).
- The autonomous reproduce / fix / PR loop is a future phase (3).
- Cross-machine real-world fingerprint collision rates beyond the synthetic
  two-machine fixtures.
- The edge case where the opt-out is set via env var before the very first
  `loki start`: the one-time disclosure still prints once in that case.

## [7.18.1] - 2026-06-04

### Fixed
- `loki doctor` now emits byte-identical output on the bash route and the Bun
  route when `ANTHROPIC_BASE_URL` is set. Phase I (v7.5.25) added the
  alt-provider routing detection block (OpenRouter, Ollama, LiteLLM,
  self-hosted) to the Bun doctor only; the bash route lagged and printed two
  fewer lines (`PASS ANTHROPIC_BASE_URL: <endpoint>` and the
  `WARN LOKI_MODEL_OVERRIDE not set` advisory). The bash doctor
  (`autonomy/loki` `cmd_doctor`) now carries the same detection block, so the
  bun-parity matrix in `scripts/local-ci.sh` stays green when
  `ANTHROPIC_BASE_URL` is present in the environment. The divergence only
  surfaced locally (CI has no `ANTHROPIC_BASE_URL`), but it was a real
  cross-route parity bug. Added doctor-output regression tests to
  `tests/test-anthropic-base-url.sh`.

## [7.18.0] - 2026-06-03

### Fixed
- Dashboard standalone pages (Trust Trajectory, Cost, Proofs) now match the
  dashboard's cream/serif design language instead of a clashing dark theme.
  They were hardcoded dark and looked like a different product when embedded in
  the SPA. The trust panel (shown in an iframe) also follows the SPA's manual
  Dark toggle now: the SPA passes the active theme to the iframe and re-points
  it on toggle, so light/dark stays consistent across the whole dashboard.
- Wiki "Ask" no longer fails with "Request timeout". The dashboard's API client
  had a fixed 10s timeout, but the cited Q&A shells out to the model and can
  take minutes. The ask call now allows 200s (longer than the server's own
  cap), so the server decides when to give up, not the client.
- Five more long-running dashboard actions got matching client timeouts so they
  no longer abort early: quality scan (300s), memory consolidate (120s),
  learning aggregate (60s), memory retrieve (30s), and registry sync (45s).
- Fresh-repo console noise eliminated. On a brand-new project with no `.loki`
  data, opening the Wiki panel flooded the browser console with 404s and
  AbortErrors. Wiki section views now show a clean "no wiki generated yet"
  message instead of fetching missing data, the server returns a soft empty
  state instead of a 404, and a notification action no longer leaks an
  unhandled rejection. A section tab clicked while the wiki list is still
  loading now resolves correctly once the list arrives (no stuck spinner).

### Internal
- New fresh-repo integrated UI harness (`tests/e2e/dashboard-fresh-repo.mjs` +
  `scripts/run-dashboard-fresh-repo-harness.sh`, wired into `local-ci`). It
  boots the dashboard against a fresh repo (no `.loki`) and drives a real
  browser to assert no cold-load console 404s/AbortErrors and that the trust
