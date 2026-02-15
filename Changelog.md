# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [5.43.0] - 2026-02-15

### Fixed
- CLI: Added missing `syslog` command (was documented but not implemented)
- CLI: Added 7 missing commands to bash completions (checkpoint, watchdog, audit, metrics, secrets, github, syslog)
- Dashboard API: session.json writes now use atomic_write_json to prevent race conditions
- Dashboard frontend: Added 5 missing council API methods to loki-api-client.js (state, verdicts, convergence, report, force-review)
- Dashboard frontend: Fixed event listener leak in task board component on re-setup
- Dashboard frontend: Fixed model pricing mutation across instances (moved to instance-level state)
- Dashboard frontend: Fixed keyboard shortcut help overlay to include Context (9) and Notifications (0)
- GitHub Actions: Fixed base64 -w 0 portability (release.yml now uses base64 | tr -d '\n')
- GitHub Actions: Updated deprecated model ID in wiki-sync.yml to claude-sonnet-4-5-20250929
- npm: Fixed Python __pycache__ files leaking into package (added prepack cleanup + .npmignore patterns)
- Versions: Fixed learning/__init__.py version (was 1.2.0, now matches release), added missing __version__ to memory/__init__.py
- Runtime: Added provider CLI validation in completion-council.sh before council invocations

### Added
- 8 enterprise documentation files: network-security.md, authentication.md, authorization.md, metrics.md, git-workflow.md, audit-logging.md, siem-integration.md, openclaw-integration.md
- wiki/Changelog.md linking to main CHANGELOG.md

## [5.42.2] - 2026-02-15

### Changed
- Autonomi parent brand added across all surfaces (README, SKILL.md, Dockerfiles, package.json, wiki, docs, VSCode extension)
- GitHub Pages redirects to autonomi.dev
- Homepage URL updated to autonomi.dev
- Re-recorded demo with full v5.42 feature showcase (CLI, dashboard, agents, council, memory)
- GitHub Pages color palette updated to indigo/blurple design system

## [5.42.1] - 2026-02-14

### Fixed
- Orphan dashboard process: added async watchdog that checks session PID every 30s and self-terminates if session is gone (prevents dashboard surviving after SIGKILL)

## [5.42.0] - 2026-02-14

### Fixed
- Cost tab always showing zeros: efficiency files now include token counts from context tracker
- Learning tab empty: success patterns and tool efficiency now read from `.loki/learning/signals/`
- Cost API fallback reads `.loki/context/tracking.json` instead of nonexistent `state.tokens`
- Token totals added to `dashboard-state.json` for overview display
- `track_context_usage()` now runs BEFORE efficiency file write so token data is available
- Learning metrics, trends, signals, aggregation all merge data from both event bus and signals directory

## [5.41.0] - 2026-02-13

### Added
- GitHub sync-back: `sync_github_status()` wired into iteration loop and session lifecycle
- GitHub PR creation: `create_github_pr()` called on successful session end (`LOKI_GITHUB_PR=true`)
- GitHub task export: `export_tasks_to_github()` available via CLI
- Deduplication log at `.loki/github/synced.log` prevents duplicate issue comments
- `sync_github_completed_tasks()` batch syncs all completed GitHub tasks after each iteration
- `sync_github_in_progress_tasks()` notifies GitHub when imported issues are being worked on
- `loki github` CLI command with 4 subcommands: sync, export, pr, status
- Dashboard API: `/api/github/status`, `/api/github/tasks`, `/api/github/sync-log`
- Comprehensive CLI reference wiki with copy-paste examples for all commands

### Fixed
- Misleading "API credits" wording in no-PRD confirmation prompt
- GitHub integration status changed from "Planned" to "Implemented" in SKILL.md

## [5.40.1] - 2026-02-13

### Fixed
- OIDC JWT signature validation - fail-closed by default, explicit opt-in for skip
- Provider allowlist and PRD path traversal validation in control API
- Rate limiter memory leak - key eviction with max_keys=10000 limit
- WebSocket connection limit - configurable MAX_CONNECTIONS (default 100)
- Dashboard log stream memory leak - proper event listener cleanup in disconnectedCallback
- Cross-platform millisecond timestamps in event emitter (GNU date, python3, fallback)
- Events.jsonl streaming with 10MB/10000 event size limits to prevent OOM
- Registry discovery max_depth bounded to 1-10 range
- Flock-based session locking to prevent TOCTOU race conditions (with PID fallback)
- Atomic JSON writes with fcntl.flock for control API state files
- Bash validation hook: additional bypass pattern detection
- Telemetry file permissions set to 0600 for sensitive data
- API client global listener cleanup to prevent memory leaks on destroy
- Rate limiting on token/sync/aggregate/ws read endpoints
- Registry symlink traversal prevention
- SHA-256 instead of MD5 for project ID hashing
- Events.jsonl 50MB log rotation with single backup

## [5.40.0] - 2026-02-14

### Added
- Context window tracking: parses Claude session JSONL to track token usage per RARV iteration
- Context tracker dashboard component with gauge, timeline, and breakdown tabs
- SVG circular progress ring showing context window usage percentage with color thresholds
- Per-iteration token timeline with compaction event markers
- Token breakdown view (input/output/cache_read/cache_creation) with cost per iteration
- Notification trigger system with 6 built-in triggers (budget, context, sensitive files, quality gates, stagnation, compaction frequency)
- Notification center dashboard component with feed and trigger management tabs
- 5 new API endpoints: /api/context, /api/notifications, /api/notifications/triggers (GET+PUT), /api/notifications/{id}/acknowledge
- Context and notification data included in dashboard-state.json
- New files: autonomy/context-tracker.py, autonomy/notification-checker.py
- New components: loki-context-tracker, loki-notification-center
- Keyboard shortcuts: Cmd+9 (Context), Cmd+0 (Notifications)

### Fixed
- Docker build failure: UID 1000 conflict with NodeSource-created user (useradd now checks for existing UID)

## [5.39.1] - 2026-02-13

### Fixed
- API key validation no longer blocks CLI tools (claude/codex/gemini use their own login sessions)
- Validation only enforced inside Docker/Kubernetes where CLI login is unavailable

## [5.39.0] - 2026-02-12

### Added
- Anonymous usage telemetry via PostHog (opt-out: LOKI_TELEMETRY_DISABLED=true or DO_NOT_TRACK=1)
- Telemetry tracks: installs, session starts/ends, CLI commands, dashboard starts (anonymous, no PII)
- New files: autonomy/telemetry.sh (bash), dashboard/telemetry.py (Python)
- Telemetry integrated in: run.sh, loki CLI, dashboard server, npm postinstall
- Self-hosted endpoint support via LOKI_TELEMETRY_ENDPOINT env var

### Security
- Fixed JSON injection in audit_log() and save_learning() functions (run.sh) - user input now escaped via jq or sed fallback
- Added auth protection (require_scope("control")) to 5 unprotected POST endpoints in dashboard server
- Fixed Dockerfile: replaced curl-pipe-bash NodeSource install with GPG-verified approach matching Dockerfile.sandbox
- Fixed budget.json written before numeric validation (could produce malformed JSON)
- Fixed sandbox.sh md5sum/md5 pipeline fallback (empty hash on macOS)

### Fixed
- Docker: docker-compose.yml volume mounts target /home/loki/ instead of /root/ (non-root user since v5.36.0)
- Docker: dashboard/Dockerfile and docker-compose.yml updated from stale port 8420 to unified 57374
- Docker: dashboard/Dockerfile now copies secrets.py, control.py, run.py (was crashing on startup)
- Docker: dashboard docker-compose.yml healthcheck uses python instead of missing curl
- Docker: Added COPY integrations/ to both Dockerfiles and EXPOSE 57374 to main Dockerfile
- Docker: Added --chown=loki:loki to all COPY directives in main Dockerfile
- npm: Added mcp/ and completions/ to package.json files array (were missing from npm installs)
- CLI: Added 4 missing subcommands to loki help (checkpoint, projects, audit, enterprise)
- CLI: Fixed loki metrics curl crash under set -euo pipefail
- CLI: Fixed stale port 8420 in dashboard/run.py and 13 frontend wrapper files
- Dashboard: Fixed updateThemeLabel() -> updateThemeUI() JS runtime error on keyboard shortcut
- Dashboard: FastAPI version now reads from __version__ instead of hardcoded 0.1.0
- Dashboard: Audit log integrity chain now recovers last hash on server restart
- Dashboard: dashboard-ui package.json version synced to 1.3.0
- Release: GitHub release zip now includes events/, templates/, learning/, mcp/, completions/, integrations/
- run.sh: Fixed unreliable $? after || chain in create_worktree
- run.sh: Replaced useless cat|head with direct head in PRD loading
- docker-compose.yml version comment updated from v5.32.2 to v5.39.0
- providers/claude.sh context window comment clarified
