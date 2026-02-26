# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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
- Update docker-compose.yml version comment to v6.2.1
- Update INSTALLATION.md "What's New" section from v5.49.1 to v6.2.x
- Correct `parse_frontmatter()` docstring to say flow-style lists only (not block)
- Remove redundant `int()` on CHROMA_PORT in MCP server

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
