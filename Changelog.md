# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.7.27] - 2026-05-28

PATCH release. A welcome opener (the "magic opener") shown on first run and
via `loki welcome`, styled in the dashboard design language.

### Added

- **`assets/welcome/welcome.html`** (NEW): a self-contained welcome page
  using the loki dashboard design tokens (accent #553DE9, DM Serif Display
  / Inter / JetBrains Mono, glass cards, light + dark). It introduces the
  product, subtly highlights the RARV-C closure loop, the cross-project
  memory compounding moat, and the research backing (Anthropic, DeepMind,
  OpenAI, NVIDIA), and links to autonomi.dev/docs.
- **Opt-in profile form**: role, company size, and tools. On explicit
  click it sends an anonymous `welcome_profile` event to the EXISTING
  PostHog endpoint (us.i.posthog.com, the same public ingest key the
  install telemetry already uses). The page makes ZERO network calls on
  load; the submit is the only call. The payload carries only
  {role, company_size, tools, source, loki_version, distinct_id} and
  never any prompt, PRD, code, or path content.
- **`loki welcome`** command: opens the page in a browser, or prints a
  clean terminal welcome when headless / Docker / CI / no browser.
- **First-run auto-open (once)**: on the first `loki start`, the welcome
  opens a single time, gated by a `~/.loki/.welcomed` marker; never
  repeats, and never auto-opens a browser in CI or non-interactive shells.
- postinstall now points new users to `loki welcome`.

### Privacy

- Honors `LOKI_TELEMETRY_DISABLED=true` and `DO_NOT_TRACK=1` everywhere:
  the page is loaded with `?telemetry=off` (form disabled, no capture) and
  the terminal welcome shows an "analytics off" notice. Disclosed, never
  covert. We never collect prompts, PRDs, or code.

### Packaging

- `assets/` now ships to npm (added to package.json `files`) and to both
  Docker images (`COPY assets/` in Dockerfile + Dockerfile.sandbox).

### Tests

- `tests/test-welcome-opener.sh` (NEW, 14/14 PASS): single-network-call
  guarantee (the only fetch is inside the submit handler, never on load),
  no-PII payload (asserts the properties object, not the safety comment),
  opt-out paths, terminal fallback, first-run wiring that verifies the hook
  is actually CALLED from cmd_start (not just defined), and packaging.
  Light + dark screenshots verified against the dashboard design tokens
  (bg #FAFAF7, accent #553DE9).

## [7.7.26] - 2026-05-28

PATCH release. UX: "more running in the background, less input required."
Plus the docs reframe completion.

### Added

- **Live Tool Activity panel in the dashboard.** The council-transcripts
  component now also fetches Claude hook events
  (`/api/council/transcripts?type_prefix=claude_hook_`, returned under
  `hook_events`) and renders them in a "Live Tool Activity" section, so
  users can watch background tool calls (PreToolUse / PostToolUse / Stop)
  as a run proceeds without running any extra command. The server already
  supported the `type_prefix` filter since v7.5.22; this wires the UI to
  it (the component previously never passed the parameter, so the
  capability was unreachable from the dashboard). The hook fetch is
  independent of the transcript fetch, so a hook failure never blanks the
  transcripts. `tests/test-dashboard-hook-events.sh` (NEW, 3/3 PASS).

### Changed

- **Positioning reframe completed (closes the v7.7.24 docs work).**
  Removed the remaining "multi-agent autonomous startup system" phrasing
  from user-facing surfaces: the Docker image `description` label, the
  bash runner ASCII banner and dashboard HTML subtitle
  (`autonomy/run.sh`), `docs/INSTALLATION.md` skill description, the demo
  README / run script / voice-over, and the auto-claude comparison doc.
  All now lead with "autonomous spec-to-product system (RARV-C closure
  loop)" and frame providers as provider-agnostic. The multi-reviewer
  council remains a listed feature, not the headline.

## [7.7.25] - 2026-05-28

PATCH release. Distribution + dashboard fixes found by exercising the
shipped artifacts exactly as a real user does (npm install, Docker run,
a full-stack PRD build, clicking through every dashboard panel).

### Fixed

- **`tools/` was not shipping to npm or Docker.** The two benchmark
  tools added in v7.7.23-v7.7.24 (`bench_memory_retrieval.py`,
  `bench_cross_project_lift.py`) lived in a top-level `tools/` directory
  that was absent from `package.json` "files" and from both Dockerfiles'
  COPY lists, so npm and Docker users got the code fixes but could not
  run the benches. Added `tools/` to `package.json` "files",
  `Dockerfile`, and `Dockerfile.sandbox`. (The repo and the source-route
  CLI were unaffected; only the packaged distributions.)
- **`POST /api/memory/consolidate` was a stub** that always returned
  zeros. It now runs the real `ConsolidationPipeline.consolidate`
  (episodic-to-semantic) and returns true counts
  (patternsCreated/Merged, episodesProcessed, durationSeconds).
- **`POST /api/memory/retrieve` was a stub** that always returned
  `{"results": []}`. It now runs the real
  `MemoryRetrieval.retrieve_task_aware` against the project's memory
  store, keyed on a `goal` (with optional `phase`, `task_type`,
  `top_k`, `token_budget`). Empty goal returns a clean empty result.

### Changed

- npm `package.json` description now leads with autonomous
  spec-to-product + RARV-C and frames providers as provider-agnostic,
  matching the v7.7.24 docs positioning.

### Verified (real-user E2E)

- npm `loki-mode@7.7.24` installed from the registry: version, doctor
  (11/11 checks), status, memory, provider list, and the v7.7.20-24
  memory subcommands all return real data.
- Docker `asklokesh/loki-mode:7.7.24` (both Bun and `LOKI_LEGACY_BASH=1`
  routes): version/doctor/status correct; in-container dashboard serves
  the real UI and live `/api/*` endpoints.
- A full-stack PRD ("TaskFlow") built end-to-end via `loki start
  ./PRD.md`: produced a FastAPI backend + vanilla-JS frontend + tests;
  the 11 generated tests pass and all 5 PRD acceptance criteria
  (create/list/patch/422-validation/served-frontend) pass on the live
  API. Completion council confirmed "all PRD requirements implemented
  and tests passing".
- Dashboard: every rendered panel verified against a live endpoint
  returning real data, including `/api/v2/runs/{id}/timeline` (real, in
  `dashboard/api_v2.py`).

### Tests

- `tests/test-dashboard-memory-endpoints.sh` (NEW, 4/4 PASS): the two
  endpoints run the real engine, empty-goal returns clean, and `tools/`
  is present in both the npm tarball and both Dockerfiles.

## [7.7.24] - 2026-05-28

PATCH release. Cross-project knowledge "lift" proof + the retrieval fix
