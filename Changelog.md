# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [5.26.2] - 2026-02-07

### Fixed
- Dashboard: Removed full-viewport min-height from section pages (whitespace gap)
- Shell: TARGET_DIR initialized for parallel mode
- Shell: Source guard on self-copy exec block prevents sourcing from launching orchestrator
- Shell: RETURN trap leak in import loop replaced with explicit cleanup
- Shell: Python code injection via shell interpolation fixed (7 sites)
- UX: loki version checks script directory first (not stale installed copy)
- UX: loki start without PRD warns and prompts for confirmation
- UX: loki resume shows clean message when no session active

---

## [5.26.1] - 2026-02-07

### Fixed
- Release workflow YAML parse error (root cause of npm stuck at 5.23.0)
- Shell bugs: md5sum macOS compat, verdict init, contrarian regex, HUMAN_INPUT subshell
- Dashboard server default port 8420 to 57374
- CI: Add dashboard-ui/package-lock.json for npm ci
- Stale CLI version references (Claude v2.1.34, Gemini v0.27.3)

---

## v5.26.0 - Developer Adoption and Community Infrastructure

### Added
- CONTRIBUTING.md with prerequisites, setup, and test instructions
- GitHub issue templates (bug report, feature request)
- Pull request template with checklist
- CODE_OF_CONDUCT.md
- CODEOWNERS file
- Completion Council wiki documentation
- GSD (get-shit-done) competitive analysis in docs
- Port documentation (57374 vs 9898) in installation guide

### Fixed
- postinstall.js backs up existing non-symlink installs instead of silently failing
- `loki status` shows helpful message when no active session found
- `jq` dependency guard on all jq-dependent CLI commands
- python3 missing warning in memory context loader
- Stale agent count (37 -> 41) across all docs
- Stale star counts updated across competitive analysis docs
- Broken reference link (agents.md -> agent-types.md)

### Changed
- README consolidated from 868 to ~500 lines with badges
- npm package excludes Dockerfiles, large binaries (3.5MB -> 2.7MB)
- `npm test` validates shell script syntax instead of being a no-op
- .gitignore covers all .loki/ runtime artifacts
- Hooks moved from .loki/hooks/ to autonomy/hooks/
- Wiki updated with council commands, dashboard design, security hardening
- Website comparisons section reorganized with GSD

---

## Executive Summary (v5.5 - v5.20)

- **Security Hardening** - Fixed command injection in hooks, path traversal in MCP server
- **Unified Memory Access** - Single interface for all tools to access memory system
- **Importance Scoring** - Memory decay and retrieval boost for smarter context
- **Context Optimization** - Token-aware memory retrieval with progressive disclosure
- **VS Code Memory Panel** - Memory context sidebar in VS Code extension
- **CLI Event Emission** - All CLI commands emit events for cross-tool coordination
- **API Memory Context** - Status endpoint returns relevant memory patterns
- **MCP Event Emission** - All MCP tool calls emit events
- **Unified Event Bus** - Cross-process event propagation between CLI, API, VS Code, MCP with file-based pub/sub
- **Synergy Roadmap** - 5-pillar architecture for unified tool integration and cross-tool learning
- **MCP Integration** - Model Context Protocol server with task queue, memory retrieval, and state management tools
- **Hooks System** - Lifecycle hooks for SessionStart, PreToolUse, PostToolUse, Stop, and SessionEnd events
- **Complete Memory System** - 3-tier memory with progressive disclosure, vector search, and token economics
- **Voice Input Support** - Dictate PRDs using macOS Dictation, Whisper API, or local Whisper
- **Multi-Channel Notifications** - Real-time Slack, Discord, and webhook alerts for session events
- **Enterprise Authentication** - Optional token-based API security with SHA256 hashing
- **Audit Logging** - Automatic JSONL audit trail with rotation for compliance
- **Cross-Project Learning** - AI learns patterns and mistakes across all projects automatically
- **Kanban Dashboard** - Web-based drag-and-drop task management with real-time updates
- **GitHub Issue Automation** - Convert GitHub issues to PRDs and auto-start sessions
- **VS Code Extension** - Integrated chat, logs, and session control in your IDE
- **HTTP/SSE API Server** - Full REST API matching CLI features with TypeScript client SDK
- **Docker Sandbox** - Secure isolated execution with seccomp profiles
- **Docker Deployment** - Production-ready containerization with health checks
- **Dashboard Consolidation** - Unified 5 dashboards into Web Components architecture (71-87% code reduction)
- **Learning System** - Cross-tool learning with signals, aggregation, and suggestions
- **Swarm Intelligence** - Voting, consensus, delegation patterns with BFT
- **State Management** - Centralized state with file locking and change notifications

---

## [5.25.0] - 2026-02-06

### Added - Completion Council Multi-Agent System
- 3-member council votes on project completion (2/3 majority required)
- Anti-sycophancy devil's advocate on unanimous votes
- Convergence detection via git diff hash tracking
- Circuit breaker: 5 consecutive no-progress iterations triggers force stop
- State stored in `.loki/council/` (state.json, convergence.log, votes/, report.md)
- Dashboard: `loki-council-dashboard` web component (4 tabs)
- API: 8 council endpoints in server.py
- CLI: `loki council` with 7 subcommands

### Fixed
- Dashboard frontend resolution and `loki stop` behavior
- VSCode auto-start configuration

---

## [5.24.0] - 2026-02-05

### Added - Enterprise Dashboard Pipeline
- GPT-5.3 Codex and Claude Opus 4.6 model support
- Enterprise dashboard pipeline with comprehensive E2E tests
- 32 Playwright tests covering all dashboard components

---

## [5.23.0] - 2026-02-05

### Fixed - Dashboard File-Based API
- server.py now reads from `.loki/` flat files instead of empty SQLAlchemy DB
- All 19 API endpoints read from dashboard-state.json, queue/, memory/, events.jsonl, metrics/
- Web components changed from hardcoded `localhost:8420` to `window.location.origin`

---

## [5.21.0] - 2026-02-04

### Added - Dashboard Web Components Architecture
- Unified 5 dashboards into reusable Web Components (71-87% code reduction)
- LokiElement base class with shadow DOM, theme support, keyboard shortcuts
- API client with adaptive polling, WebSocket, VS Code integration
- Cross-tool learning dashboard with signal aggregation
- State management with file locking and change notifications

---

## [5.20.7] - 2026-02-04

### Fixed - Memory Pattern Command Error

- Fixed `loki memory pattern` and `loki memory episode` commands
- Bug: MemoryEngine was called with positional arg instead of `base_path=` keyword
