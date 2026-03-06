# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [6.10.0] - 2026-03-06

### Fixed
- Done signals safety valve: agent signaling "done" repeatedly now force-stops after 10 total signals (env: `LOKI_COUNCIL_DONE_SIGNAL_LIMIT`)
- Arithmetic error in completion council: sanitize `grep -ciE` output before arithmetic to prevent bash errors
- PRD scope misclassification: expanded header regex to match 16 section types (module, component, epic, etc.) plus word-count fallback for large PRDs
- Monorepo test runner detection: scan workspace packages for vitest/jest when root package.json has no test runner
- Auto-derive completion promise from PRD: sets promise and switches perpetual->checkpoint mode for PRD-driven work (env: `LOKI_AUTO_COMPLETION_PROMISE`, `LOKI_FORCE_PERPETUAL`)
- Code review gate escalation ladder: auto-clear at 3 failures, escalate at 5, PAUSE at 10 consecutive failures (env: `LOKI_GATE_CLEAR_LIMIT`, `LOKI_GATE_ESCALATE_LIMIT`, `LOKI_GATE_PAUSE_LIMIT`)

## [6.9.0] - 2026-03-06

### Added
- Dashboard task detail modal: click any task to view story, acceptance criteria, context files, and full specification
- Dashboard checkpoint enrichment: checkpoints now show iteration number, provider, phase, git branch, and file count
- Task markdown parser in dashboard API: extracts structured data from queue markdown files (metadata, spec, criteria, context)

### Fixed
- Path traversal hardening: checkpoint listing now validates IDs with `_SAFE_ID_RE` before filesystem access
- XSS hardening: all dynamic values in task board kanban cards now escaped via `_escapeHtml()`
- Removed dead code: unused `PRIORITY_COLORS` constant, redundant `import re`

### Changed
- Checkpoint API normalizes field names from run.sh format (ts/sha/task/iter) to frontend format (created_at/git_sha/message/iteration)

## [6.8.1] - 2026-03-06

### Fixed
- OTEL spans: use custom Span class directly in spans.js instead of tracer (real SDK returns incompatible span objects breaking parent-child hierarchy, status codes, and unique spanId generation)
- `loki provider models` source attribution: single-model providers (aider, cline) no longer falsely report generic tier env vars as source

## [6.8.0] - 2026-03-05

### Added
- Dynamic model configuration: all providers use env var override chains instead of hardcoded model strings
- Claude provider uses aliases (`opus`/`sonnet`/`haiku`) that auto-resolve to latest versions via Claude CLI
- 3-tier env var precedence: provider-specific (`LOKI_CLAUDE_MODEL_PLANNING`) > generic (`LOKI_MODEL_PLANNING`) > default
- `loki provider models` diagnostic command showing resolved model config with source attribution
- `parse_simple_yaml()` now supports `model.planning`, `model.development`, `model.fast` config keys
- Codex/Gemini/Aider/Cline providers support env var overrides (`LOKI_CODEX_MODEL`, `LOKI_GEMINI_MODEL_*`, etc.)

### Changed
- Claude provider stores aliases instead of full model IDs (e.g., `opus` not `claude-opus-4-6`)
- Pricing labels use generic names (`Opus (latest)` instead of `Opus 4.6`)
- Removed all `sed` model-string extraction from `get_provider_tier_param()` and `provider_invoke_with_tier()`
- Aider/Cline providers keep full model strings as last-resort defaults (litellm/own routing needs them)
- All hardcoded model references in `autonomy/run.sh` now chain through provider config variables

## [6.7.1] - 2026-03-04

### Fixed
- Vector search: use python3.12 (not system python3.14) for ML packages (sentence-transformers, numpy)
- Vector search: wire `loki memory search` to actual `MemoryRetrieval.retrieve_by_similarity()` API
- Quality gates: `mkdir -p` for signals directory in `enforce_static_analysis()` and `enforce_test_coverage()`
- Parallel worktree: bash 5 `set -u` unbound variable for empty associative arrays (`declare -A WORKTREE_PIDS=()`)
- Parallel worktree: guard PID lookup with `+x` existence check to prevent unbound errors

## [6.7.0] - 2026-03-04

### Added
- Hard quality gates: `enforce_static_analysis()` and `enforce_test_coverage()` in orchestrator, controlled by `LOKI_HARD_GATES` env var
- `loki audit lint` and `loki audit test` CLI commands for on-demand quality checks
- Gate failure injection into `build_prompt()` so LLM self-corrects on next iteration
- `loki worktree list|merge|clean|status` for parallel worktree management
- Worktree completion signaling (`MERGE_REQUESTED_*` signals) and `merge_worktree()`/`process_pending_merges()` functions
- `loki agent list|info|run|start|review` for 41 agent type dispatch across 8 swarms
- `agents/types.json` with structured agent definitions (engineering, operations, business, data, product, growth, review, orchestration)
- Agent types wired into `run_code_review()` specialist selection via `LOKI_AGENTS_TYPES_FILE`
- `loki memory vectors setup` with Python 3.12 auto-detection for ML package compatibility
- `loki memory search` for keyword-based memory retrieval
- `loki telemetry status|enable|disable` for OpenTelemetry management
- OTEL real SDK integration (`@opentelemetry/sdk-trace-node`) with graceful fallback to custom OTLP exporter
- Doctor integrations section: MCP SDK, numpy, sentence-transformers, ChromaDB, OTEL checks
- Comprehensive E2E test suite: 67 tests across 10 sections (tests/test-e2e-features.sh)

### Fixed
- `loki provider show <name>` now correctly forwards arguments (was ignoring provider name)
- Aider default model updated from deprecated `claude-3.7-sonnet` to `claude-sonnet-4-5-20250929`
- Worktree clean command: fixed subshell variable scope bug (pipeline counter)
- Agent info Python injection concern: switched to env var passing
- Removed duplicate function definitions (enforce_static_analysis, enforce_test_coverage) that created dead code
- Test suite fixes: removed tautological env var tests, fixed subshell counter bugs

## [6.6.1] - 2026-03-01

### Fixed
- Degraded providers (aider/codex/gemini) now get simplified prompts that small models can process
- Completion council integer expression error from grep -c output handling
- Aider stdin blocking risk (added < /dev/null to invocation helpers)

## [6.6.0] - 2026-03-01

### Added
- Cline CLI provider (Tier 2 - near-full capabilities with subagents and MCP)
- Aider provider (Tier 3 - 18+ model provider support via OpenRouter, Ollama, etc.)
- `--cline-model`, `--aider-model`, `--aider-flags` CLI options
- Provider support in dashboard, sandbox, council-v2, and doctor commands

### Fixed
- Doctor command no longer aborts on first warning (set -e safety)
- Duplicate --parallel flag in `loki run` command
- `loki provider show` now accepts positional argument
- Provider list, doctor JSON, and skill setup include all 5 providers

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

