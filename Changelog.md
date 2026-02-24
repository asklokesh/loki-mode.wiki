# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [5.54.0] - 2026-02-24

### Added
- Activity Logger: JSONL append-only log with 10MB rotation, thread-safe reads/writes
- Session Diff API: /api/session-diff returns structured change summary since timestamp
- Session Resume dashboard card on Overview page
- Failure Extractor: parses session logs for timeout, verification, retry, and error patterns
- Prompt Optimizer: versioned prompt storage with atomic writes, hot-reload support
- `loki optimize` CLI command for prompt optimization from failure analysis
- Rigour Quality Gate Integration: optional OWASP-compliant scanning in RARV Verify step
- Industry compliance presets: `loki start --compliance healthcare|fintech|government`
- `loki audit scan` CLI command with `--preset` and `--export` flags
- Quality Score dashboard page with sparkline trend, category breakdown, and grade badge
- Prompt Optimizer dashboard component with version tracking
- 10 new API endpoints: activity, session-diff, failures, prompt-versions, prompt-optimize, quality-score, quality-score/history, quality-scan, quality-report

### Fixed
- 50 bugs found and fixed via council review across all new files
- Thread safety: atomic file writes, lock coverage for read/write cycles
- Server stability: lazy-init imports, sync/async correctness, rate limiting on all routes
- CLI robustness: argument validation, HTTP error differentiation, stdin piping for JSON
- Frontend: light theme visibility, API client usage, double-click guards

## [5.53.0] - 2026-02-23

### Changed
- Dashboard redesign: glassmorphism effects, translucent sidebar with backdrop-filter
- Navigation: sidebar now shows/hides sections instead of scrolling (page-based)
- Branding: "Loki Mode / powered by Autonomi" replaces "Autonomi Dashboard"
- Combined Overview + Tasks into single page, Logs + Memory + Learning into Insights
- Keyboard shortcuts updated for 9-section layout
- Refined colors, typography, and border-radius across all 19 dashboard components

## [5.52.4] - 2026-02-23

### Fixed
- Python SDK: remove deprecated license classifier (setuptools 77+ compat)

## [5.52.3] - 2026-02-23

### Fixed
- Python SDK build backend: use `setuptools.build_meta` (compat with Python 3.10-3.13)
- Python SDK license field: SPDX string format (removes setuptools deprecation warning)

## [5.52.2] - 2026-02-23

### Fixed
- SDK package name collision: renamed Python SDK from `autonomi` to `loki-mode-sdk` (PyPI), TypeScript SDK from `@autonomi/sdk` to `loki-mode-sdk` (npm)
- Release workflow now auto-syncs SDK versions from root VERSION file

### Added
- CI test matrix workflow (Node 18/20/22, Python 3.10-3.13, shell tests, Helm lint, dashboard build)
- Weekly integrity audit workflow with auto-issue on failure
- PyPI and npm SDK publishing jobs in release workflow
- Enterprise issue template, discussion templates (Show & Tell, Q&A)
- Show HN draft

## [5.52.1] - 2026-02-21

### Fixed
- Dashboard secrets.py naming collision (renamed to app_secrets.py, unblocked 7 capabilities)
- TypeScript SDK build step (added tsc, compiled dist/)
- MCP server enterprise tools (added 5 enterprise tools, 15 total)
- Shell test failures (fork bomb detection, JSON spacing, macOS grep compat)
- pytest timezone assertion (accepts both Z and +00:00 UTC formats)

## [5.52.0] - 2026-02-21

### Added - Infrastructure Deployment (P2-1, P2-2, P2-3)
- Helm chart: controlplane + worker deployments, HPA, PVC, PDB, RBAC, NetworkPolicy, Ingress
- Production and HA value overlays with pod anti-affinity and topology spread
- Docker Compose production stack with optional OTEL Collector and Jaeger profiles
- Terraform modules: AWS (EKS/S3/IRSA/ALB), Azure (AKS/Blob/Managed Identity), GCP (GKE/GCS/Workload Identity)
- Cloud deployment examples for all 3 providers with tfvars templates

### Added - Adaptive Agent Composition (P2-4)
- PRD classifier: rule-based keyword matching across 7 feature categories, 4 complexity tiers
- Swarm composer: feature-driven agent team assembly from registry, priority-based cap
- Mid-project adjuster: quality signal monitoring with 4 decision rules (gate failures, coverage, review rate, trimming)
- Agent performance tracker: running averages, trend computation, atomic JSON persistence

### Added - Plugin Architecture (P2-5)
- YAML/JSON plugin schemas for 4 types: agent, quality gate, integration, MCP tool
- Schema validator with security checks (shell injection, template injection, HTTPS enforcement)
- Plugin loader with zero-dependency YAML parser, file discovery, hot-reload via fs.watch
- Gate plugin: subprocess execution with timeout, exit code pass/fail mapping
- MCP plugin: POSIX single-quote parameter escaping, tool definition generation
- Integration plugin: template rendering with JSON-safe escaping, webhook dispatch

### Added - Certification Program (P2-6)
- 5 training modules: core concepts, enterprise features, advanced patterns, production deployment, troubleshooting
- Each module includes lesson, quiz, and hands-on lab
- 3 sample PRDs (todo app, SaaS dashboard, microservices platform) for lab exercises
- 50-question certification exam with balanced answer distribution

### Security
- Helm: PodDisruptionBudget for zero-downtime upgrades, automountServiceAccountToken disabled by default
- Helm: scoped ALB controller IAM policy (replaces ElasticLoadBalancingFullAccess)
- Plugins: shell injection regex catches redirection operators and newlines
- Plugins: MCP parameter sanitization uses POSIX single-quote escaping instead of character stripping
- Plugins: hot-reload validates new config before unregistering old (fail-safe)
- Plugins: IntegrationPlugin JSON-escapes template values to prevent payload corruption

## [5.51.0] - 2026-02-22

### Added - Enterprise Wiring (P0.5)
- OTEL bridge: background Node.js process creates OpenTelemetry spans from RARV events
- Policy engine wiring: pre-execution policy checks in RARV cycle (ALLOW/DENY/REQUIRE_APPROVAL)
- Audit subscriber: event-driven hash-chained audit logging from event bus
- Integration sync subscriber: event-driven Jira/GitHub/Linear dispatch
- Enterprise process manager: unified lifecycle management for background services

### Added - Enterprise Integrations (P1-1, P1-2)
- Slack integration: HMAC-SHA256 webhook verification, slash commands (/loki-status, /loki-approve, /loki-stop), Block Kit messages
- Microsoft Teams integration: shared-secret webhook auth, Adaptive Cards, webhook-only (no SDK dependency)
- Both integrations fail-closed when secrets not configured, 1MB body size limits

### Added - Knowledge Graph (P1-5)
- Organization knowledge graph: cross-project pattern aggregation
- Cross-project memory index: multi-project discovery and indexing
- RAG context injection CLI for knowledge-enhanced prompts

### Added - ConsensAgent v2 (P1-6)
- Blind review protocol: isolated evidence packages per reviewer
- Sycophancy detection: 4-signal weighted scoring (unanimity, similarity, severity, count)
- Reviewer calibration tracking: EMA-based accuracy scoring over time
- All reviewer failure paths default to REJECT (fail-closed)

### Added - Control Plane API v2 (P1-3)
- Multi-tenant project isolation with slug-based routing
- Run lifecycle management: create, cancel, replay, timeline visualization
- API key rotation with configurable grace periods
- 21 new /api/v2/ endpoints (tenants, runs, api-keys, policies, audit)
- Auth required on all endpoints (read=read scope, audit=audit scope, write=control/admin scope)

### Added - Control Plane Web UI (P1-4)
- 6 new web components: RARV timeline, quality gates, audit viewer, tenant switcher, run manager, API key management
- Follows existing vanilla Web Components pattern (no framework)

### Added - SDKs (P1-7, P1-8)
- Python SDK (`loki-mode-sdk`): zero-dependency, stdlib-only, Python 3.9+
- TypeScript SDK (`loki-mode-sdk`): zero-dependency, Node.js 18+ built-in modules only

