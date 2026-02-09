# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [5.30.0] - 2026-02-09

### Added
- Knowledge Compounding system (COMPOUND phase) - structured solution files with YAML frontmatter at `~/.loki/solutions/{category}/`
- Deepen-Plan phase - 4 parallel research agents (repo-analyzer, dependency-researcher, edge-case-finder, security-threat-modeler) enhance architecture plans before coding
- CLI: `loki compound` with 6 subcommands (list, show, search, run, stats, help)
- Skill module: `skills/compound-learning.md` for knowledge compounding and deep planning
- `compound_session_to_solutions()` function in run.sh for automated learning extraction
- `load_solutions_context()` function in run.sh for solution retrieval during REASON phase

### Changed
- RARV cycle extended to RARV+C (Compound) - extract structured solutions after VERIFY passes
- Phase transitions: ARCHITECTURE -> DEEPEN_PLAN -> INFRASTRUCTURE for standard/complex tiers
- Blind review system enhanced with 5 Specialist Review Agents (security-sentinel, performance-oracle, architecture-strategist, test-coverage-auditor, dependency-analyst) - 3-slot selection from specialist pool
- Review agent selection: architecture-strategist always included + top 2 by trigger keyword match
- Agent dispatch patterns updated to use sonnet for all review specialists

## [5.29.0] - 2026-02-08

### Added
- Docker Desktop Sandbox as default isolation mode for `loki sandbox`
- 3-tier fallback: Docker Desktop microVM > Docker Container > Git Worktree
- New `--docker-desktop` flag for explicit Docker Desktop Sandbox selection
- 8 new sandbox functions: start, stop, status, shell, logs, prompt, run for Docker Desktop mode
- Automatic provider CLI installation inside sandbox (codex/gemini on first use)
- Environment variable forwarding (API keys, LOKI_* vars) into sandbox
- GitHub Action published to GitHub Marketplace (code-review category)
- GitHub Action usage section and Marketplace badge in README

### Changed
- `loki sandbox` auto-detects Docker Desktop Sandbox as highest priority
- Simplified `loki` CLI sandbox delegation (removed hard Docker check, sandbox.sh handles detection)
- Added `IS_SANDBOX=1` guard to prevent double-sandbox when running inside Docker Desktop VM

## [5.28.1] - 2026-02-08

### Fixed
- Critical: `_LOKI_DIR` cached at import time in server.py -- stale for long-running dashboard (30 refs replaced with per-request calls)
- Critical: Learning aggregation field names mismatched between API and frontend (key vs preference_key, type vs error_type, etc.)
- Critical: Task titles invisible -- server read `payload.action` but run.sh writes flat `title` field
- Critical: `loki dashboard start` missing `LOKI_DIR` env var -- dashboard couldn't find session data
- Critical: No code wrote `.loki/metrics/efficiency/` files -- `/api/cost` always returned empty
- Medium: Learning signals frontend expected fields raw events lacked -- added fallbacks
- Medium: `avgConfidence` hardcoded to 0 -- now computed from event confidence values
- Medium: Memory consolidation response missing `patternsCreated/patternsMerged/episodesProcessed` fields
- Medium: Council `state.json` missing `enabled` field (worked by accident)
- Medium: Memory search code injection via shell-interpolated query -- now uses env var
- Medium: `run.sh` killed any process on dashboard port without verifying it was a dashboard
- Medium: `cd` without error handling in 3 worktree/parallel subshells
- Low: Dead-letter and failed queue tasks invisible in `/api/tasks` endpoint

### Added
- `provider` field in `dashboard-state.json` for multi-provider visibility
- Efficiency tracking files written per iteration for `/api/cost` data
- `/api/pricing` endpoint with multi-provider support (Claude, Codex, Gemini)
- Correct model pricing: Opus 4.6 $5/$25, Haiku 4.5 $1/$5, GPT-5.3 Codex, Gemini 3 Pro/Flash

## [5.28.0] - 2026-02-07

### Added
- CLI: `loki demo` - Interactive 60-second demo with live dashboard visualization
- CLI: `loki quick "task"` - Lightweight single-task mode (3 iterations max)
- CLI: `loki init` - Interactive PRD builder with template support (`--template`, `--list-templates`)
- CLI: `loki dogfood` - Self-development statistics (what % of code is autonomous)
- CLI: `--budget USD` flag for cost budget display in dashboard/status
- Dashboard: Cost visibility component with token usage, USD cost, budget tracking
- Dashboard: Cost by model and cost by phase tables
- Dashboard: API pricing reference card (Opus/Sonnet/Haiku)
- Backend: `GET /api/cost` endpoint for token/cost metrics
- Templates: 12 PRD templates (saas-starter, cli-tool, discord-bot, chrome-extension, mobile-app, blog-platform, e-commerce, ai-chatbot + 4 from examples)
- Blog: Benchmark results page with Chart.js visualizations (HumanEval 98.78%, SWE-bench 100%)
- GitHub Action: Reusable `action.yml` for CI/CD code review integration
- GitHub: 12 good-first-issues (#14-#25) for community onboarding

### Fixed
- Shell: BSD sed `\U` uppercase conversion fails on macOS (use awk instead)
- Shell: BSD sed `\+` regex fails on macOS (use `sed -E` extended regex)
- Shell: `dogfood-stats.sh` grep -c produces "0\n0" on no matches (use `|| true`)
- Shell: `cmd_init()` --output/--template crash on missing argument (add guard checks)
- Shell: `--budget` accepts non-numeric values (add validation)
- Shell: Demo phase counter off-by-one (0/7 instead of 1/7)
- Shell: `cmd_demo()` and `cmd_dogfood()` don't handle `--help` flag
- Shell: `_list_templates()` shows duplicate entries from templates/ and examples/
- Shell: Demo doesn't clean up `.loki/` artifacts on exit
- Dashboard: `MODEL_PRICING` constant unused, pricing hardcoded in render (now dynamic)
- Dashboard: Hardcoded localhost in loki-cost-dashboard.js JSDoc comment
- Dashboard: Keyboard shortcut comment says "1-6" but supports 1-7
- Blog: SWE-bench claims 299/300 but actual data shows 300/300 with 0 errors
- Blog: HumanEval comment says 158 solved in 1 attempt (actual: 160)
- Blog: Website version stale at v5.25.0
- Version: mcp/__init__.py stuck at 5.27.0 (missed in v5.27.1 bump)
- Version: docker-compose.yml stuck at 5.27.0
- Packaging: `templates/` missing from npm `files` whitelist
- Templates: static-landing-page.md references emoji usage (contradicts no-emoji rule)

### Changed
- CLI header comment updated from v5.0.0 to current
- Budget flag help text clarified (display only, not auto-pause)

## [5.27.1] - 2026-02-07

### Fixed
- Dashboard: Pause/resume/stop buttons now call backend API (were firing DOM events only)
- Dashboard: Overview section replaced inline JS with proper `loki-overview` web component
- Dashboard: Log stream polls `/api/logs` as fallback when WebSocket unavailable
- Dashboard: Overview cards used wrong field names (`data.model` -> `data.provider`, etc.)
- Backend: Log timestamps parsed from log lines instead of always returning empty string
- Backend: Learning aggregation endpoint now reads events.jsonl (was a stub)
- Backend: Agents endpoint falls back to dashboard-state.json when agents.json missing
- API client: Added `pauseSession()`, `resumeSession()`, `stopSession()`, `getLogs()` methods
- Verified cross-surface integration: CLI pause + API resume, API pause + CLI resume all work

## [5.27.0] - 2026-02-07

### Fixed (57 bugs from comprehensive 10-agent audit with 3-member council review)

**Critical (5)**
- Shell: PAUSE file deleted before `handle_pause()` checks it (pause never worked)
- Shell: `LOKI_HUMAN_INPUT` never cleared after use (same directive repeated every iteration)
- Python: Naive vs tz-aware datetime comparison crashes memory consolidation pipeline
- Python: Episode filename mismatch (`{id}.json` vs `task-{id}.json`) breaks consolidation
- Python: Local `mcp/` package shadows pip `mcp` SDK (circular import, MCP server can't start)

**High (13)**
- Dashboard: `time_range` parameter completely ignored in event filtering
- Dashboard: Default bind `0.0.0.0` changed to `127.0.0.1` for security
- Dashboard: `agent_id` sanitization added to signal file writes
- Dashboard: Memory browser Close/Consolidate/Refresh buttons now functional
- Dashboard: Invalid nested CSS from `getBaseStyles()` inside `:host {}` fixed in 5 components
- Shell: Queue format mismatch between GitHub import and init normalized
- Shell: Force-review approval now writes COMPLETED marker, report, memory consolidation
- Shell: `loki api start` creates logs directory before redirect
- Shell: Completion council state now records verdict AFTER anti-sycophancy override
- VSCode: Dashboard auto-start port changed from 9898 to 57374
- VSCode: Session tree provider uses correct parser for `/status` response
- Python: `id(kwargs)` timing replaced with per-tool-name stack (fixes memory leak)
- Docker: Missing COPY for `providers/`, `memory/`, `events/` in Dockerfile

**Medium (30)**
- Shell: Non-atomic dashboard-state.json writes (now uses temp file + mv)
- Shell: PRD paths with special chars properly escaped in JSON
- Shell: Wrong Gemini package name (`@anthropic-ai` -> `@google/gemini-cli`)
- Shell: Codex flag updated from legacy to `--full-auto`
