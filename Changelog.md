# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [6.2.0] - 2026-02-25

### Added
- Progressive Isolation flags for `loki run`: `--worktree`, `--pr`, `--ship`, `--detach` with cascade logic
- Docker credential mount presets (9 presets: gh, git, ssh, aws, azure, kube, terraform, gcloud, npm)
- `resolve_docker_mounts()` function with env var passthrough and wildcard support
- `--mount` and `--no-mounts` flags for `loki sandbox`
- `PubSubMessageBus` class with wildcard topic matching for custom agent topologies
- `TopologyValidator` class with 5 validation checks (orphans, dead publishers, self-loops, missing start/terminal)
- 4 cluster workflow templates: security-review, code-review, performance-audit, refactoring
- `loki cluster` CLI command with list, validate, info, and run subcommands

## [6.1.0] - 2026-02-25

### Added
- BMAD Method integration for structured requirements pipeline
  - `autonomy/bmad-adapter.py` -- discovers and normalizes BMAD output artifacts (PRD, architecture, epics)
  - `--bmad-project <path>` flag for `loki start` -- loads BMAD artifacts as structured input
  - Enhanced `prd-analyzer.py` with BMAD-specific heading/content patterns and `--architecture` flag
  - BMAD artifact chain validation (FR coverage, workflow completeness, missing artifact detection)
  - BMAD context injection into `build_prompt()` (architecture decisions, epic/story tasks)
  - Automatic task queue population from BMAD epic/story breakdown
- BMAD integration test suite (`tests/test-bmad-integration.sh` -- 25 tests)
- Test fixtures for complete, incomplete, and non-BMAD projects (`tests/fixtures/bmad*/`)
- Architecture documentation: validation report, epic breakdown, council analysis, adversarial review

### Security
- Path traversal protection for BMAD config.json outputDir
- Atomic file writes in BMAD adapter (tempfile + os.replace pattern)
- Safe file reading with size limits (10MB) and encoding safety (errors="replace")
- Size-limited BMAD context injection in build_prompt() (prevents context window overflow)
- Fixed inline Python injection risk in test scripts (use sys.argv instead of string interpolation)

## [6.0.0] - 2026-02-25

### BREAKING
- `loki issue` is now deprecated in favor of `loki run` (still works with deprecation warning)
- Blind validation enabled by default in completion council (validators no longer see iteration/convergence context)

### Added
- `loki run <issue>` - New primary entry point for issue-driven engineering
  - Supports GitHub, GitLab, Jira, and Azure DevOps issues
  - Auto-detects issue provider from URL/reference format
  - Generates PRD and starts execution in one command
- Dynamic model resolution via `resolve_model_for_tier()` in all providers
  - Capability aliases: "best", "balanced", "cheap" map to planning/development/fast
  - `LOKI_MAX_TIER` config caps model cost (e.g., maxTier=sonnet prevents opus usage)
- Issue provider abstraction (`autonomy/issue-providers.sh`)
  - GitHub (gh CLI), GitLab (glab CLI), Jira (REST API), Azure DevOps (az CLI)
  - Normalized JSON output across all providers
- `loki watch [interval]` - Live TUI session monitor with real-time status
- `loki export <format>` - Export session data in json, markdown, csv, or timeline formats
- `loki config set/get` - Programmatic configuration management
  - Settable keys: maxTier, model.*, provider, issue.provider, blind_validation, adversarial_testing, spawn_timeout, spawn_retries, notify.*, budget
  - JSON config store at `.loki/config/settings.json`
- Adversarial testing for Standard+ complexity tiers (`run_adversarial_testing()` in run.sh)
  - Spawns adversarial agent that tries to break the implementation
  - Blocks on critical attack vectors; configurable via `LOKI_ADVERSARIAL_TESTING`
- Provider spawn timeout with retry logic (`invoke_with_timeout()` in run.sh)
  - Default: 120s timeout, 2 retries
  - Configurable via `LOKI_SPAWN_TIMEOUT` and `LOKI_SPAWN_RETRIES`
- Knowledge graph integration in run.sh
  - `enrich_from_knowledge_graph()` adds cross-project patterns to prompt context
  - `store_to_knowledge_graph()` saves patterns after successful iterations
- CANNOT_VALIDATE vote option in completion council
  - Validators can explicitly signal insufficient evidence
  - Treated as REJECT (conservative default)
- 64-test v6 feature test suite (`tests/test-v6-features.sh`)

### Changed
- `get_provider_tier_param()` now delegates to `resolve_model_for_tier()` when available
- Completion council evidence strips convergence data in blind mode (prevents bias)
- Help text updated with v6.0.0 commands and examples
- Config show now displays v6.0.0 settings (maxTier, blind_validation, adversarial_testing, etc.)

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
