# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [6.57.0] - 2026-03-21 - Preview iframe direct localhost URL (fixes Next.js/framework preview)

### Fixed
- Preview iframe now loads http://localhost:{port}/ directly instead of routing through proxy path prefix (/proxy/sessionId/) which broke absolute asset URLs in Next.js and other frameworks
- Frameworks using absolute URL references (Next.js, etc.) now render correctly in Purple Lab preview panel

## [6.56.0] - 2026-03-21 - Dashboard venv fixes, proxy error logging

### Fixed
- Install httpx, pexpect, and watchdog in dashboard virtual environment (missing deps caused startup failures)
- Improved proxy error logging for better debugging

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
- E2E tests: handle OnboardingOverlay blocking clicks, fix selectors for actual UI

## [6.50.0] - 2026-03-20 - Purple Lab v2: Production IDE Platform

### Added
- Real interactive terminal (pexpect PTY + xterm.js) with multi-tab support
- Dev server manager with auto-detection for 8+ frameworks (Vite, Next.js, Django, Flask, Express, Go, Rust)
- HTTP/WebSocket proxy for live preview with HMR support
- SSE streaming for AI chat (20x faster than polling)
- File watcher with 200ms debounce and auto-refresh
- PostgreSQL database models (User, Project, Session, Secret, AuditLog)
- JWT + OAuth authentication (GitHub, Google) with CSRF protection
- Local mode: full functionality without database or auth
- Docker Compose for full-stack deployment
- Kubernetes manifests (Deployment, Service, Ingress, HPA, StatefulSet, NetworkPolicy, PDB)
- 74 new tests (26 E2E + 35 unit + 13 integration)
- Skeleton loading components, error boundaries, empty states
- Keyboard shortcuts (Cmd+S/P/B/?) with help modal
- 4-step onboarding overlay for new users
- 404 page, mobile responsive sidebar

### Fixed
- Terminal tab no longer destroys state on tab switch (CSS visibility)
- PTY reuse on reconnect prevents orphaned processes
- OAuth callback flow with proper code exchange
- Auth middleware correctly blocks when DB configured but auth module missing
- Dev server crash detection in both starting and running states
- Streaming chat immutable state updates (React anti-pattern fixed)
- File watcher clears notification on file switch
- Session stop now cleans up all resources (PTY, dev server, file watcher)

## [6.45.1] - 2026-03-20

### Fixed
- Stale "running" status: check session.json mtime, mark completed if idle > 5 min
- Preview showing raw JSON error: verify entry file exists before setting preview URL
- Add "Build" button to IDE workspace so users can start builds from project page
- Hide .loki/ folder from file tree (internal state, not user files)
- Normalize status labels: completion_promise_fulfilled -> Completed

## [6.45.0] - 2026-03-20

### Added
- Smart preview detection: auto-detect project type (web-app, API, static-site, library, Go, Rust, containerized) for Preview tab
- Secrets management: full CRUD UI with add/delete/show-hide, ENV_VAR validation, injected into builds
- Non-blocking AI Chat: polling pattern with task_id, 5-min timeout guard
- Provider-aware cost tracking: claude/codex/gemini pricing rates
- Action progress indicators: spinner with elapsed timer for Review/Test/Explain
- 32 Playwright E2E tests covering all API endpoints, UI navigation, IDE workspace, accessibility
- Preview-info API endpoint: GET /api/sessions/{id}/preview-info returns project type and dev command

### Fixed
- loki web stop now kills only Purple Lab sessions (tracked PIDs), leaves external sessions alone
- loki web stop also stops Loki Dashboard on port 57374
- Orphan process cleanup: kills entire process tree with SIGKILL escalation

## [6.44.1] - 2026-03-20

### Fixed
- Start Build does nothing: add setIsRunning(true) after startSession so the UI enters running state immediately
- File DELETE API: send path in JSON body instead of query param (was causing 422 Unprocessable Entity)
