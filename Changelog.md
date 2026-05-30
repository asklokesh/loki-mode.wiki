# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.8.3] - 2026-05-30

### Fixed
- bin/loki: the backgrounded telemetry subshells (the v7.8.2 `cli_command`
  emit and the first-run `installed` emit) now fully detach their file
  descriptors (`</dev/null >/dev/null 2>&1 &`). Previously the backgrounded
  child inherited and held the shim's stdout open, which changed pipe-teardown
  timing and produced a macOS-only broken-pipe in callers that capture the
  shim's output via a pipe (surfaced as a `loki completions zsh` failure in the
  CI shim-route test harness on macOS; Linux teardown timing masked it). No
  user-facing behavior change; telemetry still fires identically and the
  existing opt-out still suppresses it. Verified with 20 consecutive
  shim-route test runs on macOS (0 failures).

## [7.8.2] - 2026-05-29

### Added
- Bun-route usage analytics: the `bin/loki` shim now emits the `cli_command`
  product-analytics event for Bun-routed commands (version, status, stats,
  doctor, provider, memory, rollback, internal, kpis). These commands bypass
  the bash `main()` that fires `cli_command`, so Bun-routed invocations were
  previously invisible to usage analytics. The emit reuses the existing
  PostHog client (`autonomy/telemetry.sh`), is fire-and-forget and backgrounded
  (no added latency), honors the existing opt-out (`LOKI_TELEMETRY_DISABLED=true`
  / `DO_NOT_TRACK=1`), and sends only the subcommand name (never args, flags,
  or paths). No double-counting: the bash route still emits its own copy from
  `main()`, and the two routes are mutually exclusive per invocation.

### Notes
- No behavior change to any command, no new flags, no new env vars. The
  existing opt-out continues to suppress all telemetry including this new emit.
- NOT tested in this release: real end-to-end PostHog ingestion (verified only
  via a local curl-intercept that the event fires when enabled and is
  suppressed when opted out); channel detection (docker/homebrew/npm) on a
  fresh install of each distribution channel.

## [7.8.1] - 2026-05-29

PATCH release. Makes `loki start` with no PRD smarter: it reuses the previously
generated PRD instead of regenerating it every run, and the first-run analysis
is sharper.

### Changed

- **Staleness-aware generated-PRD reuse.** On a no-PRD run, Loki now computes a
  cheap, clone-stable codebase signature (git HEAD + a dirty-flag, or a
  path+size file hash off-git; `.loki/` and `.git/` churn excluded) stored at
  `.loki/state/prd-signature.json`, and decides:
  - first run (no generated PRD) -> generate a fresh PRD;
  - signature unchanged -> REUSE the existing `.loki/generated-prd.md` as-is
    (no regeneration);
  - codebase changed -> UPDATE the PRD incrementally (reconcile, do not
    regenerate from scratch);
  - no recorded signature (older generated PRD) -> update (safe default).
  Previously every no-PRD run blindly reused the generated PRD with no staleness
  check, and the first run always regenerated. The decision is made once per run
  so the cached prompt prefix stays stable across iterations. The user-PRD path
  is unchanged (no signature is written for user-supplied PRDs).
- **Sharper first-run codebase analysis.** The CODEBASE_ANALYSIS_MODE
  instruction is now a focused three-pass prompt (orient on high-signal
  manifests, locate entrypoints/API/tests, then write a fixed-section PRD)
  instead of a blind full scan. More efficient and more accurate, and the fixed
  section template makes later incremental updates tractable.

### Added

- **`loki start --regen-prd`** (alias `--regenerate-prd` / `--regen`, or
  `LOKI_PRD_REGEN=1`) forces a fresh PRD, overriding reuse.

## [7.8.0] - 2026-05-29

MINOR release. Two additive Claude Code feature adoptions. Both are gated on
the installed CLI supporting the flag and fall back to the exact current
behavior, so nothing changes for users on an older Claude Code.

A prior audit of Claude Code 2.1.157 vs Loki's usage confirmed NOTHING is
broken or missing-critical: all flags Loki passes are active with unchanged
semantics and the stream-json output schema (which Loki's parser consumes) is
intact. These two adoptions are pure improvements.

### Added

- **`--setting-sources user,project,local`** on the Claude provider invocation
  (when supported). Pins which settings sources Claude Code loads so Loki's
  invocation does not drift if the implicit default changes upstream.
  Behavior-neutral (these are the standard sources). Opt out with
  `LOKI_SETTING_SOURCES=off`.
- **`--include-partial-messages`** so the agent's output streams to the
  dashboard and terminal in real time (incremental deltas) instead of appearing
  only at message boundaries. The stream-json parser gained an additive
  `stream_event` branch that renders `content_block_delta` text live and
  de-dupes against the final assistant message (no double-print). When partial
  messages are off or unsupported, no `stream_event` lines arrive and the parser
  behaves exactly as before. Opt out with `LOKI_PARTIAL_MESSAGES=off`.

### Deferred

- Session continuity (`--session-id` / `--resume`) was investigated and
  deliberately NOT adopted: the token savings it would offer are already
  captured by Loki's existing prompt-cache strategy (a resumed call gets a
  near-full cache hit on the static prefix anyway), while session resume would
  add unbounded transcript growth and a cache-miss trap. Verified by repro; may
  revisit with real-run A/B data.

## [7.7.34] - 2026-05-29

PATCH release. Stop now actually stops the autonomous AGENT, not just the
orchestrator. This is the real fix for the recurring "dashboard says STOPPED
but the terminal keeps running and editing files" report.

### Fixed

- **The autonomous agent kept running after Stop.** `loki start` runs an
  orchestrator (`/tmp/loki-run-*.sh`) that spawns the provider agent
  (`claude`/`codex`/`aider`) as a child. Stop signaled only the orchestrator
  pid; when the orchestrator died (especially on SIGKILL, which skips its
  cleanup trap) the agent CHILD reparented to init (PPID 1) and kept iterating.
  v7.7.33's cwd reaper only matched `loki-run-*.sh`, never the agent, so the
  agent survived. Root-caused on a live session (agent PID alive, PPID=1,
  cwd=project, still editing).
- **Fix: process-group teardown.** A NON-interactive runner (script, CI, or
  background `loki start`) is now launched as a session / process-group leader
  (via `setsid`, or perl/python `setsid` on macOS which has no `setsid` binary),
  so the orchestrator, the agent, and all monitors share ONE dedicated process
  group whose pgid is recorded at `.loki/loki.pgid`. All three stop paths
  (`loki stop`, `POST /api/control/stop`, `POST /api/running-projects/stop`)
  signal the whole group (`kill -- -PGID` / `os.killpg`): SIGTERM, wait, then
  SIGKILL, so the agent dies atomically with the orchestrator, no orphan window,
  even if it ignores SIGTERM. Verified end-to-end: a SIGTERM-ignoring agent
  child sharing the group is reaped by Stop.
- **Interactive `loki start` keeps Ctrl+C.** Creating a new session detaches the
  controlling terminal, which would break the terminal Ctrl+C pause/exit UX. So
  an INTERACTIVE foreground `loki start` is NOT group-launched (it keeps its
  tty); for that case stop relies on the agent sweep below rather than a group
  kill (a group kill on a shared shell group could kill the user's shell). Use
  `LOKI_FORCE_NEW_SESSION=1` to force group mode, `LOKI_NO_NEW_SESSION=1` to
  disable it.
- **Backstop for already-orphaned agents.** The dashboard reaper now also
  matches the agent by a stable `[LOKI-AUTONOMY-AGENT]` sentinel (the first
