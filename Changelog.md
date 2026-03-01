# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [6.5.0] - 2026-02-28

### Security Fixes
- **CRITICAL: Command injection in swarm hooks** - `swarm/patterns.py` used `shell=True` with untrusted hook strings; replaced with `shlex.split()` + `shell=False`
- **HIGH: Shell injection via issue title** - `loki run` nohup detached mode interpolated `$title` inside `bash -c` string; replaced with temp script file + environment variables
- **HIGH: Path traversal in dashboard** - `get_episode`/`get_skill` endpoints lacked path validation; added `realpath()` + prefix check
- **CRITICAL: bash 3.2 incompatibility** - `declare -A` in `sandbox.sh` and `declare -g` in `migration-hooks.sh` required bash 4+; replaced with function lookups and `printf -v`

### Fixed
- **Duplicate session launch** - `loki run 52 -d` called twice now detects and rejects if session already running
- **Status display threshold** - `loki status` now shows session info when 1+ sessions are running (was >1)
- **Triple --parallel flag** - `loki run --ship -d` no longer passes `--parallel` three times
- **PIPESTATUS capture** - Both `autonomy/loki` and `autonomy/run.sh` now correctly capture pipeline exit codes under `set -e`
- **Hardcoded .loki/ paths** - `run.sh` double-interrupt handler and `main()` cleanup now use `$TARGET_DIR`
- **Migration verify gate** - No longer passes when `migration-plan.json` is missing (was `-1 > 0 = false`)
- **Migration hook guard** - `hook_on_agent_stop` now blocks when `LOKI_FEATURES_PATH` is unset
- **Memory deserialization** - `_dict_to_episode/pattern/skill` now preserves `importance`, `last_accessed`, `access_count` fields
- **Memory chunk_fixed** - No longer infinite loops when `overlap >= max_size`
- **Memory embed_batch** - No longer returns all zeros when caching disabled
- **Memory storage** - `_load_json` no longer crashes on corrupted JSON files
- **Token economics ratio** - `get_ratio()` returns sentinel 999.99 (not 0.0) when reads=0 with discoveries>0
- **UTC conversion** - `_to_utc_isoformat` now actually converts non-UTC timezone-aware datetimes
- **MCP server** - `loki_start_project` PRD path validation no longer rejects valid paths
- **MCP server** - `MemoryEngine` no longer receives string as `storage` parameter
- **MCP server** - Pattern IDs now include UUID suffix to prevent sub-second collisions
- **Swarm scoring** - `_score_candidate` load_factor uses diminishing returns (never reaches zero)
- **Swarm voting** - `VotingPattern` no longer reports `unanimous=True` with zero votes
- **Message bus** - `PubSubMessageBus.publish` releases lock before invoking handlers (prevents deadlock)
- **Dashboard** - `get_status()` handles corrupted PID files without ValueError
- **Dashboard** - `update_progress()` preserves `## Session:` prefix when truncating to 50 entries
- **Dashboard** - Unbounded limit parameters capped at 1000 across 9 endpoints
- **JSON escaping** - `events/emit.sh` now escapes newlines instead of deleting them
- **Telemetry** - Payload built with Python `json.dumps()` instead of string interpolation
- **Arithmetic** - `((channels_notified++))` replaced with `$((... + 1))` to avoid `set -e` crash

### Changed
- **Documentation accuracy** - Updated all 15 function line numbers, 10 file line counts, command count (74), tool count (15), reference count (20), template count (13) in CLAUDE.md
- **Version sync** - README.md and docker-compose.yml updated from stale v6.2.1

## [6.4.0] - 2026-02-27

### Added
- **Concurrent sessions** - Multiple `loki run` commands can execute in parallel
  - Per-session PID/lock files under `.loki/sessions/<issue-id>/`
  - `loki run 52 --ship -d` and `loki run 54 --ship -d` no longer block each other
  - `LOKI_SESSION_ID` environment variable propagated through detached mode
- **`loki stop <session-id>`** - Stop a specific session without affecting others
  - `loki stop 52` stops only session #52
  - `loki stop` (no args) stops all running sessions
  - `loki stop --help` for usage
- **`loki status` shows all active sessions** - Displays count, session IDs, and PIDs when multiple sessions are running
- **`list_running_sessions()` helper** - Enumerates global, per-session, and legacy PID files
- **Dashboard concurrent session support** - `GET /api/status` returns `sessions` array with `SessionInfo` objects (session_id, pid, status, log_file)
- **`SessionInfo` model** in dashboard for per-session metadata
- **18 concurrent session tests** (`tests/test-concurrent-sessions.sh`)

### Changed
- `run.sh` session lock is now session-scoped when `LOKI_SESSION_ID` is set
- `init_loki_dir()` cleanup is session-aware (only cleans own session's stale files)
- All 3 cleanup paths (STOP signal, double Ctrl+C, normal exit) clean per-session PID
- Background mode writes PID to session-scoped file
- `_kill_pid()` and `_stop_session_by_id()` extracted as reusable helpers

## [6.3.1] - 2026-02-26

### Fixed
- Rebuild dashboard frontend (missed in v6.3.0 release workflow)
- Ran Opus feedback loop to verify all 17 v6.3.0 feature claims (all verified)
- Ran Playwright E2E tests (9 passed)
- Add conftest.py to legacy-checkout-app fixture to exclude from root pytest collection

## [6.3.0] - 2026-02-26

### Added

#### Track A: Migration Engine V2 Hardening
- **Deterministic migration hooks engine** (`autonomy/hooks/migration-hooks.sh`)
  - `hook_post_file_edit`: runs tests after every file change, blocks and rolls back on failure
  - `hook_post_step`: validates step completion claims mechanically
  - `hook_pre_phase_gate`: blocks phase transitions if requirements not met
  - `hook_on_agent_stop`: prevents premature victory if features still failing
  - Hooks are shell scripts. Agent cannot override them.
  - YAML config via `.loki/migration-hooks.yaml` (safe read/declare, no eval)
- **JSON schema validation** for migration artifacts (`schemas/`)
  - Structural fallback when jsonschema library not installed
  - Validates features.json, migration-plan.json, seams.json, manifest.json
  - Catches: missing fields, duplicate IDs, out-of-range values, dangling refs
- **MIGRATION.md index file** (OpenAI AGENTS.md pattern adapted for migrations)
- **progress.md context window bridging** (Anthropic long-running agent pattern)
- **Test fixture**: `tests/fixtures/legacy-checkout-app/`
  - 4 known edge-case behaviors for characterization testing
  - Sparse test coverage (realistic legacy codebase scenario)
- **14 migration engine tests** (`tests/test-migration-v2.sh`)

#### Track B: Platform Infrastructure
- **Cluster lifecycle hooks** (`ClusterLifecycleHooks` in swarm/patterns.py)
  - 5 hook points: pre_run, post_validation, on_rejection, on_completion, on_failure
  - Shell command and Python callable support
  - Configurable per cluster template via `hooks` key
  - LOKI_CLUSTER_* env vars passed to shell hooks
- **Dynamic agent spawning** (`SwarmCoordinator.spawn_agent/despawn_agent`)
  - Topology validation before spawn
  - Hard cap enforcement (max_agents, default 20)
  - Only dynamically spawned agents can be despawned
- **SQLite queryable state layer** (`state/sqlite_backend.py`)
  - Secondary mirror of file-based state (file state remains authoritative)
  - events, messages, checkpoints tables with indexes
  - Wildcard topic queries (GLOB matching)
  - File permissions set to 0o600
- **`loki state` CLI** for debugging and inspection
  - `loki state db` - print SQLite database path
  - `loki state query events/messages/checkpoints` with filters
- **Crash recovery with named cluster IDs**
  - `loki cluster run <name> --cluster-id <id> --resume`
  - State checkpointed to SQLite for recovery
- **14 platform infrastructure tests** (`tests/test-platform-infra.sh`)

## [6.2.1] - 2026-02-26

### Fixed
- **CRITICAL**: Remove `eval echo` command injection on user-supplied `--mount` paths in sandbox.sh
- **CRITICAL**: Fix `PROJECT_DIR` injection into inline Python string in sandbox.sh
- Restrict SSH Docker preset to `known_hosts` only (was mounting entire `~/.ssh` with private keys)
- Add thread safety (`threading.Lock`) to `PubSubMessageBus` for concurrent agent use
- Fix `--ship -d` combination silently skipping PR creation and auto-merge
- Fix `gh issue close` running unconditionally even when PR merge fails
- Fix ChromaDB stale connection cached permanently with no reconnection
- Add deduplication to BMAD task queue to prevent duplicates on crash-restart
- Replace `head -c` JSON truncation with valid-JSON-boundary truncation for BMAD tasks
- Fix `PubSubMessageBus` double delivery when publishing to wildcard topic patterns
- Fix subscription ID collisions after unsubscribe + resubscribe cycles
- Fix `inputDocuments` string values joined char-by-char instead of as single item
- Fix PRD analyzer feature count including all bullets globally (not just feature section)
- Remove duplicate `Non-Functional Requirements` heading pattern inflating deployment + security scores
- Fix BMAD error message showing empty path after failed directory resolution
- Fix PRD generated twice in detach mode (wasted LLM call)
- Fix `cluster run` conflating Python import errors with template validation failures
- Remove redundant `sys.path.insert` in cluster validate
- Add `branch_name` guard for detach mode without explicit `--worktree`
- Add wildcard env var logging when passing `TF_VAR_*` into Docker containers
- Fix word splitting on Docker mount paths containing spaces
- Remove stderr suppression in `populate_bmad_queue` for better error visibility
- Update README.md version from v5.52.4 to current
