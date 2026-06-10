# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.31.0] - 2026-06-10

### Added
- Mid-flight model switching: change the model a live run uses from the
  dashboard (GET/POST /api/session/model + a model select in session
  controls). The switch applies at the next iteration boundary (each
  iteration spawns a fresh provider invocation) and to the current run only:
  a leftover override is cleared at fresh-run start. Server and runner share
  one normalization rule; invalid values are ignored with a warning.
- Claude Fable as a premium tier at its published $10/$50 per MTok (exactly
  2x Opus 4.8), in the model catalog, all pricing tables, and the Bun
  mirrors. LOKI_SESSION_MODEL=fable genuinely runs fable;
  LOKI_FABLE_ARCHITECT=1 routes only the first (architecture) iteration to
  fable and the estimate discloses it. Routing scope is evidence-based per
  Anthropic's model documentation; security review deliberately stays on
  Opus (fable refuses cyber content, and a refusal would break the council).
- The cost-honesty contract, enforced and tested: for every model lever
  this release ships (session pin to fable, mid-flight override, architect
  pass) and every LOKI_MAX_TIER path, the loki plan quote, the dashboard's
  reported effective model, and the actual dispatched model agree, with the
  clamp logging one honest line. (A pre-existing stock-path estimator label
  gap on the default session pin is disclosed in the dashboard SCOPE NOTE
  and tracked as a follow-up.) All three
  clamp readers resolve through one canonical provider-config rule, locked
  by a 224-cell parity matrix test against the real provider script,
  including miscased and padded cap spellings.
- CLI consolidation Phase A: loki help is ~20 grouped workflow entries
  (Build, Session, Verify/trust, Observe, Report, Knowledge, Modernize,
  Config) with a collapsed alias footer and loki help aliases. Fourteen
  merged commands forward as aliases: byte-identical stdout and exit codes,
  one deprecation pointer on stderr only, suppressed for --json/-q/--quiet
  and positional machine formats, no side effects in clean directories.
  New report and trust noun dispatchers (trust-metrics -> trust detail).
- LOKI_MCP_AUTO_BOOTSTRAP=1: written-consent cold launch for MCP clients
  (the env var in a client config is consent); bootstrap progress goes to
  stderr only so stdout stays pure JSON-RPC; LOKI_NO_INSTALL_OFFER=1 always
  wins. Docker images now install mcp/requirements.txt so clean-room
  introspection finds the SDK.
- mcp/lsp_proxy.py loads the real MCP SDK via a shared loader and serves
  its 7 LSP tools (it previously degraded to a silent no-op under modern
  SDK layouts); degradation is now loud.

### Fixed
- 15 findings from a 4-dimension adversarial hunt (30 agents, per-finding
  adversarial verification) plus 3 council rounds, all pre-release. The
  notable ones: documented fable levers that quoted a model the runner
  never dispatched; a mid-flight override that bypassed LOKI_MAX_TIER; an
  override file that silently pinned all future runs; clamp resolution that
  disagreed across quote/dashboard/runner on stock installs (including
  miscased cap values reachable from settings.json); loki mcp --yes
  documented but unparsed and leaked into server argv; a run-alias
  telemetry side effect violating the no-side-effect alias contract; ANSI
  codes in piped help output.

### Tests
- model-override 53/53 (incl. the 224-cell clamp parity matrix and
  cross-route agreement transcripts), session-model endpoint 20/20,
  alias-forwarding 112/112 on both routes, mcp-launch 15/15, cli 26/26 on
  both routes, plan 25/25, lsp-proxy loader pytest, full pytest 1015+
  passed. All wired into scripts/local-ci.sh.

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
