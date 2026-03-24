# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [6.74.0] - 2026-03-24 - 120 Commercial UI Enhancements

### Added
- **Landing Page**: Hero constellation animation, typing cursor, social proof with animated counters, showcase carousel, how-it-works 3-step guide, gradient text, floating action hints, warm greeting, footer
- **SVG Chart Library**: 8 pure SVG charts (LineChart, DonutChart, BarChart, HeatMap, GaugeChart, Timeline, RadarChart, Sparkline) + MetricsPage dashboard
- **Design System**: Glassmorphism cards, gradient borders, AnimatedCounter, ProgressRing, Tooltip, Popover, Avatar, Tag, EmptyState, Divider, AnnouncementBanner
- **Build Experience**: SkeletonLoader, BuildCelebration confetti, TokenSparkline, StatusBar, DeviceFrameSelector (desktop/tablet/mobile), PreviewToolbar (zoom/QR/screenshot/fullscreen/console)
- **Navigation**: Breadcrumb, enhanced CommandPalette with fuzzy search, sidebar collapse, tab drag-reorder, project favorites, recent dropdown, page transitions, sticky header
- **AI Personality**: Loki avatar in chat, warm empty states, CSS confetti celebration, loading messages, achievement system, sound effects, time-based greetings, micro-interactions
- **Innovation Features**: BuildReplay with playback controls, ConfidenceIndicator, SmartSuggestions, ProjectHealth A-F grading, FileInsights, CostEstimator, CodeTimeline, ProviderRace, NLSearch, BuildInsights
- **Enterprise**: AdminPage, SystemSettingsPage, UsageAnalytics, APIKeyManager, AuditTrail, UserManagement, ProjectGovernance, ComplianceDashboard
- **Dashboard Advanced**: Activity stream, provider health matrix, pipeline visualizer, memory network graph, cost waterfall, agent leaderboard, enhanced RARV timeline, notification center with bell/badge
- **Onboarding**: ProductTour spotlight, WhatsNew modal, GettingStarted checklist, DocsSidebar with video thumbnails, UserMenu, ActivityFeed, ContextualHelp, FeatureDiscoveryDots, ShareProject, @mention, reactions, typing indicator
- **Mobile**: MobileNav hamburger, MobileBottomNav, swipe gestures, pull-to-refresh, responsive breakpoints, mobile chat overlay, VirtualList, LazyImage, focus trap, escape key stack
- **Marketing**: ShowcasePage (12 projects), ComparePage (18 features), ROI Calculator, Testimonials, Roadmap, ChangelogWidget, NewsletterSignup, OpenSourceStats
- **Templates**: Complete gallery redesign with gradient headers, TemplatePreview modal, TemplateCategories, CustomTemplateCreator wizard, FeaturedTemplates Staff Picks
- **CSS Animations**: 30+ animation classes, useInView hook, AnimateOnScroll, PageTransition, StaggeredList
- **Settings**: Complete 8-category redesign (General, Appearance, Editor, Build, Providers, Shortcuts, Accessibility, About)
- **Content**: 6 demo HTML apps, 5 interactive walkthroughs, product marketing website, enhanced README
- **Homepage**: TrustedBy section, HowItWorks guide, TemplateShowcase, BenefitCards, CTA section, 4-column Footer

## [6.72.0] - 2026-03-24 - Dark Mode, RBAC/Teams, GitPanel, Template Gallery, CI/CD Pipeline, NotificationSystem

### Added
- **BuildActivityFeed** (sprint-2): Real-time build activity stream in Purple Lab dashboard showing agent actions, file changes, and build events as they happen
- **DeployPanel** (sprint-2): Integrated deployment control panel with one-click deploy, environment selection, and live deployment status tracking
- **CheckpointTimeline** (sprint-3): Visual timeline of project checkpoints with diff viewer, restore capability, and checkpoint annotations
- **ChangePreview** (sprint-3): Side-by-side diff preview of pending changes before applying, with syntax highlighting and file tree navigation
- **CommandPalette** (sprint-3): Keyboard-driven command palette (Cmd+K) for instant access to all Purple Lab actions, navigation, and agent commands
- **Dark Mode** (sprint-3): Full dark mode support across the entire Purple Lab dashboard with system preference detection and manual toggle
- **GitPanel** (sprint-4): Integrated Git panel with branch management, commit history, diff viewer, and one-click push/pull operations
- **Template Gallery** (sprint-4): Curated gallery of 21+ PRD templates (SaaS, CLI, Discord bot, mobile, etc.) with preview and instant project creation
- **Screenshot-to-Change** (sprint-4): AI-powered screenshot ingestion that converts visual mockups and design screenshots into implementation tasks
- **NotificationSystem** (sprint-5): Unified in-app notification system with configurable alerts for build status, agent completions, errors, and deployment events
- **Teams** (sprint-5): Multi-user team support with shared projects, activity feeds, and collaborative session management
- **RBAC** (sprint-5): Role-based access control with Admin, Developer, and Viewer roles governing Purple Lab project and agent permissions
- **CI/CD Pipeline** (sprint-5): Built-in CI/CD pipeline configuration with automatic test running, build verification, and deployment gating

### Fixed (117 bugs from 20-agent parallel hunt)
- **CLI** (14 fixes): Shell injection via unquoted paths (x14), PID recycling guard, overwrite protection, division by zero, exit->return (x7)
- **Purple Lab** (8 fixes): Crypto import crash, orphaned processes, path disclosure (x2), arbitrary projectDir, missing size limit, race conditions, input validation
- **Dashboard** (7 fixes): Unauthenticated token endpoint, unauthenticated focus/token-listing endpoints, file handle leak, input validation (x3), asyncio deprecation
- **Memory System** (11 fixes): Non-atomic writes, consolidation locking, schema validation, counter overflow, embedding fallback, vector index rebuild, TOCTOU races (x3)
- **Provider System** (5 fixes): Gemini tier ignored, OAuth health check, stale LOKI_PROVIDER after failover, LOKI_CURRENT_TIER never exported, API key rotation
- **Integration** (11 fixes): Provider not passed to CLI, wrong state file path, WebSocket ping/pong, file watcher false positives, hardcoded provider, temp file leaks, inflated agent counts, JSON format mismatch, stale status
- **Session Lifecycle** (6 fixes): Pause signal delay, stop not waiting for exit, checkpoint validation, re-entrancy guard, atomic session.json, iteration count inflation
- **Docker/Healing** (6 fixes): Health checks, phase transition validation, default case for providers, dead healing hooks, mkdir safety, atomic task writes
- **E2E** (19 fixes): Prompt validation, WebSocket sequencing, chat history, preview reload, temp file leaks, phantom template, template fixes (x12)
- **Architecture** (1 fix): Non-atomic phase write in orchestrator
- **Security**: eval injection flagged, 40+ bare except:pass documented, stale fallback version fixed
- Helm chart appVersion bumped from 5.52.0 to 6.71.1
- 3 competitive analyses: bolt.new, Replit+Lovable, Emergence+Claude Code+Codex (1,806 lines)
- 100 test scenarios: 50 edge cases + 50 enterprise (1,545 lines)

## [6.63.0] - 2026-03-22 - PRD-to-Task Parser with Rich Task Details

### Added
- `populate_prd_queue()` function in `autonomy/run.sh` -- extracts features/requirements from plain PRD markdown into structured task entries with title, description, acceptance criteria, user stories, priority, and project name
- PRD parser runs once (idempotent via `.prd-populated` sentinel) and skips if BMAD/OpenSpec/MiroFish adapters already populated tasks
- Dashboard task API (`GET /api/tasks`) now passes through `acceptance_criteria`, `user_story`, `project`, and `source` fields from queue files
- `track_iteration_start()` enriched to read next pending task and populate iteration entries with current task context (title, description, acceptance criteria, user story)
- `load_queue_tasks()` enhanced to produce rich prompt injection for PRD-sourced tasks including description, acceptance criteria, and user stories (legacy payload format still supported)

## [6.62.1] - 2026-03-22 - State Manager Fixes, CI Stability, Config Mappings

### Fixed
- **State Manager** (7 bugs): ABBA deadlock prevention in refresh_cache, atomic read-modify-write in update_state, correct concurrent_with semantics, singleton race condition with double-checked locking, version cleanup filters orphan temp files, optimistic_update uses deepcopy, _merge_values handles unhashable types
- **Parallel Workflows**: 12 workflow fixes verified and applied (branch naming, merge, signal files)
- **CI Test Stability**: Remove cross-test pkill in memory test suites that killed parallel test runs on CI
- **CI Failures**: Fix memory/engine.py store_pattern (undefined pattern_dict), MCP import check, shellcheck SC2034/SC2064/SC2088, hooks config for all event types
- **Config**: Add 7 missing settings.json -> env var mappings

## [6.62.0] - 2026-03-22 - 215-Bug Mega-Fix: Full Codebase Audit Resolution

### Fixed (215 bugs across 20 components)
- **CLI** (35 bugs): Shell injection via Python interpolation, unbound variable crashes, --mirofish flag eating next arg, template bash 3.2 incompatibility, config type coercion
- **Orchestrator** (28 bugs): ITERATION_COUNT persistence, stale daily log detection, non-atomic state writes, gate escalation PAUSE path, retry counter counting successes
- **Purple Lab** (30 bugs): Dead code after stop_session, missing session.reset(), pexpect NameError, secrets missing in chat, pause state not tracked, pip installing into server env
- **Dashboard** (14 bugs): Unauthenticated token creation, WS close before accept, task state machine missing DONE transitions, file handle leaks, project_id filtering
- **Completion Council** (10 bugs): TOTAL_DONE_SIGNALS not reset, tail -5 dropping VOTE lines, inconsistent thresholds, convergence ignoring commits, inverted logic
- **Memory** (13 bugs): Vector search discarding embeddings, deadlock via nested locks, non-atomic layer writes, float comparison rewrites, progressive retrieval unbounded
- **MCP** (13 bugs): Wrong fallback path, nonexistent sqlite_storage import, L2 distance formula, PRD content discarded, parameter validation
- **Providers** (7 bugs): Gemini frozen model selection, Codex invalid model injection, auto-detect missing Cline/Aider, Gemini output buffering
- **Sandbox** (12 bugs): setsid PID tracking, macOS realpath failure, readonly empty state, API key shell expansion, hardcoded container names
- **Events** (13 bugs): Disconnected event channels, stagnation check never firing, incompatible locking, spin lock blocking Node.js, memory-heavy file reads
- **State Manager** (7 bugs): ABBA deadlock potential, non-atomic update_state, incorrect concurrent_with semantics, singleton race condition
- **Adapters** (10 bugs): BMAD indentation destruction, relative path resolution, MiroFish resume re-running pipeline, OpenSpec duplicate headings
- **Parallel Workflows** (12 bugs): Branch double-prefixing, git add -A staging secrets, non-atomic signal files, merge into wrong branch
- **GitHub/CI** (6 bugs): Security scan flagging removals, VSCode build step, shell test errors hidden, Homebrew SHA256
- **Packaging** (10 bugs): state/ missing from npm tarball, missing chmod +x, only Claude symlink in Docker, shell:true in bin wrapper
- **Templates** (6 bugs): 9 templates missing critical sections, duplicate templates, stale examples, README undocumenting 9 templates
- **Cross-cutting** (12 bugs): Queue file race conditions, non-atomic session.json, log truncation invalidating indices, temp file leaks

### Added
- 43 new CLI bug-fix regression tests (tests/test-bugfix-audit.sh)
- 44 new Purple Lab regression tests (web-app/tests/test_server.py)
- Bug audit report at docs/BUG-AUDIT-v6.61.0.md (215 bugs documented)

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
