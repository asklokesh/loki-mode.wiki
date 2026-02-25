# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [5.58.1] - 2026-02-24

### Fixed
- XSS: escape HTML in dashboard event log, memory browser, task board, and session control
- Signal handler: timestamp-based detection to distinguish Ctrl+C from dashboard crash
- Budget limit: perpetual mode PAUSE auto-clear now respects BUDGET_EXCEEDED signals
- Completion council: severity threshold off-by-one and threshold_reached persistence fix
- Council check interval: guard against zero/negative values (division by zero)
- Memory retrieval: copy dicts before adding _score/_source to prevent state mutation
- Memory schemas: centralized UTC datetime helpers to prevent double-suffix timestamps
- Memory consolidation: deduplicate episodes per error type, fix variable shadowing
- Memory engine: proper ErrorFix deserialization from dict
- Memory namespace: file locking for concurrent registry access
- Memory vector_index: lazy numpy import to avoid hard crash when unavailable
- Memory storage: corrected return type annotations (dict, not object)
- MCP server: thread-safe tool call timing, monotonic task IDs, safe_path_join
- MCP server: fix in-progress vs in_progress status string mismatch
- Dashboard migration engine: JSON decode error handling, safe dict in gate validation
- Dashboard control: atomic write for session status, bounded log line count
- Loki CLI: array-based uvicorn args (fixes TLS cert path quoting)
- Loki CLI: improved path traversal check, find -exec replacing xargs
- Loki CLI: unknown provider fallthrough with error message
- Gemini provider: separate stderr capture to avoid polluting stdout
- App runner: handle IP-bound port formats in Docker Compose detection
- PRD checklist: adjusted failing count to exclude waived items
- WebSocket reconnect: exponential backoff with max 20 attempts
- Event bus (TypeScript): file-based locking for concurrent writes
- CLAUDE.md: updated line numbers, SKILL.md count, KG path

## [5.58.0] - 2026-02-25

### Added
- Per-iteration checkpoints: state snapshots after every successful and failed iteration
- Session checkpoint count logged at session end
- Codebase Knowledge Graph: peer-reviewed architecture reference in CLAUDE.md and memory
- Dashboard crash handler with silent auto-restart (max 3 attempts per session)
- PAUSE auto-clear notification in perpetual mode

### Fixed
- Autonomous pause bug: perpetual mode no longer pauses and waits for Enter on dashboard crash
- Checkpoint mode defers pause to next checkpoint boundary instead of blocking immediately
- Double-Ctrl+C escape now works correctly in perpetual/checkpoint modes (INTERRUPT_COUNT preserved)
- Child process signals (dashboard exit) no longer trigger interrupt handler

## [5.57.1] - 2026-02-25

### Fixed
- Migrate: PYTHONPATH not set for Python module resolution across working directories
- Migrate: `start_phase()` crash when phase already in_progress (now idempotent)
- Migrate: Phase stubs replaced with real Claude/Codex/Gemini invocation logic
- Migrate: Phase gate artifact validation before advancing (prevents silent failures)
- Migrate: Fixed bare `except: pass` to `except Exception: pass` in stream-json parser
- Migrate: PYTHONPATH fallback uses `.` instead of undefined `$SCRIPT_DIR`

## [5.57.0] - 2026-02-24

### Added
- Remote Control: `loki remote` command starts Claude Code Remote Control sessions
- Connect from phone, tablet, or browser via claude.ai/code with Loki Mode pre-loaded
- Supports --verbose, --sandbox, --no-sandbox flags and optional PRD file
- Claude Pro/Max plan required; automatic provider validation
- Dashboard auto-starts in background for remote access
- Alias `loki rc` for quick access

## [5.56.2] - 2026-02-24

### Fixed
- Analytics: CSS shadow fallback for undefined --loki-glass-shadow variable
- Analytics: race condition guard (_loading flag) on concurrent _loadData() calls
- Analytics: time range filter scoped to Velocity tab only (was misleading on Tools tab)
- Analytics: iterPerHour formula corrected to (N-1)/span for accurate rate calculation
- Analytics: heatmap uses local timezone dates instead of UTC (fixes day-shift for non-UTC users)
- Analytics: heatmap month label column alignment (weekCol off-by-one)
- Analytics: _fetchActivity() timeout via AbortController (prevents indefinite hangs)
- App Runner: host-bound port parsing for 127.0.0.1:port:port format
- App Runner: macOS process cleanup via pkill fallback (setsid unavailable)
- App Runner: IS_DOCKER flag reset on re-init prevents stale Docker detection
- App Runner: docker compose fallback filters running containers only
- App Runner: health.json validation before embedding in state.json
- App Runner: status parameter JSON-escaped in _write_app_state
- Build: analytics added to bare-key keyboard shortcut sections array

### Improved
- Docker Hub documentation rewritten with accurate defaults and complete reference

## [5.56.1] - 2026-02-24

### Fixed
- App Runner: port detection broken on macOS BSD sed, replaced with grep/cut pipeline
- App Runner: docker compose up -d PID tracking fundamentally broken, added container-aware health checks
- App Runner: port field in detection.json/state.json could contain raw YAML garbage, added numeric validation
- Dashboard: uptime showed stale values when app status was stopped/failed

## [5.56.0] - 2026-02-24

### Added
- Cross-provider analytics dashboard - activity heatmap, tool usage breakdown, velocity metrics, and provider comparison

## [5.55.1] - 2026-02-24

### Fixed
- Secret scan grep pipeline failing under `set -euo pipefail` in `loki migrate`
- Integrity audit workflow: helm chart path `loki-mode` -> `autonomi`
- Integrity audit workflow: setup/install steps missing `if: always()` causing cascading skips
- Integrity audit workflow: missing `pytest-asyncio` and dashboard Python deps
- Integrity audit workflow: shell tests missing `continue-on-error` (matches test.yml)
- Wiki sync workflow: outdated Claude model `claude-sonnet-4-5` -> `claude-sonnet-4-6`
- SDK versions stuck at 0.1.0 synced to 5.55.0

## [5.55.0] - 2026-02-24

### Added
- `loki migrate` command - enterprise code transformation engine
- 4-phase migration pipeline: Understand > Guardrail > Migrate > Verify
- MigrationPipeline with phase gates, thread-safe state management, atomic writes
- 5 migration-specific agent definitions (archaeologist, characterization tester, seam detector, planner, reviewer)
- 8 REST API endpoints under /api/migration/ with auth and rate limiting
- Dashboard migration view with phase progress and feature tracking
- Migration manifest, feature list, migration plan, and seams as JSON artifacts

### Fixed
- Weekly integrity audit workflow skipping all checks (#45)

## [5.54.0] - 2026-02-24

### Added
- Activity Logger: JSONL append-only log with 10MB rotation, thread-safe reads/writes
- Session Diff API: /api/session-diff returns structured change summary since timestamp
- Session Resume dashboard card on Overview page
- Failure Extractor: parses session logs for timeout, verification, retry, and error patterns
- Prompt Optimizer: versioned prompt storage with atomic writes, hot-reload support
- `loki optimize` CLI command for prompt optimization from failure analysis
- Rigour Quality Gate Integration: optional OWASP-compliant scanning in RARV Verify step
- Industry compliance presets: `loki start --compliance healthcare|fintech|government`
- `loki audit scan` CLI command with `--preset` and `--export` flags
- Quality Score dashboard page with sparkline trend, category breakdown, and grade badge
- Prompt Optimizer dashboard component with version tracking
- 10 new API endpoints: activity, session-diff, failures, prompt-versions, prompt-optimize, quality-score, quality-score/history, quality-scan, quality-report

### Fixed
- 50 bugs found and fixed via council review across all new files
- Thread safety: atomic file writes, lock coverage for read/write cycles
- Server stability: lazy-init imports, sync/async correctness, rate limiting on all routes
