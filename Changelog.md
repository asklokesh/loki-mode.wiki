# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.32.0] - 2026-06-10

### Added
- CLI consolidation Phase B: `loki report kpis` is the canonical KPI command
  (old `loki kpis` kept as a working alias); `loki memory compound`,
  `loki analyze` (explain/onboard/code/context), and `loki modernize`
  (heal/migrate) nouns group their legacy commands under the alias contract:
  byte-identical stdout, exit parity, exactly one stderr deprecation pointer,
  suppressed under `--json`/`-q`/`--quiet` and positional machine formats
  (json/csv/timeline), zero side effects in clean directories.
- Homebrew now installs from a counted GitHub Release asset: the
  update-homebrew release job builds a `git archive` tarball, uploads it to
  the GitHub Release, and points the formula at it (sha256 of the same
  bytes), so brew installs appear in release download counts.
- `tests/test_dashboard_port_arg.py`: coverage for the v7.31 `--port`/`--host`
  argparse on direct `python -m dashboard.server` launches.

### Fixed
- Cost-honesty (task 568): on the stock session path the estimator and the
  dashboard now quote the model the runner actually dispatches (a `sonnet`
  session pin routes through the development tier to Opus; the quote said
  Sonnet and underquoted ~1.7x). `loki plan` output now names the model AND
  the lever that selected it. Demo cost quote corrected to the Opus truth.
- Tier-name session pins (`planning`/`development`/`fast`), documented in
  skills/model-selection.md, now resolve byte-faithfully across all three
  readers (run.sh dispatch, `loki plan` estimator, dashboard). run.sh folds
  miscased/padded pins (trim + lowercase). Session-pin parity matrix grown
  to 224 cells; dashboard endpoint tests 37/37.
- `loki report export json kpis` was hijacked by a flag-anywhere kpis scan;
  kpis routing now keys on the first non-flag token in all three layers
  (bash dispatch, bin/loki shim, Bun CLI) with byte-parity against main.
- `loki mcp` probe now resolves the server exactly like the launch exec
  (file-exec of mcp/server.py with PYTHONPATH from the user cwd), so probe
  and launch can no longer disagree under a decoy SDK; the runpy
  RuntimeWarning on launch is gone and MCP serverInfo reports the real
  loki-mode version.
- A backtick command substitution inside the `loki plan` estimator comment
  block executed a stray `claude --model` on every plan invocation,
  polluting stderr (plan suite 19/25). Fixed; `loki plan --json` now emits
  zero stderr bytes (25/25).
- Homebrew formula license corrected from MIT to BUSL-1.1 (honesty fix) and
  description updated.

### Changed
- `loki compound` help title reads the canonical `loki memory compound`
  (the alias keeps working with a pointer).
- scripts/local-ci.sh MCP handshake check launches the server in the shipped
  launcher form (file-exec + PYTHONPATH from a non-repo cwd) instead of
  `-m mcp.server` from the repo root.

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
