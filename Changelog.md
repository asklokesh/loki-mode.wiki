# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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
