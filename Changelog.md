# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.7.29] - 2026-05-28

PATCH release. Dashboard <-> CLI <-> Docker integration fixes plus a
multi-project dashboard switcher (run loki in several folders and see /
switch between them in one dashboard). The RARV provider-exit-code finding
from the same audit is deferred to v7.7.30 (highest blast radius, isolated
review).

### Fixed (dashboard integration)

- **`loki dashboard stop|status|open` failed from a different directory
  than `start`.** The standalone dashboard PID/control dir was relative
  (`${LOKI_DIR}/dashboard`), so stopping from any other cwd reported "not
  running" and orphaned the server. It now lives at a fixed
  `~/.loki/dashboard` (the in-build dashboard run.sh starts stays
  project-local). Verified: start in dir A, stop from dir B, port freed.
- **Docker dashboard was unreachable from the host.** The server defaulted
  to binding `127.0.0.1` inside the container, so `-p 57374:57374` forwarded
  to nothing. The default bind host is now `0.0.0.0` in a container
  (detected via /.dockerenv or LOKI_SANDBOX_MODE), `127.0.0.1` on the host.
- **`loki serve` / `loki api` ignored `--host`/`--port`** and lacked a
  port-in-use guard. `cmd_api` now parses those flags, refuses a busy port,
  shares the standalone PID dir, computes the TLS scheme, persists
  host/port/scheme side-files, and prints correct URLs.
- **TLS dashboards printed a false "health did not respond" warning.** The
  readiness probe hardcoded `http://.../api/status`, which fails under TLS
  and 401s under `LOKI_ENTERPRISE_AUTH`. It now probes the unauthenticated
  `/health` over the actual scheme with `-k` for self-signed certs.
- **`loki start --api` swallowed dashboard startup failures.** It is now a
  contained subshell that surfaces the outcome and cannot abort the build.
- **`loki status` (human + --json) and `loki cleanup`** now check BOTH the
  project-local and the `~/.loki/dashboard` PID locations and honor the
  saved scheme/host/port, so they never miss or misreport a running
  dashboard. The Bun route (`loki-ts/src/commands/status.ts`, both the JSON
  and text renderers) mirrors the same dual-path + side-file logic, keeping
  the bash and Bun runtimes at parity (verified: both report the identical
  dashboard_url for a standalone dashboard).

### Added (multi-project switcher)

- **`loki start` auto-registers the running project** (path, pid, port,
  status) in the machine-global registry (`~/.loki/dashboard/projects.json`)
  so the dashboard can see projects running in different folders. Fully
  non-blocking and failure-swallowed; opt out with
  `LOKI_SKIP_PROJECT_REGISTRY=1`.
- **`GET /api/running-projects`**: lists registered projects with a live
  `running` flag derived from pid liveness (robust on hard kills) and an
  `is_active` flag (realpath-compared so macOS `/tmp` -> `/private/tmp`
  symlinks match). Deliberately not under `/api/projects/*` to avoid the
  `{project_id}` int route shadowing it.
- **Dashboard header project switcher**: a dropdown listing running projects;
  selecting one POSTs `/api/focus` and reloads so every panel re-resolves
  against that project's `.loki`. Each project keeps running independently
  (per-process per-directory); switching only changes what the dashboard
  shows.

### Tests

- `tests/test-dashboard-multiproject.sh` (NEW, 16/16 PASS): static checks
  for every fix, bash/python syntax, bash/Bun status-parity for the dual
  pid location, and a functional test of `/api/running-projects` live
  status + `/api/focus` switching (with a genuinely-alive pid and the
  realpath edge case).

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

