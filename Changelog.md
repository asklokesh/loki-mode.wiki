# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.5.11] - 2026-04-29

PATCH release. Documentation-only refresh: rename the user-facing
umbrella term from "PRD" to "spec", add the supported-spec-formats
collapsible to README, fix the npm description from 3 providers to 5,
and update the GitHub repo description plus topics. The README header
is now "Loki Mode aka Autonomi". No code behavior changes.

### Why

`loki start` actually accepts ~10 input forms (Markdown PRD, JSON,
YAML/OpenAPI, plain text, GitHub issue URL, GitHub shorthand
`owner/repo#N`, Jira key `PROJ-456`, GitLab/Azure issue URL, bare
issue number, OpenSpec change directory, plus auto-detect from
current directory). Calling all of them "PRD" hides the real
flexibility and turns away non-PM users with Jira tickets, OpenAPI
specs, or one-line briefs. "Spec" is the accurate umbrella; PRD
becomes one form of spec.

### What changed

- **README.md**: header now reads "Loki Mode aka Autonomi". The
  "How it works" line leads with "Drop a spec" and lists all input
  forms. Two new CLI examples: `loki start owner/repo#123` and
  `loki start ./openapi.yaml`. New collapsible section "Supported
  spec formats" with a 11-row markdown table covering every input
  form the tool accepts. Docker tag bumped to 7.5.11.
- **SKILL.md**: opens with "Spec in, product out." Tagline:
  '"spec" is whatever describes the work: a Markdown PRD, a GitHub
  issue, an OpenAPI doc, a Jira ticket, a PRD is one form of spec.'
  Implemented Features table updated.
- **CLAUDE.md**: project description now "Takes any spec (PRD,
  GitHub issue, OpenAPI/JSON/YAML, or one-line brief) to fully
  deployed product." Quick Start adds an issue-mode example.
- **wiki/**: 12 wiki pages refreshed. Home, Getting-Started, FAQ,
  Installation, CLI-Reference, Providers, GitHub-Integration,
  Architecture, Security, Notifications, Use-Cases, API-Reference
  all use spec framing. Wiki Sync workflow publishes to the
  GitHub Wiki on push.
- **dashboard/static/index.html + dashboard-ui/ sources + web-app
  React components**: every user-visible "PRD" label that was
  actually generic ("PRD Checklist", "PRD Progress", "Analyzing
  PRD...", "Write your PRD", "View PRD") becomes "Spec". Internal
  IDs, API field names, HTTP routes, A2A skill IDs, React
  component names, and on-disk filename lookups (PRD.md, prd.md)
  all stay (would be breaking changes). Plan v8 to migrate API
  fields with backward-compat aliases.
- **.github/**: discussion templates updated. Specifically
  `show-and-tell.yml` placeholder now says "Paste your spec (PRD,
  GitHub issue, OpenAPI, etc.)"; `q-and-a.yml` category renamed
  "Spec Writing (PRD, GitHub issues, OpenAPI, etc.)". Issue and
  PR templates had no PRD prompts.
- **GitHub repo metadata** (via `gh repo edit`): repo description
  now "Multi-agent autonomous SDLC framework. Spec to deployed
  app: PRD, GitHub issue, OpenAPI/JSON/YAML, or one-line brief.
  5 AI providers, 11 quality gates." Added 7 new topics:
  spec-driven-development, openapi, sdlc, github-issues,
  anthropic, cline, aider.
- **npm package.json description**: was "for Claude Code, Codex
  CLI, and Gemini CLI" (3 providers). Now correctly lists all 5
  AI providers (Claude Code, OpenAI Codex, Google Gemini, Cline,
  Aider) and includes the spec framing.
- **DOCKER_README.md**: value-prop "Transform your PRD" became
  "Transform your spec"; Docker tag bumped to 7.5.11.
- **docs/INSTALLATION.md**: Quick Start adds a GitHub issue
  example; sandbox section reframed for spec files.
- **docs/cursor-comparison.md + docs/COMPARISON.md**: gate count
  corrected from 9 to 11; PRD framing replaced with spec framing.

### What was NOT changed (deliberately)

- `loki start --prd FILE` flag (still forces PRD-mode explicitly).
- `loki init` PRD templates (they ARE PRD templates).
- Internal bash variables (`$prd_file`, `$prd_context`).
- TypeScript internal types.
- API field names (`prd` in request/response payloads, on-disk
  state files). API rename planned for v8 with backward-compat
  aliases.
- A2A protocol skill ID `prd-to-product` (machine-readable
  contract).
- React component identifiers (`PRDInput`, `getPRDChecklist`).
- HTML element IDs and data attributes.

### Tests

All 708 bun tests pass; 42 python tests pass; 14/14 CLI on both
Bun and bash routes; bash injection / quoting / events
concurrency suites all green; local-ci 20/20.

### NOT tested in this release

- Real-user UAT against v7.5.11 npm/Docker/brew tarballs (post-
  release distribution validation runs after the workflow
  completes).
- Phase 6 bash sunset still gated on the 30-day clean soak.
- API field rename to `spec` deferred to v8.

## [7.5.10] - 2026-04-29

PATCH release. Mega-batch second pass: closes the remaining real items
from the original 20-agent hunt that prior releases deferred. 20-agent
team across discovery + implementation + review + test + UAT.
No behavior changes for users on the default flow.

### Code

- **L8#1 cross-namespace memory leak (CRITICAL)**: `MemoryRetrieval`
  was loading episodes / patterns / skills / anti-patterns from disk
  without filtering by `_namespace`. A `MemoryRetrieval(namespace="A")`
  query could return memories belonging to project B. Fixed:
  - `memory/storage.py` now stamps `_namespace = self._namespace or
    "default"` on every `save_episode`, `save_pattern`, `save_skill`.
  - `memory/retrieval.py` adds `_belongs_to_namespace(result)` filter
    applied in `_keyword_search_episodic`, `_keyword_search_semantic`,
    `_keyword_search_skills`, `_keyword_search_anti_patterns`,
    `retrieve_by_temporal`, and `retrieve_by_similarity`.
  - Legacy entries without `_namespace` are still included with a
    rate-limited deprecation warning (max 50 across the process) so
    backward compat is preserved.
  - 4 new tests in `tests/test_memory_namespace_isolation.py`.

- **L5 BUG-3 state.ts atomic-write race**: `state.ts` had its own
  inline 70-line `acquireLock`/`releaseLock` that used a 120s mtime
  threshold with NO process-liveness check. A slow legitimate writer
  past 120s could be displaced; TOCTOU between `statSync(lockPath)`
  and `unlinkSync(lockPath)` could let a fresh holder be reaped.
  Replaced with `withFileLockSync` from `src/util/atomic.ts` (the
  v7.5.6/R4 hardened primitive: open-once-fstat-on-fd, pid liveness,
  lstat-rejects-symlinks, re-stat to detect fresh holder). Removed
  ~70 lines of duplicate locking code.

- **L5 BUG-9 dashboard phase desync**: `OrchestratorState` declared
  `currentPhase?: string`, the dashboard polls it every 2s, but the
  runner only logged the RARV phase to console -- never persisted it.
  Added `state.ts:updateCurrentPhase(phase, opts)` and wired it in
  `autonomous.ts` after each iteration's `getRarvPhaseName()`.
  Implementation reads raw JSON for the merge (NOT the strict
  `readOrchestratorState` -- caught by R1 review) so it preserves all
  other top-level keys forward-compatibly. New test asserts iter-3
