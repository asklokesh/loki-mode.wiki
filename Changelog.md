# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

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
that makes cross-project transfer actually work on natural-language
goals. Eighth release in the v7.7.17-v7.7.24 memory arc; this one is the
moat proof.

### Fixed

- **`memory/knowledge_graph.py` query_patterns** now scores by TOKEN
  OVERLAP, not whole-string substring. The prior code only matched when
  the entire query string was a literal substring of a pattern field, so
  a natural-language goal like "make the charge endpoint safe to retry"
  retrieved nothing from a pattern named "idempotency-key-on-charge".
  Token overlap (with per-field weights preserved and an exact-substring
  bonus kept for backward compatibility) lets real goals retrieve real
  patterns. This silently fixes the two live callers that pass
  multi-word context: `memory/rag_injector.py` and the in-loop pattern
  injection at `autonomy/run.sh` -- both previously read an effectively
  inert cross-project graph on any multi-word query.

### Added

- **`tools/bench_cross_project_lift.py` (NEW)**: the memory moat proof.
  Seeds two sibling source projects (payments-api, auth-service) and one
  target project, builds the org knowledge graph in two conditions
  (target-alone vs target+siblings), and reports retrieval-coverage
  LIFT over the target's task goals. Measured on the bundled fixture:
  0/6 goals covered by the target alone -> 3/6 covered once sibling
  patterns are in the graph (+50 pts, all 3 net-new from siblings).
  Exits non-zero if lift <= 0 (CI-gateable regression guard).
- **`tests/test-cross-project-lift.sh` (NEW)**: 4/4 PASS. Covers the
  query token-overlap fix (NL goal retrieves + exact match preserved),
  positive lift exit code, lift JSON invariants, and the honesty
  disclaimer presence.

### Honest scope (no fabrication)

- "Lift" here is a RETRIEVAL-COVERAGE metric using a keyword-overlap
  relevance proxy. It is NOT a task-success metric: it does not claim
  fewer iterations, lower cost, or higher correctness on downstream
  work. Measuring task-success lift needs an end-to-end LLM benchmark,
  which this offline harness deliberately does not attempt.
- 3 of the 6 fixture goals still MISS (e.g. "store monetary amounts" vs
  a pattern phrased "decimal money never float"). These are honest
  vocabulary-mismatch misses that show the ceiling of keyword retrieval;
  closing them is what the optional embedding layer is for. The bench
  does not reword goals to inflate the number.

## [7.7.23] - 2026-05-28

PATCH release. Speed bench (excellence bar 7) + privacy opt-out (bar 6)
