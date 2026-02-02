# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Executive Summary (v5.5 - v5.14)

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

### Fixed - Peer Review (5 Opus agents)

#### API Server
- Added port validation (range 1-65535, handles NaN and edge cases)
- Added logs endpoint line count validation (positive integers only, cap at 10000)

#### Voice Input (voice.sh)
- Fixed osascript shell injection vulnerability with proper escaping
- Fixed whisper local output path by specifying `--output_dir`
- Added fallback for older whisper versions that output to current directory

#### VS Code Extension
- Fixed HealthResponse type to match actual server response (removed uptime/timestamp)

#### Documentation
- Fixed blog/index.html changelog description (removed hardcoded version range)

---

## [5.13.1] - 2026-02-02

### Fixed
- JSON escaping using Python for guaranteed correctness
- POSIX-compatible boolean normalization for notifications
- Curl timeout and error detection for webhook reliability

## [5.13.0] - 2026-02-02

### Added - Multi-Channel Notifications

**Simple, opt-in notifications to Slack, Discord, and custom webhooks.**

#### Environment Variables
- `LOKI_SLACK_WEBHOOK` - Slack incoming webhook URL
- `LOKI_DISCORD_WEBHOOK` - Discord webhook URL
- `LOKI_WEBHOOK_URL` - Generic webhook URL (POST JSON)
- `LOKI_NOTIFICATIONS` - Enable/disable notifications (default: true)

#### CLI Commands
- `loki notify test` - Send test notification to all channels
- `loki notify slack <message>` - Send to Slack only
- `loki notify discord <message>` - Send to Discord only
- `loki notify webhook <message>` - Send to webhook only
- `loki notify status` - Show configured channels

#### Features
- Non-blocking (curl runs in background)
- Fails silently (won't break session if webhook fails)
- Color-coded messages by event type
- Rich formatting (Slack blocks, Discord embeds)
- Config file support (.loki/config.yaml)

