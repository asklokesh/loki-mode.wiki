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

## [5.18.0] - 2026-02-03

### Added - Security Fixes, Memory Integration, Cross-Tool Synergy

**Major release: 10 parallel Opus agents completed all synergy tasks with peer review.**

#### Security Fixes (Critical)

**Command Injection Fixes:**
- `.loki/hooks/session-init.sh` - Shell variables now passed via environment variables instead of string interpolation
- `.loki/hooks/store-episode.sh` - Same fix, prevents arbitrary code execution
- Input validation added for paths and session IDs

**Path Traversal Fix:**
- `mcp/server.py` - Added comprehensive path validation with `validate_path()`, `safe_path_join()`, `safe_open()`
- All file access points now validate paths are within allowed directories (.loki/, memory/)
- Uses `os.path.realpath()` to prevent symlink escapes

#### Unified Memory Access Layer

**New File: `memory/unified_access.py`**
- `UnifiedMemoryAccess` class - single interface for all tools
- `get_relevant_context(task_type, query, token_budget)` - retrieves context from all memory types
- `record_interaction(source, action)` - records interactions to timeline
- `get_suggestions(context)` - generates actionable suggestions
- `MemoryContext` dataclass with episodes, patterns, skills, token budget

#### Importance Scoring System

**Updated: `memory/schemas.py`**
- Added `importance: float` (0.0-1.0) to EpisodeTrace, SemanticPattern, ProceduralSkill
- Added `last_accessed: datetime` for recency tracking
- Added `access_count: int` for frequency tracking

**Updated: `memory/storage.py`**
- `calculate_importance(memory, task_type)` - scores based on outcome, errors, access frequency
- `apply_decay(memories, decay_rate, half_life_days)` - exponential time decay
- `boost_on_retrieval(memory, boost)` - increases importance on access

**Updated: `memory/retrieval.py`**
- Importance now factors into relevance scoring (30% weight)
- Retrieved memories get importance boost

#### Context Window Optimization

**Updated: `memory/token_economics.py`**
- `optimize_context(memories, budget)` - selects memories within token budget
- Scores by importance (40%), recency (30%), relevance (30%)
- Layer preference: index (1.1x) > summaries (1.0x) > full (0.9x)

**Updated: `memory/retrieval.py`**
- `retrieve_with_budget(query, task_type, budget)` - budget-aware retrieval
- Progressive disclosure: Layer 1 (20%) -> Layer 2 (40%) -> Layer 3 (remaining)

#### CLI Event Emission

**Updated: `autonomy/loki`**
- `cmd_start` emits `session:start` with provider, prd_path
- `cmd_stop` emits `session:stop` with reason
- `cmd_pause` emits `session:pause` with reason
- `cmd_resume` emits `session:resume` with cleared_signal
- Non-blocking (runs in background)

#### API Memory Context

**Updated: `api/routes/health.ts`**
- `/api/status` now includes `memoryContext` field
- Returns top 3 relevant patterns for current phase
- Graceful fallback when memory unavailable

#### MCP Event Emission

**Updated: `mcp/server.py`**
- All 8 MCP tools emit events on start and completion
- Uses EventType.COMMAND and EventSource.MCP
- Non-blocking via background threads

#### VS Code Memory Sidebar

**New File: `vscode-extension/src/views/memoryViewProvider.ts`**
- Memory panel in VS Code sidebar
- Shows: episodes count, patterns count, skills count
- Lists recent patterns, episodes, and skills
- Auto-refresh every 5 seconds

#### Tests Added

- `tests/test-unified-memory.sh` - 15 tests for unified memory access
- `tests/test-context-optimization.sh` - 13 tests for token optimization
- `memory/test_importance.py` - 23 tests for importance scoring

#### Files Added/Modified

**New Files:**
- `memory/unified_access.py`
- `memory/test_importance.py`
- `tests/test-unified-memory.sh`
- `tests/test-context-optimization.sh`
- `vscode-extension/src/views/memoryViewProvider.ts`

**Modified Files:**
- `.loki/hooks/session-init.sh` (security fix)
- `.loki/hooks/store-episode.sh` (security fix)
- `mcp/server.py` (path traversal fix + event emission)
- `memory/schemas.py` (importance fields)
- `memory/storage.py` (importance functions)
- `memory/retrieval.py` (importance integration + budget)
- `memory/token_economics.py` (optimize_context)
- `memory/__init__.py` (exports)
- `autonomy/loki` (event emission)
- `api/routes/health.ts` (memory context)
- `vscode-extension/src/extension.ts` (memory view)
- `vscode-extension/package.json` (view contribution)

