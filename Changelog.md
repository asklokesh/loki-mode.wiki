# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.30.0] - 2026-06-10

### Added
- `loki mcp`: launch the Loki Mode MCP server reliably from any project
  directory. Fixes three independent launch blockers a fresh npm consumer
  hit: the repo's local `mcp/` package shadowed the pip MCP SDK (namespace
  collision; the loader now imports the real SDK subtree and restores the
  local package), SDK detection only recognized the legacy file layout, and
  FastMCP 1.x rejected legacy constructor kwargs. The launcher checks
  python3 and SDK importability, offers a consent-gated dependency
  bootstrap into the project-local `.loki/mcp-venv` (non-TTY/CI never
  install: honest manual command and exit 2; `LOKI_NO_INSTALL_OFFER=1`
  opt-out), and execs the server over stdio with the install root on
  PYTHONPATH while preserving the user's cwd for `.loki` resolution.
  Verified by a real MCP initialize/tools-list handshake from a non-repo
  directory: 34 tools. Known narrow residual (documented in code): a user
  cwd containing its own Python package literally named `mcp` still shadows
  under `python -m`.
- Bare `loki` landing now also points at `loki web` (the visual builder)
  alongside the run monitor.

### Fixed
- CRITICAL (caught by the adversarial pre-release hunt, never shipped): the
  first `loki mcp` implementation launched the pip SDK's stub server with
  ZERO Loki tools whenever run outside the install root, because the SDK
  probe cd-ed into the install root while the launch did not. The
  PYTHONPATH-based fix above closes it, with a decoy-SDK regression test
  that fails on the old behavior.
- `loki web stop` no longer kills unrelated live loki runs: the machine-wide
  orchestrator pkill was removed (Purple Lab's own children are still
  reaped via its scoped child-pids ledger), with a foreign-survival
  regression test.
- Piped/redirected output of the bare-loki landing and `loki demo` no longer
  contains ANSI color codes (TTY-gated in addition to NO_COLOR).
- MCP tool count corrected to 34 across README, wiki, and walkthrough docs
  (verified by live handshake; one tool registered but gated on the managed
  memory/agents env vars), replacing stale "15 tools" claims.
- The bundled demo PRD gained an acceptance line requiring a basic automated
  check, still classifying SIMPLE (score 0, ~$1.86 estimate).
- docker-compose.yml's first-line comment is version-free (was stale since
  v6.73.1).

### Tests
- New: tests/cli/test-mcp-launch.sh (8 cases incl. the non-repo-cwd
  decoy-SDK P0 regression), tests/test-web-stop-scoping.sh (5).
  tests/test-cli-commands.sh: 26/26 on both routes. tests/test-plan-command.sh:
  25/25. A real MCP stdio handshake check is wired into scripts/local-ci.sh.

## [7.29.0] - 2026-06-10

### Added (the quickstart trio, from UX-QUICKSTART-DESIGN)
- `loki quickstart`: a guided 4-step first build (setup check, one-line idea,
  template pick, plan review). Every step defaults so Enter-Enter-Enter-Enter
  builds the sample Todo app. Template matching is a deterministic offline
  keyword scorer over the bundled templates (top 3 shown, no LLM, no
  network). The plan step quotes the real estimator's figures before any
  spend; declining costs nothing. Lands the PRD at ./prd.md with no-clobber
  guards (existing files are never silently overwritten; the fallback walks
  numbered suffixes). Non-TTY/CI invocations exit 2 with an automation hint,
  never hang.
- Inline provider install offer: when no AI provider CLI is found, doctor
  (and the pre-flight gate on start/demo/quick/quickstart) offers to install
  Claude Code. Strictly consent-gated: the only command ever executed is
  npm install -g @anthropic-ai/claude-code, printed before running, only on
  an interactive TTY; non-TTY/CI/--json paths never prompt. Auth handoff
  uses claude auth login, and "Provider ready" is claimed only after
  claude auth status confirms loggedIn=true; anything unconfirmed gets an
  honest check-it-yourself message. Opt out with LOKI_NO_INSTALL_OFFER=1.
  Note: --yes / LOKI_ASSUME_YES now also consents to this install on an
  interactive terminal (non-TTY and CI still never install).
- `loki demo` cost confirm: the estimate (cost, time, iterations, labeled as
  an estimate) always prints before spending; interactive runs confirm
  [Y/n]; --yes skips the prompt but never the estimate; non-TTY/CI without
  --yes refuse with exit 2. Declining prints "Cancelled. Nothing was spent."
- LOKI_COMPLEXITY is honored by `loki plan` (the same env var the runner
  honors), with an honest "forced via LOKI_COMPLEXITY" note in formatted
  output; invalid values are ignored. This makes the demo quote the figures
  for the tier the demo actually runs.

### Fixed
- `loki stop --all` exercised by the test suite no longer kills unrelated
  live loki runs on the same machine: the stop-scoping suite now scopes the
  machine-wide kill to its own uniquely marked test runners via a test-only
  pattern knob (user-facing --all semantics are unchanged), and local-ci
  permanently proves harmlessness by spawning a foreign-mimic sentinel
  before the stop suites and asserting it survives by PID.
- Stale "claude login" instructions corrected to "claude auth login" across
  the wiki (the old command starts an interactive AI session on current
  Claude Code versions instead of authenticating).

### Tests
- New: tests/cli/test-quickstart.sh (11 cases incl. interview-abuse and
  no-clobber), tests/cli/test-provider-offer.sh (15 cases incl. argv proof
  that only the documented npm command runs). Extended:
  tests/test-plan-command.sh 16 to 25, tests/test-cli-commands.sh 23 to 25
  on both routes. All wired into scripts/local-ci.sh.

## [7.28.2] - 2026-06-10

### Changed (first-run UX, from the 2026-06 user-shoes friction audit)
- Bare `loki` now prints an 11-line newcomer landing (what Loki Mode is, the
  three commands that matter, a provider-prerequisite pointer to `loki doctor`
  placed before any paid action, and a cost-preview tip) instead of the
  168-line full command table. `loki help` and `loki --help` are unchanged.
- `loki doctor` timing label corrected from "(instant)" to "(a few seconds)"
  (measured 3.2-4.4s across routes).
- `loki dashboard start` and `loki web` each print one line distinguishing the
  two browser UIs (run monitor on 57374 vs project web UI on 57375).
- The bundled demo PRD (templates/simple-todo-app.md) now classifies SIMPLE
  (score 0, ~4 iterations, ~$1.86 estimate) instead of COMPLEX (~$9.30),
  matching what `loki demo` actually runs.
- README "Get Started in 30 Seconds" leads with the 3-line happy path;
  prerequisites collapse below it with an honest provider-CLI note.
- 16 missing-required-argument usage errors standardized to exit 2 (was a mix
  of 1): provider set, issue parse, issue view, run, issue, config set,
  config get, quick, plan, notify, heal, migrate, and the enterprise token
  subcommands. Help-flag exits are unchanged. Caller analysis confirmed no
  internal consumer branches on the old code; exit 2 is the POSIX
  usage-error convention.
- Fixed a dead anchor: docs/alternative-installations.md pointed at a
  nonexistent README #installation heading.

### Tests
- tests/test-cli-commands.sh: 23/23 on both routes. tests/test-plan-command.sh:
  16/16. scripts/local-ci.sh: full run green.

## [7.28.1] - 2026-06-10

### Fixed
- HOTFIX: `loki grill` now works on stock macOS (no GNU coreutils). The
  provider invocation hard-depended on the `timeout` command, which stock
  macOS does not ship; the command-not-found was swallowed by stderr
  suppression and surfaced as a misleading "provider returned no output".
  grill now uses the same fallback chain as the runner (`timeout`, then
  `gtimeout`, then bare execution). Caught by the new grill success-path CI
  test on macos-latest runners: the v7.28.0 Tests workflow ran red on macOS
  and the Release workflow was cancelled mid-publish (npm/tag/GitHub Release
  for 7.28.0 had already gone out; 7.28.1 supersedes it on all channels).
  Verified by repro under a stock-macOS PATH (no timeout/gtimeout): exit 0,
