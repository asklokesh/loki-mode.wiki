# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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

## [6.37.0] - 2026-03-19

### Changed
- Added Contributor License Agreement (CLA.md) requirement for all external contributions
- Added CLA Assistant GitHub Action workflow (.github/workflows/cla.yml) for automated CLA checking on PRs
- Updated PR template with CLA acknowledgment checkbox
- Tracked pending CLA signatures for 2 external contributors (@ziadsawalha PR #11, @jpreyesm03 commit 6b677c3)

### Security
- Dashboard: OIDC JWT authentication, PID race condition fix, WebSocket broadcast hardening (#144)

### Fixed
- CLI: `loki export json` and `loki export timeline` now check for jq upfront with a helpful install message instead of silently failing (#138)
- Events: `EventBus` now cleans up background threads on destruction via `__del__`, `close()`, and context manager support (#133)
- Events: processed event ID set is now pruned before disk write, preventing unbounded growth when disk writes fail (#132)
- Purple Lab: session detail regex now accepts project names with dots (e.g., `project-1.0`) (#136)
- Memory: `evaluate_thresholds()` now logs a warning when a threshold metric is missing instead of silently skipping it (#128)
- Purple Lab: API URLs no longer hardcoded to localhost -- derived from `window.location.origin` for remote deployments (#114)
- Purple Lab: WebSocket disconnect now clears stale state, forcing fallback to HTTP polling (#113)
- MCP: `validate_path()` now checks intermediate symlink targets in chain to prevent escapes through multi-hop symlinks (#131)
- MCP: `loki_start_project` PRD path now validated with `validate_path()` to prevent path traversal (#131)
- Memory: namespace validation uses allowlist (alphanumeric, hyphen, underscore) in `MemoryStorage`, `with_namespace()`, and `NamespaceManager` to block path traversal (#127)
- Memory: `_cleanup_stale_locks()` uses elapsed-time comparison instead of wall-clock datetime, preventing breakage on clock skew (#126)
- Dashboard: `broadcast()` iterates over `list(active_connections)` to prevent modification during iteration (#101)
- Dashboard: JSON reads from `.loki/` catch `OSError` alongside `JSONDecodeError` for concurrent write resilience (#88)
- Orchestrator: adversarial prompt heredoc uses quoted delimiter to prevent shell variable expansion in diff content (#78)
- CLI: `loki web --port` validates port is numeric and within 1-65535 range before binding (#73)

## [6.36.6] - 2026-03-19

### Fixed
- CI: `loki ci --pr --github-comment --format github` no longer fails with `unbound variable: report_timestamp_` -- trailing underscore typo fixed in `autonomy/loki` line 16742 (#145)

### Changed
- License transitioned from MIT to Business Source License 1.1 (BSL 1.1)
- Free for personal, internal, academic, and non-commercial use
- Commercial use that competes with Loki Mode requires a separate license from Autonomi, Inc.
- Each version automatically converts to Apache License 2.0 four years after release (Change Date: March 19, 2030)
- Updated license references across all distribution channels: package.json, vscode-extension, Python SDK (pyproject.toml), TypeScript SDK, README badge and section
- Added LICENSE-CHANGE-NOTICE.md explaining what changed and what is/isn't affected

## [6.36.5] - 2026-03-19

### Fixed
- Memory: `EpisodeCluster.to_dict()` now uses `getattr()` instead of `.get()` for EpisodeTrace dataclass instances in `memory/consolidation.py` (#134)
- MCP: module-level `_state_manager` and `_learning_collector` singletons are now cleaned up via `cleanup_mcp_singletons()` registered with `atexit`, preventing file handle leaks on server restart (#130)
- State: `VersionVector.concurrent_with()` now returns True for identical vectors, matching causality semantics where equal vectors represent independent events with the same knowledge (#129)
- Memory: numpy and sentence-transformers import failures now emit `logging.warning()` in `memory/retrieval.py` and `memory/engine.py` so users know why vector search is degraded (#125)
- Dashboard: `require_scope()` dependency returns `True` instead of `None` when auth is disabled, preventing FastAPI from treating the None return as a valid passthrough for `/api/control/*` endpoints (#87)

## [6.36.4] - 2026-03-19

### Fixed
- Purple Lab: CORS origins are now configurable via `PURPLE_LAB_CORS_ORIGINS` env var (comma-separated list), enabling remote and Docker deployments that were previously blocked by hardcoded localhost-only origins (#135)
- Purple Lab: path traversal protection now uses `Path.relative_to()` instead of `str.startswith()`, preventing the prefix-collision edge case where `/tmp/proj` would incorrectly match `/tmp/projother`; symlink chains that escape the project base are also rejected (#115)

## [6.36.3] - 2026-03-19

### Fixed
- Orchestrator reliability: initialize `file_count` before use to prevent unbound variable errors in run.sh (#66)
- Orchestrator reliability: add guards in `load_ledger_context` to handle missing or malformed ledger files gracefully (#62)
- Orchestrator reliability: PRD conflict resolution no longer overwrites user-specified PRD when a session already exists (#60)
- CLI safety: `require_jq` now returns exit code 1 on failure instead of silently continuing, preventing cascading errors in dependent commands (#57)
- CLI safety: `cmd_init` checks for an active session before initializing and exits cleanly if one exists (#70)
- CLI safety: `--ship` and `--pr` flags now validate git prerequisites (clean working tree, remote set) before proceeding (#69)
- Critical CLI fix: JSON validation runs before merge signal extraction to prevent crashes on malformed provider output (#56)
- Critical CLI fix: `handle_pause` return value is now captured and propagated correctly, preventing silent pause failures (#58)
- Critical CLI fix: `--provider` flag validation rejects unknown provider names with a clear error message instead of falling through to undefined behavior (#82)

## [6.36.2] - 2026-03-19

### Fixed
- Dashboard not refreshing in Claude Code sessions: `_get_loki_dir()` used relative `.loki/` path which resolved to the dashboard server's CWD (loki-mode install dir), not the project directory where `run.sh` writes state. Now resolves via LOKI_DIR env var -> CWD/.loki -> ~/.loki fallback chain.
- Dashboard WebSocket was passive (never pushed `.loki/` state). Added `_push_loki_state_loop()` background task that watches `dashboard-state.json` for changes and broadcasts `status_update` messages every 2s when running (30s idle), transforming raw state to StatusResponse-compatible format.
- Dashboard overview component now connects WebSocket on mount so server-push state updates are received in real-time (supplements existing 5s HTTP polling)

## [6.36.1] - 2026-03-19

### Fixed
- Session history now shows real status (not "Unknown") for past builds -- infers completed/started/in_progress/empty from project contents when session.json is absent
- Past builds in session history are clickable and open a read-only viewer with PRD preview, file tree, and session logs
- Cluster lifecycle hooks now expand `$LOKI_CLUSTER_*` env var references in hook commands -- previously `shell=False` passed literal `$LOKI_CLUSTER_NAME` to `echo` instead of the value (test-platform-infra.sh Test 7)
- Remove null byte from CHANGELOG.md that was causing GitHub to render it as binary

## [6.36.0] - 2026-03-19

### Fixed
- CRITICAL: Stop session now kills the entire process group (catches loki child processes), cancels the reader task, and closes stdout pipes -- previously only killed the parent process leaving orphaned children, leaked file descriptors, and accumulated background tasks across start/stop cycles
- CRITICAL: Race condition on concurrent start requests -- session state mutations now protected by asyncio.Lock preventing double-spawned loki processes
- CRITICAL: Replaced deprecated `asyncio.get_event_loop()` with `asyncio.get_running_loop()` across 6 call sites (Python 3.12+ compatibility)
- CRITICAL: UI screen flashing/blank during state transitions -- HTTP status poll now only runs when WebSocket is disconnected, eliminating stale data that caused `isRunning` to flip and unmount/remount the entire layout
- HIGH: `SessionState.reset()` did not cancel the reader task -- tasks accumulated across start/stop cycles causing memory leaks and open file descriptor exhaustion
- HIGH: `_broadcast()` iterated over mutable `ws_clients` set during send -- concurrent WebSocket disconnects could cause RuntimeError; now iterates over a copy
- HIGH: Stop handler in frontend silently swallowed all errors and unconditionally set `isRunning=false` -- now checks backend response and clears stale WebSocket state on stop
- HIGH: `StatusOverview` and `ControlBar` components returned `null` when status was null during transitions -- caused entire running layout to briefly unmount showing blank screen; now render placeholder values
- HIGH: WebSocket push_task not properly awaited on cancellation -- could leave tasks in undefined state; now awaited with CancelledError handling
- Subprocess now spawned with `start_new_session=True` for clean process group kill on stop

### Added
- `/health` endpoint for load balancer and orchestrator health checks
- WebSocket disconnect indicator already visible in header (verified working)

## [6.35.1] - 2026-03-19

### Fixed
- Python CI test failure: moved `pytest_plugins` from `tests/docker/conftest.py` to top-level `conftest.py` to comply with pytest requirements for non-top-level conftest files
- Added `pytest.ini` to exclude Docker integration tests from default test run (they require a live server and are meant for Docker CI only)
- All 483 Python unit tests now pass across Python 3.10, 3.11, 3.12, 3.13

## [6.35.0] - 2026-03-18

### Added - Purple Lab CLI Feature Integration Complete
- loki plan: Pre-build estimate panel -- shows complexity, cost, iterations, time before confirming start
- loki report: Post-build report generation -- HTML/Markdown shareable reports with full session analysis
- loki share: One-click GitHub Gist sharing from report panel
- Provider panel: Provider switching in UI (Claude, Codex, Gemini) with state unified in Header
- loki metrics: Session metrics tab/button showing iterations, quality gates, tokens, time saved
- Quick mode: Toggle for lightweight 3-iteration builds (vs full RARV cycle)
- Session history: Browse past builds when idle, organized by date with PRD snippet and status
- loki onboard: In-app repository analysis (generates CLAUDE.md from existing code)
- Security: Path traversal protection on onboard endpoint, 1MB PRD size cap on plan/start
- Product: Provider selector unified to single source of truth (Header), all buttons labeled intuitively
- Testing: All 8 features validated via 3-round UAT (Security, Product, Integration reviewers)
- All 23 existing E2E tests still pass (docker compose, local pytest)
