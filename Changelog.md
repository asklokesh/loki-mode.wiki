# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.7.13] - 2026-05-27

PATCH release. Two user-reported P0 bugs on real-user smoke from npm
and Docker.

### Fixed

- **`loki start` (no PRD) crashes with `args[@]: unbound variable`**
  on bash 3.2 (macOS default). User repro on `~/git/anonima`:
  ```
  $ loki start
  Generate PRD from codebase and start? [Y/n] Y
  Starting Loki Mode...
  .../autonomy/loki: line 1551: args[@]: unbound variable
  ```
  Root cause: under bash 3.2 + `set -u`, `"${args[@]}"` on an empty
  array throws "unbound variable". The "no PRD" code path never
  populated `args`, so the exec at line 1551 (and the sandbox exec at
  line 1451, and the trigger server nohup at line 11302) fired the
  bug. Fixed by switching to the safe expansion pattern
  `${args[@]+"${args[@]}"}` which only expands when the array is
  defined-with-elements. Sites without potential-empty risk
  (run_args initialized non-empty, etc.) left unchanged.

- **`docker run --rm asklokesh/loki-mode start` exits without taking
  input.** User repro:
  ```
  $ docker run --rm asklokesh/loki-mode start
  Generate PRD from codebase and start? [Y/n] %
  ```
  Root cause: user did not pass `-it` so stdin is closed. The `read
  -r confirm` returned EOF with empty string; the cmd_start fell
  through to the same args[@] bug above. Now the cmd_start prompt
  detects `[ ! -t 0 ]` (non-TTY stdin) and auto-confirms with a
  clear warning that suggests `docker run -it` or
  `LOKI_AUTO_CONFIRM=true`.

### Added

- `tests/test-empty-args-no-prd.sh` (6/6 PASS): asserts the safe
  expansion pattern works on bash 3.2 semantics; asserts the old
  pattern correctly fails (proving the bug exists); greps for any
  remaining unsafe exec/nohup/eval array expansions in autonomy/loki;
  verifies the non-TTY auto-confirm branch + `-t 0` check are
  present; bash -n syntax validation.

### Verified

- End-to-end reproducer in /tmp/loki-bug-repro: both the user's TTY
  scenario AND Docker scenario (`< /dev/null` to simulate closed
  stdin) now get past the previously-crashing point and show the
  Loki ASCII banner instead of the args[@] error.
- 6/6 unit assertions on bash 3.2.
- Real-user repro path manually executed: `loki start` from a fresh
  directory with no PRD on bash 3.2 + `< /dev/null` (docker emul) =
  no crash, clear warning, auto-confirmed.

### NOT tested

- Live Docker pull + run of v7.7.13 image (Docker daemon not
  running on the local machine; relies on Release workflow
  publish-docker job to push the image, and on the user re-running
  `docker run --rm asklokesh/loki-mode:7.7.13 start` from their own
  Docker setup to confirm).
- `loki start <bad-prd-path>` and other error paths that may have
  similar empty-array exec paths (only the user-reported sites
  were audited).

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
