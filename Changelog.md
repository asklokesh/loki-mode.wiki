# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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
- Python SDK (`autonomi`): zero-dependency, stdlib-only, Python 3.9+
- TypeScript SDK (`@autonomi/sdk`): zero-dependency, Node.js 18+ built-in modules only

### Added - Enterprise Documentation (P1-9)
- Architecture, security, performance, integration cookbook, migration guide, SDK quickstart
- Wiki pages: Enterprise overview and setup guide

### Security
- Webhook HMAC-SHA256 verification on Slack and Teams (fail-closed)
- Run status transition guards: terminal states cannot be cancelled, active runs cannot be replayed
- Policy update size limit (1MB)
- Audit export capped at 10,000 entries
- Python SDK: ForbiddenError (no longer shadows builtin PermissionError)
- TokenAuth.__repr__ masks credentials

## [5.50.0] - 2026-02-21

### Added - Enterprise Protocol Layer (P0-1, P0-2, P0-3)
- MCP server: JSON-RPC 2.0 over stdio/SSE with 5 enterprise tools (start-project, project-status, agent-metrics, checkpoint-restore, quality-report)
- MCP client: consume external MCP servers with circuit breaker, connection pooling, auto-reconnect
- A2A protocol: agent discovery via `.well-known/agent.json`, task delegation, SSE streaming, artifact management
- OAuth validator for protocol authentication
- Session guard: prevents concurrent project starts

### Added - Enterprise Observability (P0-4, P0-5, P0-9)
- OpenTelemetry instrumentation: RARV cycle, quality gates, agents, council (zero-overhead when disabled)
- Policy engine: governance-as-code with YAML config, approval gates, webhook notifications
- Audit trail: tamper-evident SHA-256 hash chain, JSONL persistence
- Compliance reports: SOC 2 Type II, ISO 27001, GDPR
- Data residency controller: provider/region restrictions, air-gapped mode

### Added - Enterprise Integrations (P0-6, P0-7, P0-8)
- Jira bidirectional sync: epic-to-PRD conversion, webhook handler, sub-task creation
- Linear bidirectional sync: reusable adapter pattern, webhook support
- GitHub Actions: enterprise trigger patterns, fork trust controls, expression injection prevention

### Security
- JQL injection prevention: strict epic key validation (`^[A-Z][A-Z0-9_]+-\d+$`)
- Response size limits (10MB) and request timeouts (30s) on all HTTP clients
- SSE buffer bounds and input size limits on A2A task manager
- Shell injection prevention in GitHub Actions (env vars instead of expression interpolation)
- Path traversal, SSRF, and fail-open fixes across policy engine
- Metadata deep-copy in audit trail to prevent hash integrity bypass

### Tests
- 572 enterprise tests across all modules (protocols, observability, policies, audit, integrations)
- Council-reviewed: 3 blind reviewers per module, anti-sycophancy devil's advocate pass

## [5.49.4] - 2026-02-21

### Added
- `loki setup-skill` command: creates skill symlinks for all 3 providers (Claude, Codex, Gemini)
- `loki doctor` now checks skill symlinks for all 3 provider directories
- Multi-provider postinstall: `bin/postinstall.js` creates symlinks at `~/.claude/skills/`, `~/.codex/skills/`, and `~/.gemini/skills/`

### Changed
- README installation restructured: npm first, Homebrew second, Quick Start shows all 3 providers
- Git clone moved from primary README install to `docs/alternative-installations.md`
- `docs/INSTALLATION.md` restructured to lead with npm/Homebrew
- `docs/alternative-installations.md` updated: git clone with multi-provider symlink instructions
- Postinstall output shows per-provider skill status summary
- Version bumped to v5.49.4 across all version files

## [5.49.3] - 2026-02-21

### Added
- Mandatory testing rules in `skills/testing.md`: 7 rules covering test-first, real assertions, mock restrictions, assertion protection
- Test quality review checklist in `references/quality-control.md`: reviewers now check for assertion manipulation, excessive internal mocks, and meaningless tests
- Gate 8/9 run documentation in `skills/quality-gates.md`: VERIFY phase execution, env var toggles (`LOKI_GATE_MOCK_DETECTOR`, `LOKI_GATE_MUTATION_DETECTOR`)
