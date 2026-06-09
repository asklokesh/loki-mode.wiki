# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.25.0] - 2026-06-09

### Added
- Auto-open dashboard on `loki start`. For interactive foreground sessions Loki
  now opens the dashboard in the default browser automatically after the run
  starts. The behavior is cross-platform (macOS `open`, Linux
  `xdg-open`/`wslview`, Windows `start`) and is automatically skipped when
  running in CI (`CI=true`), with `--detach` / `--background`, over SSH without
  a TTY, or with piped stdin. Set `LOKI_NO_AUTO_OPEN=1` to opt out entirely.
- Live-app banner in the run completion summary. `.loki/COMPLETION.txt` now
  includes a "Your app is live at <url>" line (the locally-running app URL) plus
  the dashboard URL when the built app is still running at the time the run
  closes. Users see exactly where to try what Loki just built without hunting
  through logs.
- Native Claude Code resilience flags on every autonomous iteration. The RARV
  loop now passes `--effort` (adaptive reasoning matched to the current RARV
  phase: `low` for Haiku-tier utility steps, `medium` for standard iterations,
  `high` for planning and critical-path phases), `--max-budget-usd` (a per-call
  cost backstop to prevent runaway spending on a single iteration), and
  `--fallback-model` (automatic model failover when the primary model is
  overloaded or unavailable) on each provider invocation. Each flag is gated on
  CLI support detection and an individual opt-out env var
  (`LOKI_AUTO_EFFORT=off`, `LOKI_AUTO_BUDGET=off`, `LOKI_AUTO_FALLBACK=off`).
  Loki's deterministic trust and verification gates (RARV-C closure, 11 quality
  gates, completion council, verified-completion evidence gate) are unchanged.

### Notes
- The auto-open behavior adds no network calls and no vendor dependency. It is
  a local `open`/`xdg-open`/`start` invocation only.
- The `--effort` mapping follows the existing RARV tier definitions: tier 1
  (Opus/planning) maps to `high`, tier 2 (Sonnet/development) maps to `medium`,
  tier 3 (Haiku/parallelization) maps to `low`. Tiers are unchanged.

## [7.24.0] - 2026-06-09

### Added
- Live App Preview panel in the dashboard. While a `loki start` run is in
  progress the dashboard now embeds the locally-running app (served by the
  existing app-runner) in an iframe so users can interact with it immediately,
  without leaving the dashboard. The panel includes a status badge (running /
  stopped / error), a toolbar with Refresh, Open-in-browser, and Restart
  buttons, and a crash error banner with a redacted technical-details disclosure
  widget.
- `loki preview` command (alias `loki open`). Prints the running app URL to
  stdout and opens it in the default browser. Works whether or not the dashboard
  is open.
- `GET /api/app-runner/errors` endpoint. Returns a redacted error summary for
  the current session. Raw stack traces and absolute paths are stripped before
  the response leaves the server, so only developer-relevant context is
  surfaced.
- Log redaction for `GET /api/app-runner/logs`. The logs endpoint now applies
  the same redaction filter as the new errors endpoint, closing a pre-existing
  raw-log information-leak.

### Notes
- The Live App Preview is entirely local-first: the iframe points at
  `localhost`, not any hosted service. This closes the "spin up UI to try it"
  gap that cloud builders such as Replit/Lovable/Bolt have, while preserving
  Loki Mode's local-first and no-vendor-lock architecture.

## [7.23.1] - 2026-06-09

### Fixed
- CI reliability: tests/test-delegate-notify.sh no longer false-fails on a CI
  runner whose git default branch is "master". The test git-inits a temp repo
  and asserted the notification body contained "main", but `git init` uses the
  host default branch (main on newer git, master on older runners), so the
  assertion failed on the runner even though the product correctly reported the
  real branch. The test now forces a deterministic branch (git branch -m main)
  after the first commit. Product behavior is unchanged; this only de-flakes the
  test. This is what kept the v7.23.0 Tests workflow red on the Shell tests job.

## [7.23.0] - 2026-06-09

### Added
- Hybrid codebase search: `loki code search "<query>"`. Combines ripgrep keyword
  matching with ChromaDB semantic search via reciprocal-rank fusion (deduped by
  file:line), with token-budget-aware output. Flags: --grep-only, --semantic-only,
  --budget N, --top N, --json. When ChromaDB is unavailable it degrades to a
  grep-only result instead of failing, so search always returns something.
- Incremental code-index freshness. `tools/index-codebase.py --changed`
  re-indexes only files that changed (mtime or content hash) and deletes orphan
  chunks left by renamed or removed functions, fixing stale hits after refactors.
  A manifest at `.loki/state/code-index-manifest.json` tracks per-file state. The
  MCP code-search tools now report `stale` / `stale_files`; opt-in
  `LOKI_CODE_INDEX_AUTOREINDEX=1` reindexes on demand (default is warn-if-stale).
- Dynamic resource-aware session concurrency. Opt-in `LOKI_DYNAMIC_CONCURRENCY=1`
  makes the parallel-session cap adapt to machine load: it reads
  `.loki/state/resources.json` and scales the cap down under high CPU or memory,
  always clamped to [1, ceiling], never above the configured maximum. Knobs:
  `LOKI_MAX_PARALLEL_SESSIONS_CEILING`, `LOKI_CONCURRENCY_CPU_THRESHOLD` (85),
  `LOKI_CONCURRENCY_MEM_THRESHOLD` (85), `LOKI_CONCURRENCY_CRITICAL_THRESHOLD`
  (95). Default off: behavior is identical to before unless explicitly enabled. A
  supervisor/judge pattern (CONTINUE / COMPLETE / ESCALATE / PIVOT) is documented
  in skills/parallel-workflows.md with an honest scaling ceiling (dozens of
  adaptive concurrent sessions on a local machine, not thousands).

### Fixed
- CI reliability: the CLI command test (tests/test-cli-commands.sh) no longer
  false-fails on a loaded runner. The pattern check piped output into `grep -q`,
  which exits on first match and kills the upstream `echo` with SIGPIPE ("write
  error: Broken pipe"); on a slow CI cell that broken-pipe exit was misread as a
  no-match. It now uses a race-free in-shell case-insensitive match. This is what
  turned the v7.22.0 Tests workflow red on one matrix cell (the product artifacts
  were correct; only the test harness raced).

## [7.22.0] - 2026-06-09

### Added
- Delegate then notify on done. When a background run (`loki start --bg`)
  finishes, Loki now writes a durable completion summary and fires a local
  desktop notification, so you can delegate a run, walk away, and be told when
  it is ready. This closes the "async agent" gap for Loki's local-only model
  without any hosted backend or CI.
  - Every terminal state notifies and records a summary: success, max-iterations,
    stopped, failed, and genuinely-blocking pauses (the perpetual-mode auto-clear
    pause is correctly NOT treated as terminal, so a mid-run pause never writes a
    false "done" record).
  - The summary is written to `.loki/COMPLETION.txt` (human-readable) and
    `.loki/state/completion.json` (machine-readable): outcome, branch, files
    changed, the exact `git diff` review command, and task counts. The files are
    always written even when notifications are disabled (they are state, not a
    ping), which is the reliable signal for a detached run with no terminal.
  - Notifications are local OS calls only (macOS osascript, Linux notify-send),
    gated by the existing `LOKI_NOTIFICATIONS` (default on). Zero network egress.
  - Opt-in `LOKI_DELEGATE_BRANCH=1` isolates a run's work on a dedicated
    `loki/delegate-<timestamp>` branch. Opt-in `LOKI_DELEGATE_PR=1` opens a local
    pull request on completion (a `gh` call from your own machine, never CI, no
    auto-merge), only when you are in a GitHub repo with `gh` authenticated.
    Both default off; the network calls are bounded with a 30s timeout.

## [7.21.0] - 2026-06-08

### Added
- AGENTS.md support. Loki now points the agent at `AGENTS.md` in the repository
  root for build, test, and style conventions, falling back to `CLAUDE.md` when
  AGENTS.md is absent (nearest-file-wins, never merged). AGENTS.md is the
  emerging cross-tool agent-config standard (read by Claude Code, Codex, Cursor,
  Aider, and others), so repos that adopt it now drive Loki without a
