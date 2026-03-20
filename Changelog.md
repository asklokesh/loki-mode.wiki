# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [6.38.5] - 2026-03-19

### Fixed
- `loki web` start/stop/status lifecycle fully robust: start auto-kills orphaned processes blocking the port instead of erroring with "Port already in use"; stop kills processes by port when PID file is missing; status detects orphan processes via port check and shows their PID with cleanup instructions
- All `loki web` subcommands return exit code 0 on success (was returning 1 from lsof/rm failures under set -e)

## [6.38.4] - 2026-03-19

### Fixed
- Purple Lab: file content viewer now works for past sessions -- new `GET /api/sessions/{id}/file?path=` endpoint reads files from completed project directories with path traversal protection (previously only worked during active sessions, returning 400 for past builds)
- Purple Lab: ProjectWorkspace uses session-scoped file endpoint so clicking files in the file tree actually loads content
- Purple Lab: terminal output contained in fixed-height scrollable window (was growing infinitely, pushing page content down)
- Purple Lab: error boundaries wrap all monitoring panels -- component crashes show retry button instead of blanking entire app
- Purple Lab: session state persisted to sessionStorage -- page refresh during active build no longer flashes landing page
- Purple Lab: null guards on agent type and phase toLowerCase calls (fixes TypeError crash when agents have undefined type)

### Added
- ProjectWorkspace component: full IDE-like view with file tree sidebar, code viewer, and HTML preview iframe
- "View Project" primary CTA button after build completes -- opens ProjectWorkspace with file browser
- ErrorBoundary component with retry button for graceful crash recovery

## [6.38.3] - 2026-03-19

### Added
- Project Workspace: full-screen file browser and HTML preview panel after a build completes
- "View Project -- Browse Files and Preview" CTA button appears post-build in the dashboard
- File tree with recursive expand/collapse, language-specific icons, file size display
- Code viewer with language-based syntax coloring (20+ extensions supported)
- Live HTML preview panel with sandboxed iframe for web projects
- Auto-loads index.html preview on workspace open when present in project output

## [6.38.2] - 2026-03-19

### Fixed
- fix: auto-recreate /opt/homebrew/bin symlinks on macOS after Node version upgrade (postinstall)

## [6.38.1] - 2026-03-19

### Fixed
- CI failure: test_api_v2.py seed_project fixture and test_tenants.py backward-compat tests missing tenant_id (NOT NULL constraint added in v6.37.8)
- Removed stale backward-compatibility tests that tested tenant_id=None (behavior removed in v6.37.8); replaced with tests that verify tenant isolation

## [6.38.0] - 2026-03-19

### Fixed
- CI failure on Python 3.13: tests/test_runs.py fixtures missing tenant_id (NOT NULL constraint added in v6.37.8)

## [6.37.9] - 2026-03-19

### Fixed
- Web App: file browser TreeNode lazy-renders children in chunks of 100 with "show more" button, preventing browser freeze on directories with 1000+ files (#120)
- Dashboard: Project.tenant_id changed from nullable to non-nullable with DB constraint, preventing orphaned projects without a tenant (#112)
- Dashboard: cost calculations use round() to 6 decimal places (was 4), fixing float precision loss above ~$100K (#111)

## [6.37.8] - 2026-03-19

### Fixed
- Web App: file browser TreeNode starts collapsed by default, lazy-rendering children only when expanded to prevent browser freeze on large trees (#120)
- Dashboard: tenant_id is now required in ProjectCreate schema, preventing orphaned projects without a tenant (#112)
- Dashboard: cost calculation uses round() to 4 decimal places throughout, fixing float precision loss for large amounts (#111)

## [6.37.7] - 2026-03-19

### Fixed
- CLI: agent list/info Python heredoc passes types_file via env var instead of shell interpolation (#64)
- CLI: telemetry stop/start commands for persistent opt-out across sessions via ~/.loki/config (#77)
- CLI: completions updated with telemetry and agent subcommands for both bash and zsh (#80)
- CLI: cmd_voice replaced with stub pointing to tracking issue (#85)
- Dashboard: pause/resume API returns 503 when loki process is not running or does not respond within 5s (#94)
- Orchestrator: run.sh respects persistent TELEMETRY_DISABLED from ~/.loki/config on startup (#77)

## [6.37.6] - 2026-03-19

### Fixed
- CLI: cmd_explain --json validates jq is available before processing (#71)
- CLI: cmd_stop with session ID prints success/failure feedback (#63)
- CLI: loki watch rejects decimal and octal interval/debounce values (#61)
- CLI: web --port validates port availability before binding (#73)
- CLI: cmd_remote checks ~/.ssh directory exists before launching (#79)
- Orchestrator: completion-council warns on invalid COUNCIL_CHECK_INTERVAL instead of silently overriding (#83)

## [6.37.5] - 2026-03-19

### Fixed
- CLI: watch PRD auto-detect now verifies file is readable before proceeding (#67)
- CLI: config set rejects invalid budget values (negative, zero, non-numeric) (#68)
- CLI: agent run captures subagent exit code and surfaces non-zero as failure (#72)
- Orchestrator: detect_complexity checks PRD content length and section count, not just file count (#74)
- CLI: loki metrics clears stale data from prior sessions at run start (#75)
- CLI: cmd_pause warns when session is running in perpetual mode where PAUSE is ignored (#84)

## [6.37.4] - 2026-03-19

### Security
- OIDC JWT: reject tokens when PyJWT is not installed unless explicitly opted in via LOKI_OIDC_SKIP_SIGNATURE_VERIFY (#86)
- Dashboard: TaskCreate.title and ProjectCreate.name strip/reject control characters (#110)
- Dashboard: TaskMove validates status transitions via state machine, rejects invalid transitions with 422 (#95)
- Dashboard: subtask creation detects circular parent references, rejects with 422 (#96)

### Fixed
- Dashboard: WebSocket rate limiter uses per-connection uuid4 key when client IP is unavailable (#90)
- Dashboard: rate limiter evicts by last-access time instead of creation time for proper LRU behavior (#99, #100)
- Dashboard: episode listing uses heapq.nlargest to avoid sorting all files before paginating (#93)
- Dashboard: project listing uses batch task count query instead of N+1 selectinload, adds limit/offset pagination (#103)
- Dashboard: registry sync wrapped with asyncio.wait_for 30s timeout (#105)
- Dashboard: concurrent .loki/ JSON reads retry once on JSONDecodeError with 100ms backoff (#88)
- Dashboard: log file reading uses errors='replace' for non-UTF-8 content (#91)
- Dashboard: missing index.html returns 503 JSON error instead of 200 HTML (#92)
- Shell: diff_content written with printf instead of echo to prevent variable expansion (#78)
- CLI: council report handles corrupted state.json with friendly error message (#76)
- CLI: migrate start validates prerequisite phase artifacts exist before running (#81)

## [6.37.3] - 2026-03-19

### Fixed
- Dashboard: token validation now iterates all tokens before returning match, preventing timing side-channel that leaked token count (#98)
- Dashboard: token file permissions enforced on every write via explicit `os.chmod(0o600)`, not just on file creation (#97)
- Dashboard: audit query endpoints now require `audit` scope via `require_scope` dependency (#104)
- Purple Lab: plan endpoint subprocess is explicitly killed on timeout to prevent orphaned processes (#116)
- Purple Lab: WebSocket state push sends only incremental log deltas (new lines since last push) instead of full buffer every 2 seconds (#118)
- Purple Lab: WebSocket idle connections time out after two consecutive missed pings (120s), freeing server resources (#102)
- Dashboard UI: log stream fetch and standalone requests include CORS credentials for remote/authenticated deployments (#107)
- Dashboard UI: session control buttons (pause/resume/stop) wait for API response before updating state, preventing false success display (#106)

## [6.37.2] - 2026-03-19

### Fixed
- Purple Lab: model tier display now uses actual RARV iteration mapping instead of heuristic model name matching (#140)
- Purple Lab: file content errors show specific error messages with retry button instead of generic text (#121)
- Purple Lab: removed stale hardcoded template fallback list, shows user warning when templates fail to load (#119)
- Purple Lab: plan output parsing tries JSON first, falls back to tighter regex with ANSI stripping (#117)
- Dashboard: API client error handler safely parses non-JSON error responses (HTML, plain text) (#109)
- Dashboard: overview component uses AbortController to cancel stale requests on unmount/re-render (#108)

## [6.37.1] - 2026-03-19

### Fixed
- Security: macOS /tmp symlink bypassed onboard path traversal check -- now uses Path.relative_to() with resolved paths (#137)
- Windows: start_new_session and os.killpg are Unix-only -- added platform-guarded process group handling (#124)
- Terminal: log lines lost when switching from WebSocket to HTTP polling -- now merges with dedup instead of replacing (#122)
- PRD editor: no unsaved content warning on page close -- added beforeunload handler and localStorage auto-save (#123)
- Codex: CODEX_MODEL_REASONING_EFFORT renamed to LOKI_CODEX_REASONING_EFFORT with backward compat (#139)

