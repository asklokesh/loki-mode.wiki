# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.7.28] - 2026-05-28

PATCH release. Five verified functional bugs fixed, found by a parallel
multi-subsystem source audit (memory + completion-council + healing). Each
fix has a regression test with a functional repro. (Dashboard/CLI/Docker
and RARV-loop findings from the same audit are deferred to v7.7.29 because
they have a wider blast radius and need their own careful review.)

### Fixed

- **Memory: every orchestrator episode write silently failed.**
  `autonomy/run.sh` `store_episode_trace` called
  `MemoryEngine(f'{dir}/.loki/memory')`, but `__init__(self, storage=None,
  base_path=...)` takes `storage` first, so the path became `self.storage`
  and `engine.initialize()` crashed on `str.ensure_directory`, dropping
  every episode into the except handler. Now passes `base_path=`.
- **Memory: the importance shadow-write never fired.**
  `auto_capture_episode` reconstructed the episode path as
  `episodic/<id>.json`, but storage writes
  `episodic/<YYYY-MM-DD>/task-<id>.json`. The non-existent path failed the
  `[ -f ]` guard every time. Now reconstructs the real date/task path.
- **Memory: consolidated anti-patterns were never retrievable.**
  `consolidation` saves anti-patterns as `SemanticPattern` objects with
  `category="anti-pattern"` into `semantic/patterns.json`, but anti-pattern
  retrieval only read the separate `semantic/anti-patterns.json` (different
  schema). Retrieval now also bridges anti-patterns out of
  `patterns.json`, mapping incorrect_approach/description/correct_approach
  onto the what_fails/why/prevention scoring shape. The optional
  embedding/vector anti-pattern index is bridged the same way for parity.
- **Completion council never stopped on suites that mention "error".**
  Test-failure detection used `grep -ciE "(FAIL|ERROR|failed|error:)"`,
  which counted benign lines ("0 errors", a `test_error_handling` case,
  "no errors found") as failures, forcing CONTINUE forever. Replaced with
  a regex that matches real failure signals (`N failed/errors`, `FAILED`,
  `AssertionError`, `Traceback`) and ignores the zero-count forms.
- **Healing: failure modes were silently dropped on a fresh file.**
  `migration-hooks.sh` appended via `data.get('modes', [])`, which mutates
  a throwaway list when the key is missing, so the record was lost. Now
  uses `data.setdefault('modes', [])`.

### Tests

- `tests/test-memory-audit-fixes.sh` (NEW, 4/4): B#1/B#2/B#3.
- `tests/test-council-healing-audit-fixes.sh` (NEW, 4/4): the council
  grep refinement and the healing setdefault, each with a functional repro.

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
