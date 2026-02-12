# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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

### Fixed
- docs/SYNERGY-ROADMAP.md: Replaced deprecated utcnow() with datetime.now(timezone.utc)
- autonomy/hooks/store-episode.sh: Replaced deprecated utcnow() with datetime.now(timezone.utc)
- wiki/Configuration.md: Fixed stale port 9898 to 57374
- wiki/Environment-Variables.md: Marked LOKI_API_PORT as deprecated (unified port 57374)
- SKILL.md: Updated Planned Features table to reflect implemented status

## [5.34.0] - 2026-02-12

### Added
- Checkpoint/snapshot system with automatic git SHA tracking (v5.34.0)
- Automatic state checkpoints after session completion in run.sh
- `loki checkpoint` CLI with create/list/show/rollback subcommands
- 3 checkpoint REST API endpoints (GET/POST /api/checkpoints)
- Checkpoint retention policy (50 max, auto-prune oldest)
- Pre-rollback safety snapshot before restoring state

### Fixed
- Dockerfile: Added missing COPY for learning/ and templates/ directories
- Dockerfile.sandbox: Added missing COPY for learning/ and templates/ directories
- Wiki API-Reference: Fixed stale port 9898 references (now 57374)
- Wiki API-Reference: Updated CORS documentation to reflect v5.33.0 security defaults
- Wiki API-Reference: Updated technology from Node.js to Python/FastAPI

## [5.33.0] - 2026-02-11

### Fixed - Critical (5)
- run.sh: PAUSE file deleted before handle_pause() checks it (#4)
- run.sh: LOKI_HUMAN_INPUT never cleared after use, repeats every iteration (#5)
- memory/engine.py: Naive vs timezone-aware datetime crashes consolidation (#1)
- memory/engine.py+storage.py: Episode filename format mismatch breaks consolidation (#2)
- mcp/server.py: Local mcp/ package shadows pip SDK via importlib.util bypass (#3)

### Fixed - High (13)
- dashboard/server.py: time_range parameter ignored in _read_events() (#6)
- dashboard/server.py: Default 0.0.0.0 bind with CORS * exposes control endpoints (#7)
- dashboard/server.py: No agent_id sanitization in signal file writes (#8)
- dashboard/control.py: Default port 8420 changed to 57374 (#58)
- dashboard-ui: Memory browser Close/Consolidate/Refresh buttons non-functional (#9)
- dashboard-ui: Invalid nested CSS from getBaseStyles() inside :host {} (#10)
- vscode-extension: Dashboard auto-start polls wrong port 9898 vs 57374 (#11)
- vscode-extension: Wrong field mapping for /status API response (#12)
- mcp/server.py: id(kwargs) timing key never matches, memory leak (#13)
- run.sh: Queue format mismatch between GitHub import and init (#14)
- autonomy/loki: loki api start never creates logs directory (#15)
- completion-council.sh: State records verdict before anti-sycophancy override (#16)
- run.sh: Force-review approval skips COMPLETED marker and report (#17)

### Fixed - Medium (22)
- memory/retrieval.py: Namespace-unaware direct path access bypasses storage (#19)
- memory/vector_index.py: In-place normalization corrupts stored embeddings (#20)
- dashboard/server.py: get_episode() missing dir existence check (#21)
- dashboard/server.py: get_skill() missing dir existence check (#22)
- dashboard/server.py: Inconsistent LOKI_DIR resolution (#23)
- dashboard-ui: detach() creates new function, event listener never removed (#24)
- dashboard-ui: .toUpperCase() on potentially non-string value (#25)
- dashboard-ui: stopPolling() kills shared singleton polling (#26)
- dashboard-ui: Council polls every 3s ignoring tab visibility (#27)
- dashboard-ui: Agent JSON in onclick breaks with special chars (#28)
- dashboard-ui: Full DOM rebuild every 3s disrupts interaction (#29)
- autonomy/loki: Wrong Gemini package name @anthropic-ai -> @google (#30)
- autonomy/loki: Codex help shows legacy flag instead of --full-auto (#31)
- autonomy/loki: Gemini help shows --yolo instead of --approval-mode=yolo (#32)
- autonomy/loki: shift 2 crash on missing option value (#33)
- autonomy/loki: Single quotes in user input break inline Python (#34)
- autonomy/loki: --project filter dropped in recursive show all (#35)
- autonomy/loki: Unescaped user input in notification JSON (#36)
- hooks/validate-bash.sh: $ anchors bypass dangerous patterns (#37)
- hooks/track-metrics.sh: TOOL_NAME raw in JSON without escaping (#38)
- events/emit.sh: Failed shift 3 re-processes args as payload (#39)
- docker-compose.yml: Named volume shadows bind-mounted .loki/ (#41)

### Fixed - Low (9)
- memory/storage.py: Lock files never cleaned up, prevent dir removal (#42)
- dashboard/server.py: evidence_file.read_text() unprotected by try/except (#43)
- dashboard/server.py: kill_agent() returns HTTP 200 on failure (#44)
- dashboard-ui: 5 components missing customElements.get() guard (#45)
- mcp/server.py: Version hardcoded to 5.25.0 (#46)
- mcp/server.py: Integer division makes durations always 0 (#47)
- run.sh: Non-atomic writes to dashboard-state.json (#48)
- run.sh: PRD paths with special chars break JSON (#49)
- hooks/validate-bash.sh: Trailing newline in logged JSON (#51)
- events/emit.sh: Key names not JSON-escaped (#52)
- hooks/quality-gate.sh: TODOS count becomes "0\n0" (#53)
- completion-council.sh: COUNCIL_SIZE>3 assigns empty role (#54)

### Added
- completion-council.sh: council_evaluate_member() function for test/convergence/error checks
- completion-council.sh: council_aggregate_votes() function with 2/3 majority logic
- completion-council.sh: council_devils_advocate_review() with 5 skeptical checks
- completion-council.sh: council_evaluate() orchestration entry point
- Dockerfile: Missing COPY for providers/, memory/, events/ (#18)
- Dockerfile.sandbox: Missing COPY for memory/, events/ (#55)
- package.json: learning/ added to npm files whitelist (#56)
- .npmignore: Exclude __pycache__, test files, .loki/ (#57)

