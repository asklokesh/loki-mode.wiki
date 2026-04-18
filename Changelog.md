# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [6.76.1] - Magic Modules embedded in RARV-C (autonomous, no CLI invocation needed)

Magic Modules is now woven into the autonomous orchestrator. Users do not run
`loki magic` commands explicitly. Agents generate, debate, and compound
components during normal RARV-C phases.

### Added
- **BOOTSTRAP hook** (`autonomy/run.sh`): design tokens auto-extracted from
  project at iteration 0; saved to `.loki/magic/tokens.json`.
- **REASON phase** (`magic/core/prd_scanner.py`): PRD scanner detects UI
  component mentions (42-keyword vocab + 7 intent markers) and pre-seeds
  stub specs at `.loki/magic/specs/<Name>.md`.
- **ACT phase** (`autonomy/run.sh build_prompt`): magic context block
  injected into agent prompts listing existing specs and the
  edit-spec-to-regenerate workflow.
- **VERIFY phase** Gate 12 (`autonomy/run.sh run_magic_debate_gate`): auto
  runs `magic update` + `magic debate` on most recently changed spec.
  Blocks iteration if any persona returns severity=block. Controllable
  via `LOKI_GATE_MAGIC_DEBATE=false`.
- **COMPOUND phase** (`magic/core/memory_bridge.py`): component generation
  events captured as episodes; tag clusters with >=80% debate pass rate
  become semantic patterns; refined tokens become procedural skills.
  Degrades gracefully when memory package unavailable.
- **Skill auto-load**: `skills/00-index.md` routes UI-component / design-
  token / Gate-12 tasks to `skills/magic-modules.md` automatically.
- **Reference doc**: `references/magic-rarv-integration.md` explains the
  autonomous flow phase by phase with an end-to-end example.
- **Integration tests** (`tests/test-magic-rarv.sh`): 8 tests covering PRD
  scanner, design token extraction, memory bridge degradation, end-to-end
  magic update from seeded spec.

### Fixed
- `update_components()` accepts arbitrary kwargs (registry_path etc.) for
  CLI-call compatibility.

## [6.76.0] - Magic Modules: spec-driven component generation with multi-persona debate

Inspired by [MagicModules](https://github.com/romannurik/MagicModules-Experiment)
(Roman Nurik, Google Labs) and [MoMoA](https://github.com/retomeier/MoMoA)
(Reto Meier, Google Labs). Combines spec-first generation (MagicModules) with
multi-persona debate (MoMoA) into a native Loki subsystem.

### Added
- **`loki magic` CLI**: New command family with 6 subcommands
  - `magic generate <name>` -- create React + Web Component from description, spec, or screenshot
  - `magic update` -- incremental regen via SHA256 freshness check
  - `magic list` / `registry stats|prune|show` -- browse component inventory
  - `magic debate <name>` -- run multi-persona quality review
  - `magic remove` -- deregister a component
- **Generation engine** (`magic/core/generator.py`): TypeScript React + Custom Element
  (LokiElement base class) + Vitest/Playwright tests. Claude Vision path for
  screenshot-to-spec. Deterministic template fallback when no provider available.
- **Spec + freshness** (`magic/core/spec.py`, `freshness.py`): markdown specs as
  source of truth; `LOKI-MAGIC-HASH` SHA256 header on generated files triggers
  regeneration when spec changes.
- **Design tokens** (`magic/core/design_tokens.py`): colors, spacing, typography,
  radii, shadows, motion defaults extracted from existing Loki UI; project-level
  overrides at `.loki/magic/tokens.json`; `to_prompt_context()` injects tokens
  into generation prompts.
- **Multi-persona debate** (`magic/core/debate.py`): 4 conflicting expert
  personas -- Creative Developer, Conservative Engineer, A11y Advocate,
  Performance Engineer. 3-round debate with parallel round-1/2 review and
  synthesis round 3. Severity ladder `info | suggestion | warning | block`;
  block severity escalates to HITL.
- **Registry** (`magic/core/registry.py`): atomic JSON registry with semver
  auto-bump, tag search, per-target filtering, deprecation lifecycle,
  corruption recovery.
- **Testing** (`magic/testing/test_generator.py`, `snapshot.py`): auto-generated
  Vitest + RTL tests (React), Playwright tests (Web Components), Storybook
  stories, HTML snapshot management.
- **MCP tools** (`mcp/magic_tools.py`): 7 MCP tools (`loki_magic_generate`,
  `loki_magic_list`, `loki_magic_get`, `loki_magic_update`, `loki_magic_debate`,
  `loki_magic_tokens_extract`, `loki_magic_stats`) registered via
  `register_magic_tools(mcp)` at MCP server startup.
- **Purple Lab UI**: new `/magic` page with generator form and component
  registry grid/list views (`web-app/src/pages/MagicPage.tsx`,
  `MagicGeneratorPanel.tsx`, `MagicComponentCard.tsx`).
- **Backend API**: `/api/magic/components`, `/api/magic/generate`,
  `/api/magic/components/{name}/spec`, `/api/magic/components/{name}/debate`,
  `DELETE /api/magic/components/{name}`.
- **Documentation**: `skills/magic-modules.md` (skill module with credits),
  `references/magic-modules-patterns.md` (10-section reference with examples
  and competitor comparison), `magic/tokens/README.md`, `magic/debate/personas/*.md`.
- **Integration tests**: `tests/test-magic.sh` -- 6-case end-to-end test suite.

### Fixed (carried forward from 6.75.x)
- AI Chat sidebar UX; ProjectWorkspace refactor; ShellCheck green.

## [6.72.0] - 2026-03-24 - Dark Mode, RBAC/Teams, GitPanel, Template Gallery, CI/CD Pipeline, NotificationSystem

### Added
- **BuildActivityFeed** (sprint-2): Real-time build activity stream in Purple Lab dashboard showing agent actions, file changes, and build events as they happen
- **DeployPanel** (sprint-2): Integrated deployment control panel with one-click deploy, environment selection, and live deployment status tracking
- **CheckpointTimeline** (sprint-3): Visual timeline of project checkpoints with diff viewer, restore capability, and checkpoint annotations
- **ChangePreview** (sprint-3): Side-by-side diff preview of pending changes before applying, with syntax highlighting and file tree navigation
- **CommandPalette** (sprint-3): Keyboard-driven command palette (Cmd+K) for instant access to all Purple Lab actions, navigation, and agent commands
- **Dark Mode** (sprint-3): Full dark mode support across the entire Purple Lab dashboard with system preference detection and manual toggle
- **GitPanel** (sprint-4): Integrated Git panel with branch management, commit history, diff viewer, and one-click push/pull operations
- **Template Gallery** (sprint-4): Curated gallery of 21+ PRD templates (SaaS, CLI, Discord bot, mobile, etc.) with preview and instant project creation
- **Screenshot-to-Change** (sprint-4): AI-powered screenshot ingestion that converts visual mockups and design screenshots into implementation tasks
- **NotificationSystem** (sprint-5): Unified in-app notification system with configurable alerts for build status, agent completions, errors, and deployment events
- **Teams** (sprint-5): Multi-user team support with shared projects, activity feeds, and collaborative session management
- **RBAC** (sprint-5): Role-based access control with Admin, Developer, and Viewer roles governing Purple Lab project and agent permissions
- **CI/CD Pipeline** (sprint-5): Built-in CI/CD pipeline configuration with automatic test running, build verification, and deployment gating

### Fixed (117 bugs from 20-agent parallel hunt)
- **CLI** (14 fixes): Shell injection via unquoted paths (x14), PID recycling guard, overwrite protection, division by zero, exit->return (x7)
- **Purple Lab** (8 fixes): Crypto import crash, orphaned processes, path disclosure (x2), arbitrary projectDir, missing size limit, race conditions, input validation
- **Dashboard** (7 fixes): Unauthenticated token endpoint, unauthenticated focus/token-listing endpoints, file handle leak, input validation (x3), asyncio deprecation
- **Memory System** (11 fixes): Non-atomic writes, consolidation locking, schema validation, counter overflow, embedding fallback, vector index rebuild, TOCTOU races (x3)
- **Provider System** (5 fixes): Gemini tier ignored, OAuth health check, stale LOKI_PROVIDER after failover, LOKI_CURRENT_TIER never exported, API key rotation
- **Integration** (11 fixes): Provider not passed to CLI, wrong state file path, WebSocket ping/pong, file watcher false positives, hardcoded provider, temp file leaks, inflated agent counts, JSON format mismatch, stale status
- **Session Lifecycle** (6 fixes): Pause signal delay, stop not waiting for exit, checkpoint validation, re-entrancy guard, atomic session.json, iteration count inflation
- **Docker/Healing** (6 fixes): Health checks, phase transition validation, default case for providers, dead healing hooks, mkdir safety, atomic task writes
- **E2E** (19 fixes): Prompt validation, WebSocket sequencing, chat history, preview reload, temp file leaks, phantom template, template fixes (x12)
- **Architecture** (1 fix): Non-atomic phase write in orchestrator
- **Security**: eval injection flagged, 40+ bare except:pass documented, stale fallback version fixed
- Helm chart appVersion bumped from 5.52.0 to 6.71.1
- 3 competitive analyses: bolt.new, Replit+Lovable, Emergence+Claude Code+Codex (1,806 lines)
- 100 test scenarios: 50 edge cases + 50 enterprise (1,545 lines)

## [6.63.0] - 2026-03-22 - PRD-to-Task Parser with Rich Task Details

### Added
- `populate_prd_queue()` function in `autonomy/run.sh` -- extracts features/requirements from plain PRD markdown into structured task entries with title, description, acceptance criteria, user stories, priority, and project name
- PRD parser runs once (idempotent via `.prd-populated` sentinel) and skips if BMAD/OpenSpec/MiroFish adapters already populated tasks
- Dashboard task API (`GET /api/tasks`) now passes through `acceptance_criteria`, `user_story`, `project`, and `source` fields from queue files
- `track_iteration_start()` enriched to read next pending task and populate iteration entries with current task context (title, description, acceptance criteria, user story)
- `load_queue_tasks()` enhanced to produce rich prompt injection for PRD-sourced tasks including description, acceptance criteria, and user stories (legacy payload format still supported)

## [6.62.1] - 2026-03-22 - State Manager Fixes, CI Stability, Config Mappings

### Fixed
- **State Manager** (7 bugs): ABBA deadlock prevention in refresh_cache, atomic read-modify-write in update_state, correct concurrent_with semantics, singleton race condition with double-checked locking, version cleanup filters orphan temp files, optimistic_update uses deepcopy, _merge_values handles unhashable types
- **Parallel Workflows**: 12 workflow fixes verified and applied (branch naming, merge, signal files)
- **CI Test Stability**: Remove cross-test pkill in memory test suites that killed parallel test runs on CI
- **CI Failures**: Fix memory/engine.py store_pattern (undefined pattern_dict), MCP import check, shellcheck SC2034/SC2064/SC2088, hooks config for all event types
- **Config**: Add 7 missing settings.json -> env var mappings

## [6.62.0] - 2026-03-22 - 215-Bug Mega-Fix: Full Codebase Audit Resolution

### Fixed (215 bugs across 20 components)
- **CLI** (35 bugs): Shell injection via Python interpolation, unbound variable crashes, --mirofish flag eating next arg, template bash 3.2 incompatibility, config type coercion
