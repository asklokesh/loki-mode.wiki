# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Executive Summary (v5.5 - v5.15)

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

## [5.15.0] - 2026-02-02

### Added - Complete Memory System Implementation

**Major release: Full implementation of the 3-tier memory system documented in references/memory-system.md.**

#### Memory Engine (memory/)
- **Episodic Memory**: Store and retrieve task execution traces
- **Semantic Memory**: Pattern extraction and anti-pattern tracking
- **Procedural Memory**: Reusable skill templates
- **Progressive Disclosure**: 3-layer system (index ~100 tokens, timeline ~500 tokens, full details)
- **Token Economics**: Track discovery vs read tokens, calculate savings
- **Vector Search**: Optional embedding-based similarity (sentence-transformers)
- **Consolidation Pipeline**: Automatic episodic-to-semantic transformation
- **Zettelkasten Linking**: Cross-reference patterns with relations

#### CLI Commands (loki memory)
- `loki memory index [rebuild]` - View/rebuild index layer
- `loki memory timeline` - View timeline layer
- `loki memory consolidate [hours]` - Run consolidation pipeline
- `loki memory economics` - View token usage metrics
- `loki memory retrieve <query>` - Test task-aware retrieval
- `loki memory episode <id>` - View full episode details
- `loki memory pattern [id]` - List/view semantic patterns
- `loki memory skill [name]` - List/view procedural skills
- `loki memory vectors [rebuild]` - Manage vector indices

#### API Endpoints
- `GET /api/memory` - Memory summary
- `GET /api/memory/index` - Index layer
- `GET /api/memory/timeline` - Timeline layer
- `GET /api/memory/episodes` - List episodes
- `GET /api/memory/patterns` - List patterns
- `GET /api/memory/skills` - List skills
- `POST /api/memory/retrieve` - Query memories
- `POST /api/memory/consolidate` - Trigger consolidation
- `GET /api/memory/economics` - Token economics

#### RARV Integration
- Memory context injected before each task execution
- Episode traces stored after task completion
- Automatic consolidation on session completion

#### Files Added
- `memory/` - Complete Python memory system package
- `memory/layers/` - Progressive disclosure implementation
- `api/routes/memory.ts` - Memory API endpoints
- `api/types/memory.ts` - TypeScript types
- `tests/test-memory-*.sh` - Comprehensive test suite (77 tests)

---

## [5.14.1] - 2026-02-02

### Fixed - Peer Review (5 Opus Agents)

Consolidated fixes from 5 parallel Opus review agents analyzing all v5.14.0 changes.

#### Critical Fixes
- **run.sh**: Fixed `date -Iseconds` to portable `date -u +%Y-%m-%dT%H:%M:%SZ` (macOS BSD compat)
- **voice.sh**: Fixed osascript shell injection vulnerability with proper escaping
- **api-server.js**: Added port validation (range 1-65535, handles NaN/edge cases)
- **VS Code types**: Fixed HealthResponse to match actual server response

#### Additional Fixes
- **voice.sh**: Fixed whisper local output path with `--output_dir` flag
- **api-server.js**: Added logs endpoint line validation (positive, capped at 10000)
- **blog/index.html**: Removed hardcoded version range in changelog description

---

## [5.14.0] - 2026-02-02

### Added - Voice Input Support

**Dictate PRDs using voice instead of typing. Supports multiple transcription backends.**

#### CLI Commands
- `loki voice status` - Check voice input capabilities
- `loki voice listen` - Listen and transcribe voice input
- `loki voice dictate [FILE]` - Guided PRD dictation
- `loki voice speak MESSAGE` - Text-to-speech output
- `loki voice start [FILE]` - Dictate PRD and start Loki Mode immediately

#### Supported Backends
- **macOS Dictation** - Native system dictation (System Settings > Keyboard > Dictation)
- **Whisper API** - OpenAI Whisper cloud transcription (requires OPENAI_API_KEY)
- **Local Whisper** - Offline transcription (pip install openai-whisper)

#### Platform Support
- macOS: Full support (Dictation, Whisper API, local Whisper, TTS via `say`)
- Linux: Whisper API and local Whisper (TTS via espeak/festival)
- Windows: Not yet supported

#### Features
- Guided PRD creation with voice prompts
- Text-to-speech feedback during dictation
- Secure temp file handling with automatic cleanup
- POSIX-compatible (works with bash 3.2 on macOS)

#### New Files
- `autonomy/voice.sh` - Voice input module

### Fixed - API Server and VS Code Extension

#### API Server (v1.2.0)
- Fixed CORS to include DELETE method for cross-origin requests
- Added proper `--port` and `-p` flag parsing (also accepts bare number)
- Added body size limit (1MB default, configurable via LOKI_API_MAX_BODY)
- Fixed SSE connection leak with proper cleanup on close/error/finish

#### VS Code Extension
- Fixed type definitions to match actual api-server.js response format
- StatusResponse now matches flat server response (state, pid, statusText, etc.)
- StartResponse, StopResponse, PauseResponse, ResumeResponse updated to flat format
- Added 'stopping' state to SessionState type
- Marked injectInput() as deprecated (/input endpoint not yet implemented)
- Updated StatusApiResponse validator for backward compatibility

#### run.sh Cross-Platform Compatibility
- Added bash version check at script startup (warns if bash < 3.2)
- Added explicit shell compatibility check (rejects sh/dash/zsh)
- Improved parallel mode error message with upgrade instructions for all platforms
- Documented bash 3.2+ requirement for standard mode, bash 4+ for parallel mode
- Confirmed compatibility with macOS (bash 3.2), Linux, and WSL
- Fixed `date -Iseconds` to use portable `date -u +%Y-%m-%dT%H:%M:%SZ` format (macOS compat)
