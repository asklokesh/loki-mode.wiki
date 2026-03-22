# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [6.61.0] - 2026-03-22 - Purple Lab Security and Reliability Overhaul

### Security
- Fixed critical shell injection vulnerability in dev server startup (shell=True with user input)
- Hardened CORS: restricted methods, headers, and added wildcard origin guard
- Added Pydantic field validator to reject dangerous shell metacharacters in dev commands

### Fixed
- Dashboard /api/projects returning 500 on database errors (added proper error handling)
- Auto-fix tight loop causing resource exhaustion (added exponential backoff + circuit breaker)
- Process cleanup only killing parent process, leaving orphans (now uses process groups via os.killpg)
- 15 silent exception handlers in critical code paths (added logging with traceback)
- Broken skill symlinks after Node.js Homebrew upgrade (enhanced doctor messaging)
- Pydantic V2 deprecation warnings (Config class -> ConfigDict)
- FastAPI regex parameter deprecation (regex= -> pattern=)
- Database init failures silently breaking all DB routes (added error handling and health check)

### Improved
- WebSocket connection limits (MAX_WS_CLIENTS=50, MAX_TERMINAL_PTYS=20)
- PID tracking now covers dev server, auto-fix, and chat processes (not just session)
- Python framework detection reads only first 1KB instead of entire files
- Doctor command now shows broken symlink target and suggests fix

## [6.60.0] - 2026-03-21 - MiroFish Market Validation Integration

### Added
- MiroFish swarm intelligence adapter (`autonomy/mirofish-adapter.py`) for pre-build market validation
- CLI flags: `--mirofish`, `--mirofish-docker`, `--mirofish-rounds`, `--mirofish-timeout`, `--mirofish-bg`, `--no-mirofish`
- Non-blocking background pipeline: ontology generation, graph building, simulation, report generation
- Market validation context injection into RARV prompt with progressive enrichment
- Queue population from MiroFish advisory tasks (risk mitigations, recommendations)
- Docker container management for MiroFish (`loki-mirofish` container)
- Skill documentation (`skills/mirofish-integration.md`) with sentiment interpretation and prioritization rules
- 74 unit tests + 34 E2E integration tests
- `loki doctor` integration for MiroFish health check
- AGPL-3.0 license boundary maintained: HTTP-only communication, zero code import

## [6.59.0] - 2026-03-21 - AI Chat as Real Agent Interface + Auto-Fix Error Loop

### Added
- Error-aware chat: AI chat now auto-injects dev server errors and quality gate failures into context
- Auto-fix loop: dev server crashes trigger automatic error repair (up to 3 attempts with circuit breaker)
- Fix endpoint: POST /api/sessions/{id}/fix for manual error fixing via UI
- Fix Error button: appears in preview when dev server crashes, triggers AI-powered error repair
- Auto-fix status indicator: shows real-time progress of automatic error repair in preview panel
- Structured chat output: file changes, commands, and text are categorized and displayed separately
- Collapsible long output: chat messages over 30 lines show "Show all" toggle
- npm noise filtering: removes npm warn/notice lines from chat output

## [6.58.1] - 2026-03-21 - fix: persist config selections, hide empty activity tabs

### Fixed
- Persist config selections across sessions
- Hide empty activity tabs in dashboard UI

## [6.58.0] - 2026-03-21 - 3-dot project menu, static file fix, Docker-first, UI polish

### Added
- 3-dot context menu on project cards (Open, Open in new tab, Copy path, Delete)
- Docker Compose as highest-priority dev server detection (isolated containers)
- LLM instructed to generate Dockerfile + docker-compose.yml for all projects
- Docker cleanup on project deletion (docker compose down --volumes)
- Expo/React Native QR code preview for Expo Go mobile testing
- 7 new framework detections (Spring Boot, Rails, Laravel, Phoenix, Swift, Expo, static HTML)
- Auto-install npm/pip dependencies before dev server start

### Fixed
- Static file serving: replaced broken StaticFiles mount with direct catch-all serving
- Preview iframe points directly to localhost:port (fixes CSS/JS for Next.js and all frameworks)
- Preview URL bar shows path only, not full http://localhost:3000/
- beforeunload dialog suppressed globally (was blocking page refresh)
- Dev server Start button passes detected command to API
- Dev server searches subdirectories for package.json
- preview-info returns "npm run dev" instead of raw script content
- AI Chat filters raw Claude tool-use output
- Dashboard venv installs httpx/pexpect/watchdog
- Proxy error handler with logging (catches actual errors instead of generic 500)

## [6.57.2] - 2026-03-21 - Docker-first dev server, multi-select delete, Expo QR, 7 framework detections

### Added
- Docker Compose detection as highest-priority dev server strategy (isolated containers, no port conflicts)
- Multi-select delete for projects: checkbox on hover, Select All / Clear / Delete(N) bulk actions, red ring highlight on selected cards
- Delete projects from Projects page (trash icon, confirmation dialog, full cleanup: files, node_modules, processes, PTY, dev server)
- Expo/React Native QR code preview for Expo Go mobile testing
- Java/Spring Boot detection (Maven + Gradle with wrapper support)
- Ruby on Rails detection
- PHP/Laravel detection
- Elixir/Phoenix detection
- Swift/Vapor detection
- Static HTML fallback (python3 -m http.server)
- Port detection patterns for Tomcat, Rails, Laravel, Phoenix
- LLM instructed to generate Dockerfile + docker-compose.yml for all new projects

### Changed
- Delete and select buttons always visible on project cards (not just on hover)
- Preview URL bar shows path only, not full localhost URL

## [6.57.1] - 2026-03-21 - Remove beforeunload warning on PRD page refresh

### Fixed
- Remove beforeunload warning on PRD page refresh (content persisted to sessionStorage)

## [6.57.0] - 2026-03-21 - Preview iframe direct localhost URL (fixes Next.js/framework preview)

### Fixed
- Preview iframe now loads http://localhost:{port}/ directly instead of routing through proxy path prefix (/proxy/sessionId/) which broke absolute asset URLs in Next.js and other frameworks
- Frameworks using absolute URL references (Next.js, etc.) now render correctly in Purple Lab preview panel

## [6.56.0] - 2026-03-21 - Project delete, Expo QR, stack-agnostic detection

### Added
- Delete projects from Projects page (trash icon, confirmation dialog, full cleanup: files, node_modules, processes, PTY, dev server)
- Expo/React Native QR code preview for Expo Go mobile testing
- Java/Spring Boot detection (Maven + Gradle with wrapper support)
- Ruby on Rails detection
- PHP/Laravel detection
- Elixir/Phoenix detection
- Swift/Vapor detection
- Static HTML fallback (python3 -m http.server)
- Port detection patterns for Tomcat, Rails, Laravel, Phoenix

### Fixed
- Preview iframe points directly to localhost:port (fixes CSS/JS asset loading for all frameworks)
- beforeunload dialog suppressed globally (was blocking page refresh)
- Proxy error handler with logging (catches and reports actual errors instead of generic 500)
- Dashboard venv installs httpx/pexpect/watchdog (proxy was crashing with ModuleNotFoundError)

## [6.55.0] - 2026-03-21 - Auto-install deps, portless, dev server fixes

### Added
- Auto-install dependencies before starting dev server (npm install if node_modules missing, pip install if requirements.txt)
- Portless integration for named .localhost URLs (optional, falls back gracefully)
- Dev server searches subdirectories for package.json (nested project structures)

### Fixed
- Preview-info returns "npm run dev" instead of raw script content ("next dev" failed because next is a local dep)
- Dev server Start button now passes the detected command to the API
- Dev server start endpoint returns 400 with message instead of crashing with 500
- Dev server Restart button passes last known command
- AI Chat filters raw Claude tool-use output ([Tool: Read], [Result], etc.)

## [6.54.0] - 2026-03-21 - Dev server Start fix, AI Chat noise filter
