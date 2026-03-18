# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [6.27.0] - 2026-03-18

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

## [6.26.1] - 2026-03-18

### Fixed
- `loki web` now works correctly: web app is served by the dashboard FastAPI server on port 57374 instead of a separate static file server that could not proxy API calls
- Added web-app/dist/ to npm package files so the web app is included in global installs
- Web app SPA catch-all route serves index.html for client-side routing

## [6.25.2] - 2026-03-18

### Fixed
- Added missing `loki web` CLI command -- v6.25.0 shipped the web app but the CLI command to launch it was not included
- `loki web` serves the built web app, auto-starts the dashboard API, opens browser
- Subcommands: start (default), stop, status. Options: --port, --no-open, --no-api
## [6.26.0] - 2026-03-18

### Added
- `loki web` CLI command: serves the web app, auto-starts dashboard API, opens browser
  - Subcommands: start (default), stop, status. Options: --port, --no-open, --no-api
- Web App: File Browser with recursive tree view, expand/collapse, file content preview
- Web App: Memory Viewer with episodic/semantic/skills stat cards, token usage progress bar
- Web App: Quality Gates Panel with 9-gate status display, progress bar, expandable details
- API client: `/api/files` and `/api/files/content` endpoints for file tree browsing
- App layout: 4-section dashboard with bottom row for File Browser and Memory Viewer
- Production build: 223KB JS (68KB gzipped) + 16KB CSS (4KB gzipped) -- 10 components total

## [6.25.1] - 2026-03-18

### Fixed
- Dashboard: graceful empty state handling for short/sequential sessions (#54)
- Overview cards show context-aware messages (Waiting/Pending/Not started) based on session status
- RARV timeline shows placeholder visualization instead of bare "no data" message
- Quality gates display all 9 planned gates in pending state before first review
- Timeline API returns empty response instead of 404 for missing runs
- Sequential sessions show "Sequential" for agents and "Inline" for tasks

## [6.25.0] - 2026-03-18

### Added
- Loki Web App: Replit-like web UI for visual PRD-to-code workflow
- PRD Input panel with template selector (13 templates) and provider picker
- Agent Dashboard with live status, color-coded agent cards, phase indicators
- RARV Phase Visualizer with SVG circular animation and iteration counter
- Terminal Output with color-coded log levels, auto-scroll, timestamp formatting
- Control Bar with phase, complexity, model tier, task count, uptime display
- WebSocket + REST API integration with auto-reconnect and polling hooks
- Vite + React 19 + TypeScript + Tailwind, matches autonomi.dev design system exactly
- Production build: 214KB JS (66KB gzipped) + 15KB CSS (4KB gzipped)

## [6.24.0] - 2026-03-18

### Added
- `loki test` command: AI-powered test generation for any language/framework
- Auto-detects language (JavaScript, TypeScript, Python, Go, Rust, Java, Ruby, Shell)
- Auto-detects test framework (jest, vitest, mocha, pytest, go-test, cargo-test, junit, rspec, bats)
- Extracts testable constructs (functions, classes, exports) and generates test skeletons
- Source selection: --file (single file), --dir (directory), --changed (git diff, default)
- Test framework override: --format (force specific framework)
- Coverage targeting: --coverage (default 80%)
- Dry-run mode: --dry-run (preview without writing)
- JSON output: --json (machine-readable for CI integration)
- Custom output directory: --output
- Works without API keys -- generates templates/skeletons locally
- Exit codes: 0=success, 1=no testable files, 2=error
- Test suite: tests/test-test-command.sh with 15 tests

## [6.23.0] - 2026-03-18

### Added
- VSCode extension: added 4 new commands to command palette and quick pick menu
  - "Analyze PRD Complexity (loki plan)" -- opens file picker for PRD, runs loki plan
  - "Review Code Quality (loki review)" -- runs loki review on current workspace
  - "Onboard Project (loki onboard)" -- runs loki onboard in terminal
  - "Run CI Quality Gates (loki ci)" -- runs loki ci on current changes
- All new commands available via Command Palette (Ctrl+Shift+P) and the Loki quick pick menu

## [6.22.0] - 2026-03-18

### Added
- `loki ci` command: CI/CD quality gate integration for GitHub Actions, GitLab CI, Jenkins, CircleCI
- Auto-detects CI environment from standard env vars (GITHUB_ACTIONS, GITLAB_CI, JENKINS_URL, CIRCLECI)
- PR diff review with static analysis, security scanning, and anti-pattern detection
- Test suggestions for changed files (--test-suggest) with language-aware test path generation
- Output formats: json (machine-parseable), markdown (terminal), github (PR comments)
- GitHub PR comment posting via --github-comment (requires GITHUB_TOKEN)
- Configurable failure thresholds via --fail-on (critical, high, medium, low)
- Exit codes: 0=pass, 1=threshold exceeded, 2=error
- Example GitHub Actions workflow: .github/workflows/loki-ci-example.yml
- Test suite: tests/test-ci-command.sh with 14 tests
- Reuses quality gate logic from loki review (shellcheck, eslint, security patterns)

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
