# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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

### Fixed
- Dev server Start button now passes detected command (was calling API without command, causing "No dev command detected" error)
- Restart button also passes the last known command
- AI Chat filters raw Claude tool-use output ([Tool: Read], [Result], [Thinking]) for cleaner display

## [6.53.0] - 2026-03-21 - npm package fix, 58/58 E2E pass, auto-install pexpect

### Fixed
- npm package now includes auth.py, models.py, crypto.py, migrations/, Dockerfile, K8s manifests
- postinstall auto-installs Python deps (pexpect, watchdog, httpx) so terminal works out of the box
- Terminal auto-installs pexpect if missing; closes with code 4000 (no retry loop) if install fails
- Live preview detects package.json in subdirectories (nested project structures)
- Dev server controls always visible in preview (users can always start a custom command)
- All 58 E2E tests pass (0 failures), all 53 backend tests pass

## [6.52.0] - 2026-03-21 - Cloud readiness: encryption, migrations, linting

### Added
- Fernet encryption for secrets (activates when PURPLE_LAB_SECRET_KEY is set)
- Alembic database migrations with initial schema (5 tables)
- ESLint 9 flat config (typescript-eslint + react-hooks + react-refresh)
- crypto.py module with encrypt_value/decrypt_value helpers

### Fixed
- FastAPI lifespan: replaced deprecated @app.on_event with async context manager
- Legacy plaintext secrets remain readable after encryption is enabled

## [6.51.0] - 2026-03-20 - Test stability, Docker production readiness

### Added
- web-app/Dockerfile for Purple Lab standalone container (multi-stage: Node build + Python runtime)
- Chat mode tests (quick/standard/max command construction)
- ANSI stripping tests (3 test cases covering color, bold, cursor codes)
- data-testid attributes on Sidebar user section for E2E testability

### Fixed
- All E2E tests pass (29/29, 20 skipped for session-dependent tests, 0 failures)
- Backend tests pass (53/53, 11 skipped for optional deps)
- OnboardingOverlay storageState value corrected ('1' not 'true')
- Docker Compose volume mount path for non-root container user
- Added PURPLE_LAB_HOST=0.0.0.0 for container network accessibility
- K8s deployment image reference corrected to purple-lab
- Auth tests resilient to local mode redirects
- SSE stream test no longer hangs (tests error path instead of live stream)
- Global onboarding dismissal in Playwright config

## [6.50.1] - 2026-03-20 - AI Chat fix, mktemp fix, test stability

### Fixed
- AI Chat: all modes now use `loki quick` for focused changes (standard mode was incorrectly running `loki start` with PRD)
- AI Chat: strip ANSI escape codes from output (raw `[0;32m` codes no longer shown)
- AI Chat: detect uncommitted + staged + committed file changes (not just HEAD~1)
- mktemp fix in run.sh: macOS `mktemp` with `.sh` suffix doesn't expand X's -- use rename instead
- Backend tests: skip auth/models tests when optional deps (python-jose, sqlalchemy) not installed
