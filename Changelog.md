# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [5.49.0] - 2026-02-19

### Added
- Config self-protection: validate-bash.sh now blocks deletion/overwrite of .loki/council/, .loki/config.yaml, .loki/logs/bash-audit, .loki/session.lock
- Config self-protection: Docker sandbox mounts .loki/council/ and .loki/config.yaml as read-only
- Council severity-aware error budget: LOKI_COUNCIL_SEVERITY_THRESHOLD (critical/high/medium/low) and LOKI_COUNCIL_ERROR_BUDGET env vars
- Council members now categorize issues by severity (CRITICAL/HIGH/MEDIUM/LOW) in their review output
- Severity-based vote override: REJECT votes on sub-threshold issues automatically converted to APPROVE
- Structured handoff documents: write_structured_handoff() produces JSON schema v1.0.0 alongside markdown
- Handoff JSON includes: schema_version, timestamp, reason, iteration, files_modified, recent_commits, task_status, open_questions, key_decisions, blockers
- load_handoff_context() now prefers JSON handoffs over markdown with graceful fallback
- Structured handoff automatically written at session end

### Changed
- Council dashboard state now includes severity_threshold and error_budget fields
- All defaults are backwards-compatible (severity=low, budget=0.0 = strictest = same as before)

## [5.48.2] - 2026-02-18

### Fixed
- Issue #41: Changed all shell script shebangs from `#!/bin/bash` to `#!/usr/bin/env bash` for macOS Homebrew bash 5.x compatibility
- Issue #41: Dashboard now creates a Python virtualenv at `dashboard/.venv` for PEP 668 compliance (externally-managed-environment)
- Issue #41: All dashboard startup paths (run.sh, loki dashboard start, loki api start, loki serve) use venv with fallback chain
- Issue #42: Softened SKILL.md autonomy rules to prevent agents from ignoring test failures
- Issue #42: Added "Tests are sacred" rule -- agents must never delete or skip failing tests
- Issue #42: Replaced absolute "NEVER ask/wait/stop" directives with constructive guidance that preserves test integrity

## [5.48.1] - 2026-02-16

### Fixed
- Dashboard server auto-installs Python dependencies (fastapi/uvicorn/pydantic/websockets) before starting
- Fixes ModuleNotFoundError on fresh npm/Homebrew installations where FastAPI is not pre-installed
- Applied to all entry points: run.sh start_dashboard, loki dashboard start, loki api start, loki serve

## [5.48.0] - 2026-02-16

### Fixed
- Critical: VSCode extension API endpoint paths corrected (/api/control/* instead of /start, /stop, /pause, /resume)
- Critical: VSCode health check now matches server response ("healthy" not "ok")
- Critical: VSCode response type schemas aligned with server (success/message pattern)
- Critical: JSON backslash escaping in run.sh emit_event and emit_event_json
- Critical: PRD_PATH properly escaped in save_state JSON generation
- Critical: Dashboard server safe int() env var parsing prevents crash on invalid values
- High: Auth added to 5 unprotected write endpoints in dashboard API (projects, tasks, registry)
- High: Convergence log parsing now resilient to malformed lines (per-line try/except)
- High: Bounded events.jsonl read with 10MB cap in trigger_aggregation
- High: Memory retrieval dict mutation fixed with shallow copy (prevents storage pollution)
- High: Atomic writes for token_economics.py (temp file + rename)
- High: Memory counter inflation fixed (only increments for new topics, not upserts)
- High: Atomic writes for agents.json state file in run.sh
- High: loki status --json flag now functional (was silently ignored)
- High: PYTHONPATH added to loki api start command
- High: VSCode apiClient recreated on host/port config change
- Medium: Provider wrapper fails explicitly when loader.sh missing (was silent Claude fallback)
- Medium: Docker credential mount paths corrected (/home/loki/ not /root/) in README and wiki
- Medium: npm test file leak prevention (*_test.ts/*_test.js patterns added to .npmignore)
- Medium: Visibility-aware polling for cost dashboard and context tracker components
- Medium: Memory embedding cache bounded at 10K entries with LRU eviction
- Medium: VSCode VERSION file synced to current version

## [5.47.0] - 2026-02-16

### Added
- Council hard gate: blocks completion when critical PRD checklist items are failing
- Waiver mechanism: add/remove/list waivers for checklist items that should not block completion
- Re-verification: council re-runs checklist verification before every evaluation for fresh data
- Dashboard: gate status banner (BLOCKED/PASSED) in checklist viewer
- Dashboard: waive/unwaive buttons on failing critical/major items
- Dashboard: Council Gate card in overview grid
- API: 4 new endpoints (GET/POST/DELETE waivers, GET council gate status)
- API: auth scopes and rate limiting on waiver mutation endpoints

### Fixed
- Critical: setsid not available on macOS, app runner now falls back gracefully
- Critical: http_check rejected root path "/" as unsafe (default health check path)
- Critical: council hard gate was dead code (council_evaluate never called from council_should_stop)
- Critical: Dockerfile missing chmod +x for new Phase 1-3 scripts
- High: Python dependency installation was async, causing race condition with app start
- High: force-review path bypassed checklist hard gate
- High: missing app_runner_cleanup on normal exit (orphaned processes)
- High: request.client.host crash when behind proxy or Unix socket
- High: _SAFE_PATTERN_RE rejected common regex characters (:, =, <, >, #, quotes)
- High: overview dashboard cards only refreshed on initial load, not during polling
- High: checklist viewer data hash only covered summary, missed item-level changes
- Medium: md5sum without md5 fallback for macOS change detection
- Medium: screenshot endpoint returned raw server path instead of serving file
- Medium: duplicate waiver returned HTTP 200 instead of 409 Conflict
- Medium: waiver reason field not validated for type or length
- Medium: restartApp/stopApp sent undefined body with JSON content-type
- Medium: overview rendered user-supplied strings without HTML escaping
- Medium: app status log detection compared only array length, not content
- Medium: gate-block.json used unguarded ITERATION_COUNT variable

### Changed
- npm test now validates all 6 shell scripts (was 3)
- Council evaluation pipeline: council_should_stop now routes through council_evaluate

## [5.46.0] - 2026-02-16

### Added
- PRD Checklist system: automated requirement tracking from PRD analysis (`autonomy/prd-checklist.sh`, `autonomy/checklist-verify.py`)
- PRD Analyzer: quality scoring, gap detection, assumption tracking (`autonomy/prd-analyzer.py`)
- App Runner: auto-detect, start, restart, and health-check user applications locally (`autonomy/app-runner.sh`)
- App Runner: 10-method detection cascade (Docker Compose, Dockerfile, npm, Python, Go, Rust, Makefile)
- App Runner: watchdog with circuit breaker (5 crash limit), auto-restart on code changes
- Playwright smoke tests: page load verification, JS error detection, screenshot capture (`autonomy/playwright-verify.sh`)
- Dashboard: PRD Checklist viewer component with category accordions, priority badges, verification dots
- Dashboard: App Status component with live status, port/URL display, restart/stop controls
- Dashboard: Verification card on overview showing Playwright pass/fail status
- API: 9 new endpoints (checklist, checklist summary, PRD observations, app-runner status/logs, app restart/stop, Playwright results/screenshot)
- API client: 8 new methods for checklist, app runner, and Playwright APIs
- Council integration: checklist verification and Playwright results as advisory evidence
- Sidebar navigation: PRD Checklist and App Runner pages with keyboard shortcuts

### Fixed
- GitHub Actions: removed invalid example-loki-review.yml that failed on every push (renamed to .yml.example)
- Security: added auth scope requirement on app-runner control endpoints
- Security: command injection prevention in app-runner via _validate_app_command()
- Security: JSON injection prevention in app-runner via _json_escape() helper
- Security: file handle leak in checklist-verify.py http_check

### Changed
- Version bump from 5.43.0 to 5.46.0 across all distribution files (npm, Docker, Homebrew, VSCode, wiki)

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
