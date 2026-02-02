# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Executive Summary (v5.6 - v5.14)

- **Voice Input Support** - Dictate PRDs using macOS Dictation, Whisper API, or local Whisper
- **Multi-Channel Notifications** - Real-time Slack, Discord, and webhook alerts for session events
- **Enterprise Authentication** - Optional token-based API security with SHA256 hashing
- **Audit Logging** - Automatic JSONL audit trail with rotation for compliance
- **Cross-Project Learning** - AI learns patterns and mistakes across all projects automatically
- **Kanban Dashboard** - Web-based drag-and-drop task management with real-time updates
- **GitHub Issue Automation** - Convert GitHub issues to PRDs and auto-start sessions
- **VS Code Extension** - Integrated chat, logs, and session control in your IDE
- **Docker Sandbox** - Secure isolated execution with seccomp profiles
- **Docker Deployment** - Production-ready containerization with health checks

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

#### New Files
- `autonomy/notify.sh` - Multi-channel notification module
- `autonomy/NOTIFY_INTEGRATION.md` - Integration guide

---

## [5.12.0] - 2026-02-02

### Added - Enterprise Features (Optional)

**New opt-in enterprise features for organizations deploying Loki Mode at scale.**

All enterprise features are disabled by default and can be enabled via environment variables:
- `LOKI_ENTERPRISE_AUTH=true` - Enable token-based authentication
- `LOKI_ENTERPRISE_AUDIT=true` - Enable audit logging

#### Token-Based Authentication
- Secure token generation with SHA256 hashing and constant-time comparison
- Token scopes and expiration support
- CLI: `loki enterprise token generate/list/revoke/delete`
- API: `/api/enterprise/tokens` endpoints
- Tokens stored in `~/.loki/dashboard/tokens.json` (0600 permissions)

#### Audit Logging
- JSONL-formatted logs with automatic rotation
- Query and summary APIs
- CLI: `loki enterprise audit summary/tail`
- API: `/api/enterprise/audit` endpoints
- Logs stored in `~/.loki/dashboard/audit/`

#### Cross-Project Registry
- Auto-discovery of projects with `.loki` directories
- Health checks and status tracking
- CLI: `loki projects list/add/remove/discover/sync/health`
- API: `/api/registry/*` endpoints
- Registry stored in `~/.loki/dashboard/projects.json`

#### Docker Deployment
- Multi-stage build (Node frontend + Python backend)
- Non-root user for security (appuser)
- Health checks using Python urllib
- `docker-compose.yml` included for easy deployment

### Security
- Constant-time token comparison to prevent timing attacks
- Input validation (empty names, negative expires, max lengths)
- Pydantic Field constraints for API validation
- Non-root Docker user

### Fixed
- CLI flag parsing validation (names starting with `-`)
- Exit codes for invalid subcommands (now returns 1)
- Enterprise mode warnings when generating tokens without auth enabled

### New Files
- `dashboard/auth.py` - Token authentication module
- `dashboard/audit.py` - Audit logging module
- `dashboard/registry.py` - Cross-project registry
- `dashboard/Dockerfile` - Multi-stage Docker build
- `dashboard/docker-compose.yml` - Docker Compose configuration
- `dashboard/.dockerignore` - Docker build exclusions
