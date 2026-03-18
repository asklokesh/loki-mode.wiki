# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

## v6.32.0 (2026-03-18)

### New Features
- `loki metrics` command: session productivity reporter that analyzes past Loki Mode sessions
  - Reads `.loki/` session data (orchestrator state, queue, efficiency metrics, memory)
  - Aggregates stats: iterations completed, agents deployed, tasks completed, success rate
  - Git integration: lines added/removed, commits, files changed, tests written
  - Time saved estimate: total_iterations x 15min per iteration
  - ASCII stats card output -- screenshot-worthy formatted report
  - `--json` flag for machine-readable output
  - `--last N` flag to analyze only the last N sessions
  - `--save` flag writes METRICS.md to project root
  - `--share` flag uploads report as GitHub Gist
  - `prometheus` subcommand preserves legacy Prometheus/OpenMetrics dashboard fetch
  - Shell completions updated for bash and zsh

### Tests
- New test suite: tests/test-metrics-command.sh (12 tests)

## v6.31.0 (2026-03-18)

### New Features
- `loki explain [path]` command: analyze any codebase and generate a plain-English architectural explanation
  - Executive summary, architecture overview, technology stack, key patterns, getting started, and contributor guide
  - Auto-detects language, framework, build system, test framework, CI/CD, and architecture patterns
  - Supports --json for machine-readable output, --brief for condensed one-pager, --save to write EXPLAIN.md
  - Works on any repository (JS/TS, Python, Go, Rust, Ruby, Java/Kotlin, C/C++)
  - Detects monorepos (Lerna, Turborepo, Nx, pnpm/npm workspaces)
  - Identifies patterns: REST, GraphQL, gRPC, tRPC, WebSocket, MVC, event-driven, middleware, and more

## [6.30.3] - 2026-03-18

### Fixed
- Purple Lab: eliminated network connection explosion (was 27+ unique TCP connections per session)
  - Server: added timeout_keep_alive=30 to uvicorn so connections are reused
  - Server: WebSocket now pushes state_update bundles (status + agents + logs) every 2s when running, 30s when idle -- eliminates 3 of 6 polling loops entirely
  - Frontend: removed usePolling for status, agents, logs -- these now come from WebSocket push
  - Frontend: kept 30s HTTP fallback for status (safety net when WS is down)
  - Frontend: memory, checklist, files still poll at 30s (rarely change, not worth pushing)
- Net result: idle = 1 WS connection + 0 HTTP polls; running = 1 WS connection + 3 slow HTTP polls every 30s

## [6.30.2] - 2026-03-18

### Fixed
- Purple Lab: Start Build button appeared to do nothing after click -- POST /api/session/start returned 200 but UI stayed on PRD screen because isRunning state only updated on next poll cycle (up to 30s in idle). Now immediately transitions to running view on successful start response.
- Stop button now immediately transitions back to PRD/idle view on success.
- PRDInput onSubmit prop typed as Promise<void> to ensure await works correctly in component.

## [6.30.1] - 2026-03-18

### Fixed
- Purple Lab: stop polling all API endpoints when idle -- status now polls every 30s (was 2s) when no session running; agents/logs/memory/checklist/files polling pauses entirely until session starts. Eliminates 57+ unnecessary network requests visible in browser devtools.

## v6.30.0 (2026-03-18)

### New Features
- `loki share` command: upload session reports as shareable GitHub Gists in one command
- Supports `--private` flag for secret gists (default: public)
- Supports `--format text|markdown|html` flag (default: markdown)
- Graceful fallback when gh CLI is missing or not authenticated
- Shell completions updated for bash and zsh

### Tests
- New test suite: tests/test-share-command.sh (8 tests)

## v6.29.0 (2026-03-18)

### New Features
- BMAD story priority ordering by MVP/phase label: stories from MVP epics are queued first, then Phase 2, then Phase 3
- Auto-write-back to sprint-status.yml and epics.md checkboxes when stories are completed
- New CLI flags: --write-back, --completed-story, --completed-stories-file for bmad-adapter.py
- Priority fields (priority, priority_weight) added to parsed epic and story data

### Changed
- parse_epics() now extracts phase labels from Epic List section and headings
- run.sh BMAD queue population sorts stories by priority_weight before queuing
- track_iteration_complete() triggers bmad_write_back() after successful iterations

## v6.28.0 (2026-03-18)

### New Features
- `loki init` project scaffolding: creates project directory, prd.md from template, .loki/ config, README.md, and git init
- Expanded template gallery from 13 to 22 templates (added ai-chatbot, api-only, blog-platform, e-commerce, full-stack-demo, rest-api-auth, saas-starter, simple-todo-app, static-landing-page)
- New flags: --template/-t TYPE, --no-git, --stdout, --dry-run
- Template categories: Simple, Standard, Complex

## [6.27.2] - 2026-03-18

### Fixed
- Purple Lab: tighten CORS from wildcard (*) to localhost only (127.0.0.1:57375 and localhost:57375)
- Added full Docker Compose E2E test harness (tests/docker/, docker-compose.test.yml) -- 20/20 tests pass

## [6.27.1] - 2026-03-18

### Fixed
- Purple Lab (loki web): web-app/server.py was missing from npm package -- loki web failed with "server not found" error on any npm install
- Added web-app/server.py to package.json files array

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [6.27.0] - 2026-03-18

### Added
- `loki report` command -- session report generator with text, markdown, and HTML output formats
- Report reads .loki/ session data (autonomy state, quality gates, agents, queue, council, events)
- Flags: `--format text|markdown|html`, `--output <file>`, `--no-gates`, `--no-agents`, `--no-timeline`
- HTML output uses dark theme with inline CSS (no external deps), highlights pass/fail status
- Graceful empty state when .loki/ directory has no data
- 10 tests in tests/test-report-command.sh

### Changed
- Separated Purple Lab (web-app/) from Loki Dashboard (dashboard/) -- they are now fully independent products
- Dashboard server (port 57374) no longer serves web-app files; only serves dashboard-ui/dist/ and dashboard/static/
- Purple Lab server (port 57375) runs standalone via web-app/server.py with no dashboard dependency
- `loki web` starts web-app/server.py directly (not dashboard/server.py)
- PRD Input is the landing hero -- full-width on first load, dashboard panels shown only after session starts
- Start Build actually POSTs to /api/session/start and launches a real loki subprocess
- Stop button wired to /api/session/stop
- Branding updated to Purple Lab throughout (title, header, copy)
- Fixed asyncio.iscoroutinefunction deprecation in server.py
- Validated: security review APPROVED, E2E tests 9/9 PASS, path traversal blocked

## [6.26.6] - 2026-03-18

### Fixed
- web-app/dist/ now committed to git and included in npm package -- root .gitignore had `dist/` which excluded it from the repo, so CI never had the built files to publish
## [6.26.5] - 2026-03-18

### Fixed
- npm package actually includes web-app/dist/ now -- replaced `**/dist/` npmignore pattern (which blocked all dist dirs including web-app) with specific exclusions for dashboard-ui/dist/ and vscode-extension/dist/ only
## [6.26.4] - 2026-03-18

### Fixed
- npm package now actually includes web-app/dist/ -- .npmignore had `**/dist/` which excluded it despite package.json files array including it
## [6.26.3] - 2026-03-18

### Fixed
- Security: path traversal vulnerability in SPA catch-all route -- now uses realpath() + containment check (found by review council)
- Dashboard empty states: quality gates and PRD checklist panels now show clear actionable messages instead of appearing broken when no session has run
## [6.26.2] - 2026-03-18

### Fixed
- Dashboard no longer stops when loki session finishes -- persists for post-session analysis, metrics, and browsing
- Dashboard no longer crashes when idle -- removed orphan watchdog that killed the server when no active session was detected
- Dashboard returns clean "idle" status when no .loki/ directory exists instead of crashing
