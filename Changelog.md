# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.7.30] - 2026-05-28

PATCH release. Fixes `loki stop` killing every folder's session machine-wide,
adds per-project Stop controls to the multi-project dashboard switcher, and
makes a deliberate Ctrl+C exit tear down its own dashboard and registry entry
without touching other folders.

Note: the v7.7.29 changelog flagged a "RARV provider-exit-code finding" for
this release. That audit finding was investigated and EMPIRICALLY DISPROVEN
under `set -o pipefail` (the provider's real exit propagates via pipefail in
every failure case; no masking occurs). No RARV change ships. v7.7.30 instead
addresses the verified multi-folder `loki stop` issue users reported.

### Fixed

- **`loki stop` stopped EVERY folder's session, not just the current one.**
  With no session-id, `cmd_stop` ran an unconditional machine-global
  `pkill -f "loki-run-"` that matched every folder's runner temp script
  (the script name carries no folder identity). Running `loki stop` in one
  repo silently killed unrelated Loki sessions in other repos. `loki stop`
  is now FOLDER-SCOPED: it stops only the current folder's runner, monitors,
  and app-runner (via the folder-scoped pid files that already exist), and
  marks that project stopped in the dashboard registry. Reproduced and
  verified: stopping folder A leaves folder B's session alive.

### Added

- **`loki stop --all`** preserves the legacy machine-wide behavior for users
  who want to tear down every Loki runner at once. It works even from a
  folder with no live session (the "clean everything" case).
- **Per-project Stop button in the dashboard switcher.** Each running project
  in the multi-project switcher gets a Stop control that calls a new
  `POST /api/running-projects/stop` endpoint. The endpoint resolves the
  target project through the registry, writes its STOP file, runs the same
  graceful SIGTERM -> 5s -> SIGKILL dance as `/api/control/stop` against that
  project's recorded pid, and marks it stopped. Stopping one project never
  affects another. Rows are built with textContent only (no innerHTML).
- **Shared-dashboard preservation.** A folder-scoped stop (or a Ctrl+C exit)
  now keeps the shared standalone dashboard (`~/.loki/dashboard`) up while any
  other registered project is still running, and only stops it when no
  project remains. `loki stop --all` always stops it.

### Changed

- **Graceful Ctrl+C / deliberate-exit teardown.** A STOP-file exit or a
  double-Ctrl+C now also tears down this project's dashboard contribution and
  marks its registry entry stopped, using the shared-dashboard preservation
  rule above. The perpetual single-Ctrl+C (kill current provider invocation,
  keep looping) and supervised pause behaviors are unchanged. No teardown
  path uses a blanket pkill, so a Ctrl+C in one folder never stops another.

### Distribution

All channels (npm, Docker, Homebrew) ship the same fix: the change lives in
`autonomy/loki`, `autonomy/run.sh`, `dashboard/server.py`,
`dashboard/registry.py`, and the rebuilt `dashboard/static/index.html`. The
Bun route inherits folder-scoping for free because `loki stop` falls through
to the bash CLI (a parity test asserts it is never intercepted).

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
