# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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
- File SAVE API: include path in request body alongside content (was missing, causing 422)
- Config tab provider buttons: add onClick handler, api.setProvider call, and active state highlighting
- _kill_orphan_loki_processes: run via executor to avoid blocking the event loop

### Removed
- Header.tsx: deleted as dead code (unused component)

## [6.44.0] - 2026-03-20

### Added
- Workspace tab system in Project Workspace: Code, Preview, Config, Secrets, PRD tabs for structured navigation
- Build controls: Stop, Pause, Resume buttons with real-time session status polling
- Full process tree cleanup on `loki web stop`: SIGTERM then SIGKILL for all loki-run child processes

### Changed
- File tree visibility improvements: larger chevrons, more readable file size labels, higher contrast delete button
- Orphan process cleanup now kills entire process trees (catches claude/codex/gemini child processes that survive parent death)

## [6.43.0] - 2026-03-20

### Added
- Context menu on file tree (right-click for Open, Preview, Run Tests, View Docs, Delete)
- Template prefill: selecting a template on the Templates page now pre-populates the PRD input on Home
- AI chat panel: added Max mode alongside Quick and Standard
- Preview URL bar with history (back/forward navigation) in Project Workspace

### Changed
- ProjectWorkspace preview panel now tracks navigation history with back/forward controls and editable URL bar
- PRDInput accepts initialPrd prop to support template injection from TemplatesPage


## [6.42.0] - 2026-03-20

### Added
- Multi-page web app: Projects page (session browser with filtering), Templates page (13 PRD templates with categories), Settings page (provider selection, version info)
- AI Chat panel: in-session conversational interface using `loki quick` for mid-run steering and clarifications
- Activity panel: real-time activity feed showing agent actions as they happen
- Cost tracker: live token usage and cost display per session
- UI component library: Badge, Button, Card, ContextMenu, IconButton shared components
- URL-based routing for all web app pages (react-router)

### Changed
- Home page refactored to dedicated HomePage component with improved layout
- All web app components updated for consistency with new UI library

## [6.41.0] - 2026-03-19

### Added
- Tab system: open multiple files simultaneously, click tabs to switch, close tabs with unsaved changes warning, modified indicator dot on tabs
- Quick Open (Cmd/Ctrl+P): fuzzy file search modal -- type to filter, Enter to open, Escape to close
- Preview auto-refresh: saving HTML/CSS/JS files automatically reloads the preview iframe
- File tree flattening utility for quick open search index

## [6.40.0] - 2026-03-19

### Added
- Monaco Editor integration in ProjectWorkspace -- full VS Code-grade syntax highlighting for 17+ languages, bracket pair colorization, code folding, smooth scrolling
- Resizable split panes (react-resizable-panels) -- drag to resize file tree, editor, and preview panels independently
- File CRUD API endpoints: PUT (save/update), POST (create file), DELETE (delete file), POST directory (create folder) -- all with path traversal protection and atomic writes
- File create/delete from file tree sidebar (+ File, + Dir buttons, hover X to delete)
- Cmd/Ctrl+S keyboard shortcut to save files
- Unsaved changes indicator (purple dot) and Save button in editor header
- Unsaved changes warning on file switch and back navigation
- Session data auto-refresh after file CRUD operations

### Changed
- ProjectPage lazy-loaded chunk grew from 8KB to 59KB (includes Monaco + resizable panels)
- Editor replaces plain code table viewer -- proper language detection, line numbers, word wrap, folding
- Preview panel is now a resizable pane instead of fixed 50% width

## [6.39.0] - 2026-03-19

### Added
- URL-based project routing: `/project/:sessionId` URLs persist across refresh (React Router)
- Live preview server: `GET /api/sessions/:id/preview/:path` serves project files with correct MIME types, enabling HTML/CSS/JS preview in iframe
- ProjectPage component with lazy loading (code-split 8.4KB chunk)
- Line numbers in code viewer with hover highlighting
- File size and type display in code viewer header
- Scroll position resets when switching files
- Session state persistence: provider, active tab, current PRD survive page refresh via sessionStorage

### Changed
- Session history navigation uses URL (`/project/:id`) instead of in-memory state
- "View Project" button navigates to URL route instead of loading inline
- Preview iframe uses real URL (`/api/sessions/:id/preview/index.html`) instead of srcDoc, so relative CSS/JS/image assets load correctly

## [6.38.5] - 2026-03-19

### Fixed
- `loki web` start/stop/status lifecycle fully robust: start auto-kills orphaned processes blocking the port instead of erroring with "Port already in use"; stop kills processes by port when PID file is missing; status detects orphan processes via port check and shows their PID with cleanup instructions
- All `loki web` subcommands return exit code 0 on success (was returning 1 from lsof/rm failures under set -e)

## [6.38.4] - 2026-03-19

### Fixed
- Purple Lab: file content viewer now works for past sessions -- new `GET /api/sessions/{id}/file?path=` endpoint reads files from completed project directories with path traversal protection (previously only worked during active sessions, returning 400 for past builds)
- Purple Lab: ProjectWorkspace uses session-scoped file endpoint so clicking files in the file tree actually loads content
- Purple Lab: terminal output contained in fixed-height scrollable window (was growing infinitely, pushing page content down)
- Purple Lab: error boundaries wrap all monitoring panels -- component crashes show retry button instead of blanking entire app
- Purple Lab: session state persisted to sessionStorage -- page refresh during active build no longer flashes landing page
- Purple Lab: null guards on agent type and phase toLowerCase calls (fixes TypeError crash when agents have undefined type)

### Added
- ProjectWorkspace component: full IDE-like view with file tree sidebar, code viewer, and HTML preview iframe
- "View Project" primary CTA button after build completes -- opens ProjectWorkspace with file browser
- ErrorBoundary component with retry button for graceful crash recovery

## [6.38.3] - 2026-03-19

### Added
- Project Workspace: full-screen file browser and HTML preview panel after a build completes
- "View Project -- Browse Files and Preview" CTA button appears post-build in the dashboard
- File tree with recursive expand/collapse, language-specific icons, file size display
