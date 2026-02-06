# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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
- Error was: `'str' object has no attribute 'read_json'`

### Comprehensive Testing Complete (100% Coverage)

**CLI Commands Tested: 87 commands - ALL PASS**
- Session: start, stop, pause, resume, status, reset
- Dashboard/API: start, stop, status, url, serve
- Provider: show, list, info, set (claude/codex/gemini)
- Config: show, init, path
- Issue: parse, view, dry-run, formats
- Memory: list, stats, index, search, pattern, episode
- Utility: logs, notify, voice

**run.sh Testing: 34 tests - ALL PASS**

**VS Code Extension: Fully verified**
- 11 commands, 8 settings, 6 views, 22 source files

---

## [5.20.6] - 2026-02-04

### Fixed - Dockerfile.sandbox Build Error

- Fixed COPY command in Dockerfile.sandbox (removed invalid bash redirection syntax)
- Comprehensive testing plan executed with all CLI commands verified

### Test Results Summary
- Session: start, stop, pause, resume, status, reset - ALL PASS
- Dashboard: start, stop, status, url, API endpoints - ALL PASS
- Provider: show, list, info, set (claude/codex/gemini) - ALL PASS
- Config: show, init, path - ALL PASS
- Issue: parse, view, dry-run, URL/number formats - ALL PASS
- Memory: list, stats, index, search - ALL PASS
- Voice/Notify: status checks - ALL PASS
- Sandbox: status, build, help - ALL PASS

---

## [5.20.5] - 2026-02-04

### Fixed - Docker Files Missing from npm Package

- Added `Dockerfile`, `Dockerfile.sandbox`, and `docker-compose.yml` to npm package
- Fixes `loki sandbox build` failing with "Dockerfile.sandbox not found"
- Comprehensive CLI testing verified all commands working

---

## [5.20.4] - 2026-02-04

### Fixed - loki issue --start Unbound Variable Error

- Fixed bash unbound variable error when using `loki issue URL --start`
- Used safe array expansion pattern for empty `start_args` array with `set -u`

---
