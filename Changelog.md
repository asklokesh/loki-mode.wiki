# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [7.2.0] - 2026-04-25

MINOR release. VSCode extension deprecated, dashboard rebuild fixes a
v7.1.0 packaging miss, full E2E gap closure run with honest disclosure.
Default behavior unchanged for non-VSCode users.

### Deprecated

- VSCode extension. The `publish-vscode` workflow job is removed; the
  extension marketplace listing remains for legacy users on v7.1.0 and
  earlier but will not receive updates. `vscode-extension/` source stays
  in the repo for users who want to build locally; it is excluded from
  the npm tarball. Use `loki dashboard start` instead.

### Fixes

- **Dashboard frontend rebuilt: v7.1.0's managed-memory panel now
  actually ships in the served HTML.** v7.1.0 added the new
  `loki-managed-memory-panel.js` Web Component but did not run
  `cd dashboard-ui && npm run build:all`, so `dashboard/static/index.html`
  remained on the Apr 18 build that pre-dated the panel. v7.2.0 includes
  the rebuilt 563KB `dashboard/static/index.html` (+1.6KB
  `dashboard-ui/dist/loki-dashboard-standalone.html`) with the panel
  registered. Verified via `grep -c "loki-managed-memory-panel"
  dashboard/static/index.html` = 2 (was 0). Lesson: CLAUDE.md release
  workflow step 2 (build dashboard) is mandatory before EVERY release;
  missed in v7.1.0, added explicitly to release-day checklist via
  `cd dashboard-ui && npm run build:all` invocation.

### Verified gap closures (E2E run on this machine)

- **Docker container actually boots from inside the image.**
  `docker run --rm asklokesh/loki-mode:7.1.0 version` returned
  `Loki Mode v7.1.0`. `--help` returned full command list. Mounted PRD
  at `/workspace/prd.md` produced complete `loki plan` output (Sonnet x4
  cost estimate). The v7.0.2 NOT-tested entry "Docker container actual
  boot" is now CLOSED.
- **Homebrew install works (with correct tap name).** `brew tap
  asklokesh/tap` (NOT `asklokesh/loki-mode` as I misremembered),
  `brew upgrade loki-mode` -> v7.1.0 live in `/opt/homebrew/bin/loki`.
  Old v6.82.0 cleanup verified. Documentation update added correct tap
  name to `docs/INSTALLATION.md`.
- **CLI user scenarios E2E.** Stream 1 (fresh user `loki version`,
  `loki --help`), Stream 2 (PRD analysis + missing-PRD fail-fast),
  Stream 3 (issue routing + deprecated `loki run` notice), Stream 4
  (managed flag fail-fast: `LOKI_MANAGED_MEMORY=true` without parent ->
  exit 2 with clear error), Stream 5 (provider/status). All passed
  on the locally-installed npm v7.1.0 binary.
- **Dashboard browser smoke.** `loki dashboard start`,
  `curl /api/status` -> 200 JSON with `version: "7.1.0"`,
  `curl /api/managed/status` -> `{enabled: false}` (correct default-off
  behavior), `curl /api/managed/events` -> `{events: [], count: 0}`.
  Discovered the dashboard-rebuild gap above during this smoke and
  fixed it.

### Verification

- `bash -n` clean on autonomy/run.sh, autonomy/loki, autonomy/completion-council.sh
- `python3 -m pytest tests/` = 644 passed, 7 skipped (unchanged from v7.1.0)
- `npm test` = 7/7 pass
- `npm run test:integration` = 7/7 pass
- `cd dashboard-ui && npm run build:all` = clean
- SDK isolation invariant: still PASS (only allowlisted files import anthropic)
- Pre-push hook fired and ran 644 pytest before push allowed

### Still NOT tested (honest, unchanged)

- Live Anthropic Managed Agents API (no beta access in this env)
- Multiagent `callable_agents` happy path against real session
- Long-horizon multi-hour autonomous session with managed flags on
- Beta header rotation behavior

These remain explicit limitations. `tests/live/` infrastructure is ready
for users with beta access.

## [7.1.0] - 2026-04-24

MINOR release closing every gap surfaced by the v7.0.2 audit cycle. New
dashboard UI panel for managed memory + 4 quality fixes. Default behavior
unchanged from v7.0.2; every new feature is opt-in or additive.

Shipped via full SDLC: 1 product owner, 5 dev teams in worktrees, 15 blind
reviewers (3 per item), integration tester, release manager. 14 SHIP
verdicts + 1 false-positive cleared.

### Added

- **Dashboard managed-memory panel.** New Web Component
  `dashboard-ui/components/loki-managed-memory-panel.js` (~580 lines).
  Fetches `/api/managed/status` first, gates further calls on `enabled=true`,
  renders events table + memory-version lookup. Status-disabled state shows
  informational notice. Uses CSS custom properties + LokiElement base class
  matching existing panel conventions. Registered in `dashboard-ui/index.js`
  + componentModules array. Backed by new public `get(endpoint)` method on
  `loki-api-client.js`. E2E test added to `dashboard-ui/tests/e2e/dashboard.spec.js`.

- **Live-API gated test infrastructure.** New `tests/live/` directory with
  `__init__.py`, `conftest.py`, `README.md`, and 3 test modules:
  `test_memory_roundtrip.py` (3 tests), `test_retrieve.py` (2 tests),
  `test_shadow_write.py` (2 tests). 7 tests total. Skip guard requires
  BOTH `LOKI_LIVE_TESTS=1` AND `ANTHROPIC_API_KEY` -- default `pytest tests/`
  reports them all SKIPPED, zero API calls made. Tests delete created
  resources in tearDown using `loki-livetest-` prefix for traceability.
  README documents opt-in semantics + zero-network guarantee.

- **Auto-stamped correlation IDs in `emit_managed_event`.** Every managed
  event payload now includes `loki_version` (from VERSION file, cached at
  module load), and `iteration_id` / `session_id` when their respective env
  vars (`LOKI_ITERATION_COUNT`, `LOKI_SESSION_ID`) are set. Caller-supplied
  keys WIN over auto-stamp (no clobber). Missing env vars OMIT the key
  (not null). Single-writer invariant preserved -- no new file handles.
  Operators tailing `.loki/managed/events.ndjson` can now correlate
  fallbacks back to specific iterations + sessions.

### Fixes

- **Bare SDK calls in `memory/managed_memory/client.py` now wrapped.**
  All 5 SDK call sites (`stores.list`, `stores.create`, `memories.create`,
  `memories.retrieve`, `memories.list`) wrapped in `try/except Exception
  as e: raise ManagedDisabled(...) from e`. Pre-existing `ManagedDisabled`
  re-raised first to avoid double-wrapping. Original exception message
  embedded in the new message + chained via `from e`. Defensively
  consistent with the rest of the codebase. New unit test
  `tests/managed_memory/test_client_error_translation.py` (8 tests, all
  pass) injects a fake SDK that raises on each method.

- **Test setUp tightening for 3 vulnerable test files.** v7.0.2's pytest
  test-isolation fix (snapshot+restore env vars) now applied to
  `tests/managed/test_registry_lazy.py`,
  `tests/managed_memory/test_shadow_write_mock.py`, and
  `tests/managed_memory/test_retrieve_mock.py`. Eliminates the remaining
  vulnerable surface to env-stripper tests landing in the future. All
  three files now match the v7.0.2 reference pattern in
  `test_providers_managed_mock.py`. Stress test verified: pytest run with
  council strippers AND registry tests in same invocation = all green.

### Documentation

- `skills/memory.md` updated to v7.1.0 header. Honestly notes that the
  previously-documented `loki_memory_promote` MCP tool is on the roadmap
  but NOT shipped (continues v7.0.2's cleanup of the hallucinated
  reference; documents manual-promotion-via-API workflow instead).

