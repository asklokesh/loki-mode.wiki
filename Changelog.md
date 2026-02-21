# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [5.49.4] - 2026-02-21

### Added
- `loki setup-skill` command: creates skill symlinks for all 3 providers (Claude, Codex, Gemini)
- `loki doctor` now checks skill symlinks for all 3 provider directories
- Multi-provider postinstall: `bin/postinstall.js` creates symlinks at `~/.claude/skills/`, `~/.codex/skills/`, and `~/.gemini/skills/`

### Changed
- README installation restructured: npm first, Homebrew second, Quick Start shows all 3 providers
- Git clone moved from primary README install to `docs/alternative-installations.md`
- `docs/INSTALLATION.md` restructured to lead with npm/Homebrew
- `docs/alternative-installations.md` updated: git clone with multi-provider symlink instructions
- Postinstall output shows per-provider skill status summary
- Version bumped to v5.49.4 across all version files

## [5.49.3] - 2026-02-21

### Added
- Mandatory testing rules in `skills/testing.md`: 7 rules covering test-first, real assertions, mock restrictions, assertion protection
- Test quality review checklist in `references/quality-control.md`: reviewers now check for assertion manipulation, excessive internal mocks, and meaningless tests
- Gate 8/9 run documentation in `skills/quality-gates.md`: VERIFY phase execution, env var toggles (`LOKI_GATE_MOCK_DETECTOR`, `LOKI_GATE_MUTATION_DETECTOR`)
- "What To Expect" table in README: project type vs autonomy level (Simple/Standard/Complex)

### Changed
- `docs/INSTALLATION.md`: restructured to lead with git clone as primary method; npm/Homebrew/Docker moved to "Alternative Methods" section with honest status notes and Docker TTY limitation
- `integrations/openclaw/SKILL.md`: "zero intervention" -> "minimal human intervention"
- `demo/voice-over-script.md`: "completely autonomous" -> "with minimal human oversight"; "without a single human intervention" -> "with minimal human intervention"
- `docs/COMPETITIVE-ANALYSIS.md`: MetaGPT "100% task completion" qualified as "not independently verified"
- Version bumped to v5.49.3 across all version files

## [5.49.2] - 2026-02-21

### Added
- Dashboard honest process states: `_resolve_process_state()` returns 6 states (RUNNING, STALE, COMPLETED, FAILED, CRASHED, UNKNOWN) instead of simple "alive"/"dead"
- Dashboard `/api/health/processes` now includes timestamps: `started`, `last_heartbeat`, `heartbeat_age_seconds`, `duration_seconds`, `checked_at`
- Dashboard PID registry uses file mtime as heartbeat fallback when no explicit heartbeat field
- Frontend `STATUS_CONFIG`: added stale (yellow), completed (muted), failed (red), unknown (muted) states
- Gate #8 enhancement: internal vs external mock classification with ratio threshold (Pattern 6)
- Gate #9 enhancement: assertion value mutation detection via `git diff` -- detects commits that change assertion expected values alongside implementation code (`--commit HASH` flag)
- README "Current Limitations" section: honest table covering 9 areas (code gen, deployment, testing, business ops, multi-provider, memory, security, dashboard, benchmarks)
- `docs/alternative-installations.md`: honest documentation of all secondary install methods with status labels and limitations

### Changed
- Quality gate count updated from 7 to 9 across all documentation (README, CLAUDE.md, DOCKER_README.md, CONSTITUTION.md, skills/00-index.md, quality-gates.md, artifacts.md, cursor-comparison.md, COMPARISON.md, COMPETITIVE-ANALYSIS.md)
- `references/core-workflow.md`: "ZERO human intervention" replaced with "minimal human intervention"
- Version bumped to v5.49.2 across all version files

## [5.49.1] - 2026-02-21

### Added
- Central PID registry at `.loki/pids/` with JSON entries for all spawned processes
- 6 registry functions: `init_pid_registry`, `register_pid`, `unregister_pid`, `kill_registered_pid`, `cleanup_orphan_pids`, `kill_all_registered`
- `_parse_json_field` helper with python3 + shell (sed) fallback for environments without python3
- `loki cleanup` CLI command to kill orphaned processes from crashed sessions
- Startup orphan scan: automatically detects and kills orphans from previous sessions
- Background mode and parallel mode PIDs now registered in PID registry
- Quality Gate #8: Mock Detector (`tests/detect-mock-problems.sh`) - detects tests that only test inline mocks
- Quality Gate #9: Test Mutation Detector (`tests/detect-test-mutations.sh`) - detects low assertion density
- Process Supervisor test suite (`tests/test-process-supervisor.sh`) - 26 tests
- Dashboard `/api/health/processes` endpoint reads PID registry for process status

### Fixed
- Dashboard fake demo logs removed (6 fabricated setTimeout log entries)
- Dashboard `running_agents` count now verifies PID liveness via `os.kill(pid, 0)` instead of raw array length
- Dashboard quality gates return `null` instead of fake "pending" defaults
- `register_pid` JSON injection: full sanitization chain (backslash, double-quote, newline stripping)
- `cleanup_orphan_pids` stdout contamination: `log_warn` now redirects to stderr
- `cleanup_orphan_pids` missing `echo "0"` on empty registry directory path
- `ppid_val` numeric validation before `kill -0` in both run.sh and loki CLI
- `cmd_stop` PID cleanup wait time aligned to 2s (was 0.5s), matching `kill_registered_pid`
- `detect-mock-problems.sh` grep backreference portability for macOS

### Changed
- "zero human intervention" replaced with "minimal human intervention" project-wide (README, SKILL.md, CLAUDE.md, DOCKER_README.md, wiki, demo, docs/COMPARISON.md)
- "100+" agent claims replaced with accurate language across all docs (README, skills, references, docs)
- "7 swarms" corrected to "8 swarms" across all docs (README, COMPARISON, cursor-comparison, agents, agent-types, CONSTITUTION, competitive-analysis)
- "37 agent types" corrected to "41 agent types" in CONSTITUTION.md, thick2thin.md
- Pipeline diagram: removed "Revenue" step (no revenue code exists)
- Benchmark claims: added "self-reported" and "unevaluated" disclaimers in COMPETITIVE-ANALYSIS.md
- Removed inflated marketing claims: "First Truly Autonomous", "Better Than Anything", "2-3x quality"
- Docker tags updated from stale versions to `latest` in INSTALLATION.md
- Fake `loki-mode-install-skill` command replaced with actual `ln -sf` symlink in INSTALLATION.md
- Documented telemetry opt-out (LOKI_TELEMETRY_DISABLED, DO_NOT_TRACK)
- Version bumped to v5.49.1 across all version files

## [5.49.0] - 2026-02-19

### Added
- Config self-protection: validate-bash.sh now blocks deletion/overwrite of .loki/council/, .loki/config.yaml, .loki/logs/bash-audit, .loki/session.lock
- Config self-protection: Docker sandbox mounts .loki/council/ and .loki/config.yaml as read-only
- Council severity-aware error budget: LOKI_COUNCIL_SEVERITY_THRESHOLD (critical/high/medium/low) and LOKI_COUNCIL_ERROR_BUDGET env vars
- Council members now categorize issues by severity (CRITICAL/HIGH/MEDIUM/LOW) in their review output
- Severity-based vote override: REJECT votes on sub-threshold issues automatically converted to APPROVE
- Structured handoff documents: write_structured_handoff() produces JSON schema v1.0.0 alongside markdown
- Handoff JSON includes: schema_version, timestamp, reason, iteration, files_modified, recent_commits, task_status, open_questions, key_decisions, blockers
- load_handoff_context() now prefers JSON handoffs over markdown with graceful fallback
- Structured handoff automatically written at session end

### Changed
- Council dashboard state now includes severity_threshold and error_budget fields
- All defaults are backwards-compatible (severity=low, budget=0.0 = strictest = same as before)

## [5.48.2] - 2026-02-18

### Fixed
- Issue #41: Changed all shell script shebangs from `#!/bin/bash` to `#!/usr/bin/env bash` for macOS Homebrew bash 5.x compatibility
- Issue #41: Dashboard now creates a Python virtualenv at `dashboard/.venv` for PEP 668 compliance (externally-managed-environment)
- Issue #41: All dashboard startup paths (run.sh, loki dashboard start, loki api start, loki serve) use venv with fallback chain
- Issue #42: Softened SKILL.md autonomy rules to prevent agents from ignoring test failures
- Issue #42: Added "Tests are sacred" rule -- agents must never delete or skip failing tests
- Issue #42: Replaced absolute "NEVER ask/wait/stop" directives with constructive guidance that preserves test integrity

## [5.48.1] - 2026-02-16

### Fixed
- Dashboard server auto-installs Python dependencies (fastapi/uvicorn/pydantic/websockets) before starting
- Fixes ModuleNotFoundError on fresh npm/Homebrew installations where FastAPI is not pre-installed
- Applied to all entry points: run.sh start_dashboard, loki dashboard start, loki api start, loki serve

## [5.48.0] - 2026-02-16

### Fixed
- Critical: VSCode extension API endpoint paths corrected (/api/control/* instead of /start, /stop, /pause, /resume)
- Critical: VSCode health check now matches server response ("healthy" not "ok")
- Critical: VSCode response type schemas aligned with server (success/message pattern)
- Critical: JSON backslash escaping in run.sh emit_event and emit_event_json
- Critical: PRD_PATH properly escaped in save_state JSON generation
- Critical: Dashboard server safe int() env var parsing prevents crash on invalid values
- High: Auth added to 5 unprotected write endpoints in dashboard API (projects, tasks, registry)
- High: Convergence log parsing now resilient to malformed lines (per-line try/except)
- High: Bounded events.jsonl read with 10MB cap in trigger_aggregation
- High: Memory retrieval dict mutation fixed with shallow copy (prevents storage pollution)
- High: Atomic writes for token_economics.py (temp file + rename)
- High: Memory counter inflation fixed (only increments for new topics, not upserts)
- High: Atomic writes for agents.json state file in run.sh
- High: loki status --json flag now functional (was silently ignored)
- High: PYTHONPATH added to loki api start command
- High: VSCode apiClient recreated on host/port config change
- Medium: Provider wrapper fails explicitly when loader.sh missing (was silent Claude fallback)
- Medium: Docker credential mount paths corrected (/home/loki/ not /root/) in README and wiki
- Medium: npm test file leak prevention (*_test.ts/*_test.js patterns added to .npmignore)
- Medium: Visibility-aware polling for cost dashboard and context tracker components
- Medium: Memory embedding cache bounded at 10K entries with LRU eviction
