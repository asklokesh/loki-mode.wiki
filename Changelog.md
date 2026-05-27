# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.7.12] - 2026-05-24

PATCH release. UT2-13 bash-vs-bun route parity fix surfaced by real-user
validation of v7.7.11 from npm. Without this fix, --provider flag
write semantics worked but `loki status --json` silently downgraded
provider_source to "default" for all npm-installed users (because the
default route is Bun, not bash).

### Fixed

- `loki-ts/src/commands/status.ts` embedded Python now reads
  `.loki/state/cli-provider` BEFORE the saved/env/default cascade,
  matching `autonomy/loki::cmd_status_json::_read_cli_provider` byte for
  byte. Includes provider name validation against {claude, codex, cline,
  aider} canonical set + PID liveness check via os.kill(pid, 0). Legacy
  2-field marker format still parses for backward compat.
- Real-user validation: `bun install -g loki-mode@7.7.11` + manual
  cli-provider marker check showed bash=cli but bun=default. v7.7.12
  restores parity: both routes report provider_source=cli identically.

### Added

- `tests/test-status-cli-provider-parity.sh` (9/9 PASS): asserts bash
  and bun routes report identical provider + provider_source for valid
  cli-provider marker, invalid provider name (xyz), and dead PID
  (999999) cases. Runs in local-ci; prevents future bash/bun drift.

### Verified

- Real-user CLI smoke from npm registry: loki --version, loki doctor
  --json (11 checks valid), loki status --json (parses, fields present),
  loki provider list (4 providers: claude/codex/cline/aider; Gemini
  correctly absent per v7.5.18 removal).
- Both bash route (LOKI_LEGACY_BASH=1) and bun route
  (BUN_FROM_SOURCE=1) report identical provider_source=cli after
  v7.7.12 parity fix.

### NOT tested

- Docker image (Docker daemon not running on local machine; relies on
  Release workflow publish-docker job which the post-release watcher
  will verify).
- Real `loki start --provider codex` end-to-end session (would write
  the cli-provider marker via cmd_start dispatch + run a session; not
  exercised since the unit + parity tests cover the reader cascade).

## [7.7.11] - 2026-05-24

PATCH release. Bundle of UT2-12 (USAGE markdown render with XSS guard),
UT2-13 (provider_source "cli" plumbing with name validation + PID liveness),
bun-parity flake instrumentation, and Forge plan doc extraction from
closed PR #161. Three-reviewer council (2 Opus + 1 Sonnet) unanimous
APPROVE after one fix iteration on real defects surfaced by Opus reviewers.

### Added

- **UT2-12 USAGE markdown rendering** (`dashboard-ui/scripts/build-standalone.js`):
  `renderUsageMarkdown()` function converts USAGE.md fenced code blocks,
  headings, lists, blockquotes, inline code, bold/italic, and links to
  HTML. Replaces the `<pre>` text-only panel with a styled `<div class=
  "usage-md">`. CSS scoped to `.usage-md` so zero style bleed elsewhere.
  Test: `tests/test-usage-markdown-render.sh` 11/11 PASS.
- **UT2-12 XSS guard** (council fix from Opus 1 REJECT iteration): link
  href construction now validates URL against scheme allowlist
  `^(https?://|mailto:|#|/(?!/))`. `javascript:`, `data:`, `vbscript:`,
  `file:`, and `//evil.com` protocol-relative URLs render as inert
  `<code>label (url)</code>` instead of clickable links. USAGE.md absorbs
  agent output and PRD text; treat as untrusted.
- **UT2-13 provider_source "cli"** (`autonomy/loki`): `--provider <name>`
  flag dispatch in `cmd_start` and `cmd_run` writes
  `.loki/state/cli-provider` so `loki status --json` reports
  `provider_source: "cli"` for the session. Cascade order: cli > saved
  > env > default. 24-hour heuristic + PID liveness check. Cleanup hooks
  in autonomy/run.sh STOP/double-Ctrl+C/normal-end paths (shipped in
  v7.7.10 via staging race; harmless rm of file that didn't exist yet).
  Test: `tests/test-provider-source-cli.sh` 8/8 PASS.
- **UT2-13 provider name validation** (council fix from Opus 2 CONCERN):
  write sites now wrap in `case "$provider" in claude|codex|cline|aider)
  ... ;; esac` so a typo like `--provider xyz` cannot pollute status
  output. Reader (`_read_cli_provider`) also validates against the
  canonical set before returning, defense in depth.
- **UT2-13 PID liveness** (council fix from Opus 1 CONCERN): cli-provider
  marker format extended from `<provider>:<unix_ts>` to
  `<provider>:<unix_ts>:<pid>`. Reader runs `os.kill(pid, 0)` and treats
  dead PIDs as stale. Bounds the SIGKILL/crash leak case where 24h
  heuristic alone misleads. Legacy 2-field format still parses for
  backward compat.
- **bun-parity flake instrumentation** (`scripts/local-ci.sh`): on any
  diff between bash and Bun routes, persist raw + normalized outputs +
  unified diff to `.loki/local-ci-flake/<UTC-timestamp>/<label>.*` BEFORE
  the trap wipes the tmp dir. Root cause for the recurring first-attempt
  flake still NOT identified after 100-iteration tight-loop reproduction
  attempt, but next real flake will produce evidence on disk for
  root-cause analysis. Retry wrapper from v7.7.6 preserved unchanged.
- **Forge plan docs extracted from closed PR #161**: `docs/plans/FORGE-
  AUTONOMOUS-QUEUE.md` (312 lines) + `docs/plans/ULTRAPLAN-FORGE-BAAS.md`
  (612 lines). Architectural artifacts preserved for future reference.

### Verified

- 3-reviewer council (2 Opus + 1 Sonnet), unanimous APPROVE after one
  remediation cycle. First-pass: REJECT (Opus 1, XSS), CONCERN (Opus 2,
  provider validation), APPROVE (Sonnet). Remediated. Re-review:
  APPROVE / APPROVE.
- Test totals: UT2-12 11/11, UT2-13 8/8, local-ci 23/23.
- bun-parity instrumentation self-tested on 3-entry matrix, no false
  flake triggers.

### NOT tested

- bun-parity flake root cause: instrumentation shipped, but the next
  real flake is what produces actionable evidence. Could take 1-5
  releases before captured.
- jdtls end-to-end on a real Java fixture (jdtls binary not on local
  PATH; only LSP detection logic tested).
- v7.7.10 staging race retro: 3 `rm -f cli-provider` cleanup lines
  shipped in v7.7.10 before the corresponding write path existed.
  Harmless (file would be absent) but not a clean ship boundary.

### Cleanup

```
lsof -ti:57374 | xargs kill -9 2>/dev/null || true
rm -rf /tmp/loki-* /tmp/test-* /tmp/package /tmp/*.tgz 2>/dev/null || true
```

## [7.7.10] - 2026-05-24

PATCH release. F-3 USAGE.md port hallucination fix (defect in v7.7.3 intelligent regen).

### Fixed

- `_intelligent_usage_regen` in `autonomy/run.sh` now includes the actual
  entrypoint file content (server.js / app.py / main.go / etc.) in the haiku
  prompt, not just `package.json` manifests. Resolves a defect where regen
  wrote `curl http://localhost:3000` for projects whose `server.js` bound a
  different port (e.g. `3001`). Detection cascade: `package.json#main` ->
  `package.json#scripts.start|dev` referenced files -> convention names
  (server.js, server.ts, index.js, app.js, main.py, app.py, server.py,
