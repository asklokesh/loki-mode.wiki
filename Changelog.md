# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [6.16.0] - 2026-03-17

### Added
- Dashboard memory browser: FTS5 full-text search with collection filtering and result display
- Dashboard memory browser: storage backend stats showing backend type, entry counts, database size, FTS5 status
- Dashboard: quality gates and RARV timeline components now wired into standalone dashboard pages
- Dashboard bundle: 6 previously unexported components now registered and available (quality-gates, rarv-timeline, run-manager, audit-viewer, api-keys, tenant-switcher)

## v6.15.1 - BMAD Adapter Path Resolution and Sprint-Status Integration

### Fixed
- BMAD adapter path resolution broken for global npm installs -- resolve_script_path now used instead of dirname "$0" fallback which resolved to bin/ symlink directory
- BMAD sprint-status.yml now read and parsed -- completed/done stories are skipped when populating the task queue, preventing re-implementation of already-completed work

## v6.15.0 - SQLite Memory Backend and MCP Memory Tools

### Features
- **SQLite + FTS5 memory storage**: New primary storage backend with full-text search. Factory auto-selects SQLite when available, falls back to JSON storage. Located in `memory/sqlite_storage.py`.
- **Auto RARV capture**: Cleaned up duplicate `store_episode_trace` calls in the autonomous loop for cleaner episode recording.
- **3 MCP memory tools**: Added `mem_search`, `mem_timeline`, and `mem_get` tools to `mcp/server.py` for programmatic memory access.
- **Dashboard memory endpoints**: New `/api/memory/search` and `/api/memory/stats` endpoints plus 5 existing endpoints upgraded to use SQLite backend.

## v6.14.0 - Standalone Quality Review

### Features
- **`loki review <dir>` command**: Standalone quality gate runner for any project directory. Runs 6 gates: project-type detection, lint, tests, security, dependencies, and structure. Supports `--json` and `--verbose` flags. No AI provider needed. Works as a CI/CD step.
- **GitHub Action (`review`)**: New reusable action at `.github/actions/review/action.yml` -- enables `loki review` in any GitHub Actions workflow.

## v6.13.1 - PRD Template Quality Fixes

### Bug Fixes
- **simple-todo-app.md**: Added project structure, database schema, API endpoints, testing section, and success criteria to pass quality audit
- **api-only.md**: Added project structure, data model, expanded testing section, and added success criteria
- **e-commerce.md**: Removed undocumented 'reviews' from features (no schema/API supported it)
- **full-stack-demo.md**: Expanded project structure, made tests required instead of optional, added acceptance criteria

## v6.13.0 - Real Demo Execution

### Features
- **`loki demo` rewrite**: Replaced simulated/fake demo with real execution that runs `loki start` on a bundled template. Supports `--dir`, `--provider`, `--dry-run` flags. Shows project summary and offers to open result in browser.

## v6.12.5 - Remote Control Autonomous Permissions

### Bug Fixes
- **`loki remote` bypass permissions**: Added `--permission-mode bypassPermissions` to `claude remote-control` invocations so spawned remote sessions can actually use Read, Write, and Bash tools. Without this, Loki Mode was blocked from operating in remote sessions.

## v6.12.4 - Remote Control Trust Fix (Direct Config Write)

### Bug Fixes
- **`loki remote` auto-trust via config**: Previous approach (piping `/exit` to `claude`) could not interact with the TUI trust dialog. Now writes `hasTrustDialogAccepted: true` directly to `~/.claude.json` projects config, which is the actual trust storage used by Claude Code. Uses `os.path.realpath()` to handle macOS symlinks (`/tmp` -> `/private/tmp`).

## v6.12.3 - Remote Control Zero-Friction Trust

### Bug Fixes
- **`loki remote` zero-friction trust**: Auto-trust workspace by piping `/exit` to `claude` instead of requiring manual interaction. Fully automatic recovery from untrusted workspace errors.

## v6.12.2 - Remote Control Trust Fix (set -e)

### Bug Fixes
- **`loki remote` trust auto-recovery**: Fixed `set -euo pipefail` causing script to exit before auto-recovery could trigger on workspace trust errors. Now uses `|| rc_exit=$?` pattern to capture exit code safely.

## v6.12.1 - Remote Control Trust Auto-Recovery

### Bug Fixes
- **`loki remote` trust auto-recovery**: On workspace trust failure, automatically opens interactive Claude for trust acceptance, then retries remote-control seamlessly

## v6.12.0 - OpenSpec Bridge + Remote Control Improvements

### New Features
- **OpenSpec Bridge** (`loki start --openspec PATH`): Spec-driven development input pathway
  - Reads OpenSpec change directories (proposal.md, specs/, tasks.md, design.md)
  - Normalizes to Loki-native formats (PRD, task queue, delta context)
  - Supports ADDED/MODIFIED/REMOVED delta specs for brownfield development
  - Complexity classification (simple/standard/complex/enterprise)
  - Scenario-based verification mapping (GIVEN/WHEN/THEN)
  - Mutual exclusivity with --bmad-project flag
  - Warning on all-completed task lists
  - Delta context injection in agent prompts

### Bug Fixes
- **`loki remote` auto-trust**: Automatically trusts workspace via `claude -p` before launching remote-control, eliminating manual trust step
- **OpenSpec adapter parser**: Fixed "Previously" annotation extraction for inline format, fixed "Deprecated" reason extraction for narrative descriptions
- **CLI adapter invocation**: Fixed adapter running with --validate only (never generating output files)

### New Files
- `autonomy/openspec-adapter.py` -- Stdlib-only Python adapter (~480 lines)
- `skills/openspec-integration.md` -- Delta-aware development skill module
- `tests/test_openspec_adapter.py` -- 28 unit tests
- `examples/openspec/` -- 6 test fixtures

## v6.11.3 - Remote Control Auto-Trust with Auto-Recovery

### Bug Fixes
- **`loki remote` auto-recovery**: When workspace isn't trusted, automatically opens interactive Claude Code for trust acceptance, then retries remote-control -- zero manual steps needed

## [6.11.1] - 2026-03-07

### Bug Fixes
- **`loki remote` workspace trust error**: Replaced `exec` with normal invocation so troubleshooting guidance is shown when `claude remote-control` fails (e.g., untrusted workspace, not logged in)

## [6.11.0] - 2026-03-07

### New Features
- **OpenSpec Bridge** (`loki start --openspec PATH`): New input pathway for spec-driven development
  - Reads OpenSpec change directories (proposal.md, specs/, tasks.md, design.md)
  - Normalizes to Loki-native formats (PRD, task queue, delta context)
  - Supports ADDED/MODIFIED/REMOVED delta specs for brownfield development
  - Complexity classification (simple/standard/complex/enterprise)
  - Scenario-based verification mapping (GIVEN/WHEN/THEN)
  - Follows BMAD adapter pattern (CLI flag -> validation -> adapter -> queue bridge)

### New Files
- `autonomy/openspec-adapter.py` - Stdlib-only Python adapter (~480 lines)
- `skills/openspec-integration.md` - Delta-aware development skill module
- `tests/test_openspec_adapter.py` - 28 unit tests for adapter
- `examples/openspec/` - 6 test fixtures (simple, standard, complex, brownfield, partial, malformed)

### Improvements
- Mutual exclusivity check for `--openspec` and `--bmad-project` flags
- Warning when all OpenSpec tasks are already completed
- Delta context injection in agent prompts (ADDED/MODIFIED/REMOVED awareness)
- OpenSpec task queue bridge (parallel to BMAD queue bridge)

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
