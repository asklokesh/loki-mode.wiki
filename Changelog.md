# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [6.21.0] - 2026-03-18

### Added
- `loki onboard` command: instant project analysis and CLAUDE.md generation
- Scans directory structure, package files, README, CI configs to detect project type
- Language detection: JavaScript/TypeScript, Python, Rust, Go, Ruby, Java/Kotlin, C/C++, Bash
- Framework detection: React, Next.js, Vue, Svelte, Express, Fastify, Django, Flask, FastAPI, Rails
- Build/run/test command extraction from package.json scripts, Makefile, Cargo.toml, go.mod
- CI/CD detection: GitHub Actions, GitLab CI, Jenkins, CircleCI, Travis CI
- Depth levels: 1 (surface), 2 (exports/functions/classes), 3 (import dependency graph)
- Output formats: markdown (default), json, yaml
- Flags: --depth, --format, --output, --stdout, --update
- Default output: .claude/CLAUDE.md with project overview, structure, commands, key files
- Shell completions for bash and zsh
- Test suite: `tests/test-onboard-command.sh` with 9 tests

## [6.20.0] - 2026-03-18

### Added
- `loki review` standalone code review command with diff-based quality gates
- Review sources: uncommitted changes, staged (--staged), GitHub PR (--pr), files/dirs, since commit (--since)
- Security scanning: hardcoded secrets, SQL injection, eval/exec, unsafe deserialization, disabled SSL
- Static analysis integration: shellcheck, eslint detection and execution
- Code style checks: file length, line length, TODO/FIXME markers
- Anti-pattern detection: console.log artifacts, bare except clauses, hardcoded IPs
- Structured output with severity ratings (CRITICAL/HIGH/MEDIUM/LOW/INFO)
- JSON output (--format json) for CI/CD integration
- Severity filtering (--severity level) to show only findings at or above a threshold
- Exit codes: 0 (clean), 1 (HIGH findings), 2 (CRITICAL findings)
- Test suite: `tests/test-review-command.sh` with 6 tests

## [6.19.0] - 2026-03-18

### Added
- Cross-provider auto-failover: automatic provider switching on rate limit (429/529) detection
- `loki failover` command: status, --enable, --disable, --chain, --test, --reset
- Failover state persistence in `.loki/state/failover.json`
- Health checking: API key + CLI version validation per provider
- Primary recovery: automatic switch-back when primary provider recovers
- `LOKI_FAILOVER=true` and `LOKI_FAILOVER_CHAIN=X,Y,Z` environment variables
- Failover event emission for dashboard and telemetry tracking
- 14 tests in `tests/test-failover.sh` covering state, config, health, and CLI

## [6.18.0] - 2026-03-18

### Added
- `loki plan` command: pre-execution PRD analysis with complexity assessment, cost estimation, iteration planning, and quality gate preview
- `--json` flag for programmatic JSON output
- `--verbose` flag for detailed analysis breakdown
- No API keys required -- pure local analysis

## [6.17.2] - 2026-03-18

### Added
- `loki stats` command: comprehensive session statistics (token usage, quality gates, efficiency, budget tracking)
- `--json` flag for programmatic JSON output
- `--efficiency` flag for per-iteration token and cost breakdown
- Graceful handling of missing data files (shows N/A for unavailable metrics)

## [6.17.1] - 2026-03-18

### Fixed
- Added visibility into inter-iteration gap: users now see log messages during quality gates (static analysis, test coverage, code review) and completion council check between RARV iterations. Previously the terminal was silent for minutes between "[Session complete]" and the next iteration start, causing confusion about whether execution was stuck.

## [6.17.0] - 2026-03-18

### Added
- `loki trigger` command: event-driven autonomous execution (analogous to Cursor Automations)
- `autonomy/trigger-server.py`: GitHub webhook receiver (issues, pull_request, workflow_run events)
  - HMAC-SHA256 signature validation (X-Hub-Signature-256)
  - issues.opened -> `loki run <issue> --pr --detach`
  - pull_request.synchronize -> `loki run <pr> --detach`
  - workflow_run.failure -> `loki run --detach`
  - Configurable port (default 7373), dry-run mode, event logging to `.loki/triggers/events.log`
- `autonomy/trigger-schedule.py`: cron-based schedule daemon
  - Reads `.loki/triggers/schedules.json` for schedule entries
  - Actions: `run`, `status`, `quality-review`
  - Called via `loki trigger daemon` (invoke from system cron)
- `tests/test_trigger.py`: 40 unit tests covering signature validation, event routing, schedule parsing, dry-run mode

## [6.16.1] - 2026-03-18

### Fixed
- Dashboard Python compatibility: added `from __future__ import annotations` to 14 dashboard files that used Python 3.10+ type union syntax (`X | None`) and Python 3.9+ built-in generics (`dict[str, Any]`). Dashboard now works on Python 3.8+ as documented.

## [6.16.0] - 2026-03-17

### Added
- Dashboard memory browser: FTS5 full-text search with collection filtering and result display
- Dashboard memory browser: storage backend stats showing backend type, entry counts, database size, FTS5 status
- Dashboard: quality gates and RARV timeline components now wired into standalone dashboard pages
- Dashboard bundle: 6 previously unexported components now registered and available (quality-gates, rarv-timeline, run-manager, audit-viewer, api-keys, tenant-switcher)

## v6.15.1 - BMAD Adapter Path Resolution and Sprint-Status Integration

### Fixed
- BMAD adapter path resolution broken for global npm installs -- resolve_script_path now used instead of dirname "$0" fallback which resolved to bin/ symlink directory
- BMAD sprint-status.yml now read and parsed -- completed/done stories are skipped when populating the task queue, preventing re-implementation of already-completed work

## v6.15.0 - SQLite Memory Backend and MCP Memory Tools

### Features
- **SQLite + FTS5 memory storage**: New primary storage backend with full-text search. Factory auto-selects SQLite when available, falls back to JSON storage. Located in `memory/sqlite_storage.py`.
- **Auto RARV capture**: Cleaned up duplicate `store_episode_trace` calls in the autonomous loop for cleaner episode recording.
- **3 MCP memory tools**: Added `mem_search`, `mem_timeline`, and `mem_get` tools to `mcp/server.py` for programmatic memory access.
- **Dashboard memory endpoints**: New `/api/memory/search` and `/api/memory/stats` endpoints plus 5 existing endpoints upgraded to use SQLite backend.

## v6.14.0 - Standalone Quality Review

### Features
- **`loki review <dir>` command**: Standalone quality gate runner for any project directory. Runs 6 gates: project-type detection, lint, tests, security, dependencies, and structure. Supports `--json` and `--verbose` flags. No AI provider needed. Works as a CI/CD step.
- **GitHub Action (`review`)**: New reusable action at `.github/actions/review/action.yml` -- enables `loki review` in any GitHub Actions workflow.

## v6.13.1 - PRD Template Quality Fixes

### Bug Fixes
- **simple-todo-app.md**: Added project structure, database schema, API endpoints, testing section, and success criteria to pass quality audit
- **api-only.md**: Added project structure, data model, expanded testing section, and added success criteria
- **e-commerce.md**: Removed undocumented 'reviews' from features (no schema/API supported it)
- **full-stack-demo.md**: Expanded project structure, made tests required instead of optional, added acceptance criteria

## v6.13.0 - Real Demo Execution

### Features
- **`loki demo` rewrite**: Replaced simulated/fake demo with real execution that runs `loki start` on a bundled template. Supports `--dir`, `--provider`, `--dry-run` flags. Shows project summary and offers to open result in browser.

## v6.12.5 - Remote Control Autonomous Permissions

### Bug Fixes
- **`loki remote` bypass permissions**: Added `--permission-mode bypassPermissions` to `claude remote-control` invocations so spawned remote sessions can actually use Read, Write, and Bash tools. Without this, Loki Mode was blocked from operating in remote sessions.

## v6.12.4 - Remote Control Trust Fix (Direct Config Write)

### Bug Fixes
- **`loki remote` auto-trust via config**: Previous approach (piping `/exit` to `claude`) could not interact with the TUI trust dialog. Now writes `hasTrustDialogAccepted: true` directly to `~/.claude.json` projects config, which is the actual trust storage used by Claude Code. Uses `os.path.realpath()` to handle macOS symlinks (`/tmp` -> `/private/tmp`).

## v6.12.3 - Remote Control Zero-Friction Trust

### Bug Fixes
- **`loki remote` zero-friction trust**: Auto-trust workspace by piping `/exit` to `claude` instead of requiring manual interaction. Fully automatic recovery from untrusted workspace errors.

## v6.12.2 - Remote Control Trust Fix (set -e)

