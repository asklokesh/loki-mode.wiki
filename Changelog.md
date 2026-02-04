# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Executive Summary (v5.5 - v5.18)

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

---

## [5.19.0] - 2026-02-04

### Added - Complete Synergy, Learning System, Swarm Intelligence

**Major release: 22 parallel Opus agents completed all 45 synergy tasks with peer review (2 reviewers per task).**

#### State Management (Phase 3)

**New Files: `state/manager.py`, `state/manager.ts`**
- Centralized state manager with file locking and caching
- Change notifications via file watchers
- Conflict resolution strategies (last-write-wins, merge, fail)
- Version vectors for distributed state tracking
- Atomic updates with broadcast to all subscribers

#### Learning System (Phase 4)

**New Files: `learning/signals.py`, `learning/signals.ts`**
- Signal types: UserPreference, ErrorPattern, SuccessPattern, ToolEfficiency, ContextRelevance, WorkflowPattern
- Cross-language signal definitions for Python and TypeScript

**New File: `learning/aggregator.py`**
- Aggregates signals from `.loki/learning/signals/`
- Preference voting, error frequency tracking, success pattern promotion
- Time-weighted aggregation with decay

**New File: `learning/suggestions.py`**
- Context-aware suggestions based on aggregated learnings
- Priority scoring and relevance filtering

**New Files: `api/routes/learning.ts`, `api/services/learning-collector.ts`**
- REST endpoints: GET /api/learning/metrics, /trends, /signals, /aggregation
- Learning signal collection in API layer

#### Dashboard Web Components (Phase 5)

**New Directory: `dashboard-ui/`**
- `loki-task-board.js` - Kanban board with drag-drop, ARIA labels, keyboard navigation
- `loki-learning-dashboard.js` - Learning metrics visualization with SVG charts
- `loki-unified-styles.js` - 5 theme variants (light, dark, high-contrast, vscode-light, vscode-dark)
- Shadow DOM isolation, Custom Elements, focus management

**New File: `vscode-extension/src/views/dashboardWebview.ts`**
- WebviewViewProvider for embedding dashboard in VS Code
- CSP with nonce-based scripts, HTML escaping, message passing

#### Swarm Intelligence

**New Directory: `swarm/`**
- `intelligence.py` - SwarmCoordinator with voting, consensus, delegation, emergence patterns
- `bft.py` - Byzantine Fault Tolerance with PBFT-lite consensus
- Agent reputation tracking, fault detection, message authentication

#### Memory Enhancements

**New File: `memory/namespace.py`**
- NamespaceManager for project isolation
- Auto-detection from git repo, package.json, or directory name
- Namespace inheritance support

**Updated: `memory/embeddings.py`**
- Multi-provider: LocalEmbeddingProvider, OpenAIEmbeddingProvider, CohereEmbeddingProvider
- TextChunker with fixed/sentence/semantic strategies
- Quality scoring, semantic deduplication

#### Real-Time Collaboration

**New Directory: `collab/`**
- `presence.py` - User presence tracking with heartbeat
- `sync.py` - Operational Transformation for concurrent edits
- `websocket.py` - WebSocket broadcasting
- `api.py` - Collaboration API endpoints

#### VS Code Extension Enhancements

**New File: `vscode-extension/src/services/memory-integration.ts`**
- FileEditMemoryIntegration - tracks file edits as episodic memories
- Debounced recording (5s window), code pattern detection

#### CLI Enhancements

**Updated: `autonomy/loki`**
- `load_memory_context()` with base64 encoding for security
- Namespace subcommand support
- Memory context loads to `.loki/state/memory-context.json`

**Updated: `autonomy/run.sh`**
- `load_startup_learnings()` with JSON schema validation
- Learning signal emission on RARV cycle completion

#### API Security Fixes

**Updated: `api/routes/memory.ts`**
- Rate limiting (10 req/s), subprocess timeout (30s)
- Input validation (10,000 char limit)
- Command injection fix with proper JSON escaping

#### Documentation

**Updated: `docs/SYNERGY-TASKS.md`**
- All 45 tasks marked complete
- Progress: 100% (45/45 tasks)

**Updated: `docs/loki-mode-presentation.pptx`**
- Updated presentation file

---

## [5.18.0] - 2026-02-03

### Added - Security Fixes, Memory Integration, Cross-Tool Synergy

**Major release: 10 parallel Opus agents completed all synergy tasks with peer review.**

