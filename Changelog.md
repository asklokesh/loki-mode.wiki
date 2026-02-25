# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [5.59.0] - 2026-02-25

### Added
- Migrate: dashboard auto-launches during migration with real-time progress monitoring
- Migrate: new `--no-dashboard` flag to disable dashboard during migration
- Migrate: post-migration `migration_docs/` generation with 8 comprehensive documentation files
- Migrate: new `--no-docs` flag to skip documentation generation
- Migrate: seam statistics (high/medium/low breakdown) now returned by `get_progress()` API

### Fixed
- Migrate: `--resume` no longer creates a new migration, correctly loads existing migration directory
- Migrate: dashboard PID cleanup via RETURN trap prevents orphaned processes on error paths
- Migrate: port-finding loop no longer kills unrelated Python processes on occupied ports
- Migrate: `get_progress()` no longer reports "completed" when only some phases are done
- Migrate: `list_migrations()` correctly handles "failed" phase status
- Migrate: `source` and `target` fields now return flat strings instead of dicts (fixes `[object Object]` in UI)
- Migrate: `start_phase()` now allows restarting completed/failed phases for `--resume --phase` use case
- Migrate: `advance_phase()` defensively initializes missing phase keys in manifest
- Migrate: `check_phase_gate()` refactored to single implementation (eliminates duplicate logic drift)
- Migrate: `_atomic_write()` uses `os.replace()` instead of `os.rename()` for cross-filesystem safety
- Migrate: added `status`, `progress_pct`, `updated_at`, `source_path` fields to MigrationManifest dataclass
- Migrate: fixed duplicate step number in understand phase prompt
- Migrate: dashboard log directory creation checks for write permission before launch

## [5.58.2] - 2026-02-25

### Fixed
- Migrate: all dataclass constructors now filter unknown JSON keys (Feature, MigrationPlan, MigrationStep, SeamInfo)
- Migrate: handle wrapped JSON formats (e.g. {"features": [...]}, {"seams": [...]})
- Migrate: made Feature.category, MigrationStep.description/type, and SeamInfo fields optional with defaults
- Migrate: expanded SeamInfo to accept agent-produced fields (name, priority, files, dependencies, complexity)
- Migrate: updated seams.json and migration-plan.json prompts to match dataclass field names
- Migrate: aligned features.json prompt schema with Feature dataclass (category, characterization_test vs name, test_command)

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

