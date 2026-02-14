# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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

## [5.38.0] - 2026-02-12

### Added
- Branch protection: agent sessions auto-create feature branches (LOKI_BRANCH_PROTECTION=true), PR creation via `gh`
- Agent action audit trail: JSON lines log at .loki/logs/agent-audit.jsonl (cli_invoke, git_commit, session events)
- `loki audit` CLI with log/count/help subcommands
- Prometheus/OpenMetrics /metrics endpoint with 9 metrics (session_status, iterations, tasks, agents, cost, events, uptime)
- `loki metrics` CLI to fetch metrics from dashboard
- Log integrity chain hashing: SHA-256 tamper-evident audit entries with verify_log_integrity()
- Network security wiki documentation (Docker isolation, Kubernetes NetworkPolicy)
- OpenClaw bridge foundation: event schema mapping (15 event types), file watcher, CLI skeleton
- integrations/openclaw/bridge/ package with __main__.py entry point

### Fixed
- loki_agents_total Prometheus metric type corrected from counter to gauge
- Python 3.8 compat: removed dict|None type hints in OpenClaw bridge and Pydantic models
- Added python3 guard in audit_agent_action() for systems without Python

## [5.37.1] - 2026-02-12

### Security
- WebSocket /ws endpoint now requires token query param when enterprise auth or OIDC enabled (closes unauthenticated WS gap)
- RBAC role model: admin, operator, viewer, auditor roles with scope hierarchy (* > control > write > read)
- Removed SETUID/SETGID Docker capabilities from sandbox (unnecessary for non-root UID 1000)
- CORS wildcard warning logged when LOKI_DASHBOARD_CORS set to *

### Added
- Syslog audit log forwarding via LOKI_AUDIT_SYSLOG_HOST/PORT/PROTO (fire-and-forget, off by default)
- Role parameter on token generation (generate_token(role="viewer"))
- resolve_scopes() and list_roles() functions in auth module

### Fixed
- Gemini provider PROVIDER_RATE_LIMIT_RPM changed from hardcoded 60 to configurable ${LOKI_GEMINI_RPM:-15} (free tier default)
- Gemini model name comment updated to note preview status

## [5.37.0] - 2026-02-12

### Added
- Dashboard: TLS/HTTPS support via LOKI_TLS_CERT and LOKI_TLS_KEY environment variables
- Dashboard: OIDC/SSO authentication support (experimental, claims-based JWT validation)
- Dashboard: Budget and cost limit controls (/api/budget endpoint, LOKI_BUDGET_LIMIT env var)
- Dashboard: Process supervision and watchdog (/api/health/processes endpoint)
- Dashboard: Secret management module with Docker/K8s mount support (/api/secrets/status)
- Dashboard: Auth info endpoint showing enabled auth methods (/api/auth/info)
- CLI: `loki secrets` command (status, validate, help)
- CLI: `loki watchdog` command (status, help)
- CLI: TLS flags (--tls-cert, --tls-key) on dashboard start
- CLI: Enterprise status shows OIDC/SSO configuration
- Audit logging enabled by default (disable with LOKI_AUDIT_DISABLED=true)
- OpenClaw integration skill (integrations/openclaw/) with status polling and progress formatting
- Wiki: Environment variables documentation for all new enterprise features
- Wiki: Updated audit logging documentation for default-on behavior

### Security
- auth.py: Runtime warning when OIDC enabled without cryptographic signature verification
- run.sh: Fixed shell injection in budget limit check (numeric validation + sys.argv passing)
- auth.py: Fixed Python 3.8 compatibility for OIDC JWKS cache type hint

### Changed
- Audit logging now on by default (was opt-in via LOKI_ENTERPRISE_AUDIT, now opt-out via LOKI_AUDIT_DISABLED)

## [5.36.0] - 2026-02-12

### Security
- Dashboard: Wire auth.py to all destructive API endpoints (control/stop, agent/kill, DELETE operations)
- Dashboard: Add rate limiting (10 req/min) on session control and agent management endpoints
- Dashboard: Add per-token random salt to SHA-256 token hashing (backwards compatible with unsalted tokens)
- Dashboard: Add auth scope "admin" on enterprise token revocation endpoint
- Dockerfile: Enable non-root user execution (UID 1000, matching Dockerfile.sandbox pattern)
- sandbox.sh: Fix shell injection in docker_desktop_sandbox_prompt via printf positional args
- run.sh: Document check_command_allowed() security architecture (CLI permission model enforcement)
- requirements.txt: Pin all Python dependencies to exact versions

## [5.35.0] - 2026-02-12

### Added
- Quality gates: 3-specialist code review execution in run.sh with keyword-based selection (v5.35.0)
- CONTINUITY.md: Automatic working memory management updated each iteration (v5.35.0)
- VSCode extension: Checkpoint tree view with create/rollback commands (v5.35.0)
- CLI tests: test-compound-cli.sh for knowledge compounding commands
- CLI tests: test-checkpoint-cli.sh for checkpoint commands
