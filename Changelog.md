# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.7.8] - 2026-05-24

PATCH release. v7.7.0 LSP acceptance criterion #5: system prompt now
instructs agents WHEN to call the LSP grounding tools.

### Added

- `LSP_GROUNDING_INSTRUCTION` in both bash (`autonomy/run.sh:9405`) and
  TS (`loki-ts/src/runner/build_prompt.ts:222`) prompt templates. The
  instruction tells agents: (1) before writing any reference to a symbol
  not already read, call `lsp_check_exists`; (2) after editing a file,
  call `lsp_get_diagnostics`; (3) for name-based definition lookup, call
  `lsp_find_definition_by_name`. Skip silently when LSP server absent.
- Injected in all 6 prompt-stitch sites (4 legacy `echo` modes + 2
  static-first paths -- degraded + full). Cache-stable: lives in the
  cache prefix so first-call cost is paid once.

### Verified

- Bash + TS prompt outputs both contain the LSP_GROUNDING line
- 60/60 build_prompt parity fixtures regenerated and pass (bash + TS
  byte-identical)
- 23/23 local-ci PASS
- The instruction text references the exact MCP tool names registered
  by mcp/lsp_proxy.py so agents can invoke them without guessing

### NOT tested in this release

- Whether real agents actually call `lsp_check_exists` in practice
  (the instruction is in the prompt; behavior change requires running
  real sessions with the lsp-proxy MCP server active + a fabricated-
  symbol test case)
- The 30% retry-reduction benchmark from v7.7.0 acceptance #2 is still
  pending (UT2-5)

## [7.7.7] - 2026-05-24

PATCH release. Real-user end-to-end validation surfaced 3 bugs in the
B-3 memory-enrichment chain that synthetic tests had missed. All fixed.

### Fixed

- **B-3a v2 (non-git projects)**: v7.6.4 capture-on-completion only
  worked when target_dir was a git repo. Real-user test on
  /tmp/loki-validate (no git init) produced `files_modified: []` because
  `git rev-parse HEAD` failed silently. Now: detect git vs non-git up
  front; for non-git dirs, use a `find -newer .loki/state/orchestrator.json`
  snapshot diff with noise-dir exclusion. Belt-and-suspenders: if find
  returns nothing, fall back to a plain `find -maxdepth 3` listing
  capped at 50 files. Works in any project, git or not.
- **B-3b filename mismatch**: v7.6.4 looked for
  `.loki/metrics/efficiency/iter-N.json` but the actual filename is
  `iteration-N.json`. Tokens never got loaded into the episode.
  Now both filenames are checked.
- **B-3d glob + portability**: `loki memory economics` used `compgen -G`
  which is bash-only and only matched `iter-*.json`. Switched to
  portable `ls` checks with both `iteration-*.json` and `iter-*.json`
  patterns. Python `glob` already dedups via `set()`. Verified end-to-end:
  real session shows 10,279 tokens, $0.7064 (was "No data" before).

### Verified

- Real session on /tmp/loki-validate (Express PRD, no git init):
  `loki memory economics` now returns full JSON with iteration count,
  token totals, cost, model/phase breakdown
- bash -n autonomy/run.sh + autonomy/loki clean
- 23/23 local-ci PASS

### NOT tested in this release

- B-3a v2 against a real git repo (the previous git-only path is
  unchanged so should still work, but no regression test was added)
- F-3 intelligent USAGE regen quality (separate bug: real-user test
  showed regen got the port wrong -- said "port 3000" when server.js
  was on 3001). Tracked as a follow-up; likely needs the planning-tier
  model to read server.js content instead of just inferring from
  package.json. Deferred.

## [7.7.6] - 2026-05-24

PATCH release. Build-system reliability: every release in v7.6.2..v7.7.5
required two `bash scripts/local-ci.sh` runs because bun-parity matrix
failed on the first attempt and passed on the second with identical code.

### Fixed

- `scripts/local-ci.sh` bun-parity matrix gets a retry-on-flake wrapper:
  on a first-run mismatch, sleep 1s and retry the full matrix once.
  Pass if either attempt is clean. Stops wasting 2x the local-ci time
  per release. The deeper root cause (something in step 8's
  test-cli-commands.sh polluting state for step 9) tracked in UT2-10
  but no longer blocks ergonomics.

### Verified

- bash -n scripts/local-ci.sh clean
- Local-CI runs end-to-end and reports 23/23 PASS
- Retry branch syntactically correct + bash-tested

### NOT tested

- Whether the retry actually fired in any post-fix run (it ran cleanly
  on attempt 1 this time). The retry is dormant insurance; future
  flaky runs will activate it without re-printing the failure.

## [7.7.5] - 2026-05-24

PATCH release. URGENT bug fixes from a real user-reported v7.7.3 session
that flooded the agent output with `mv` errors and crashed the dashboard
mid-iteration.

### Fixed (BOTH CRITICAL real-user impact)

- **`mv` rename race in `write_dashboard_state`**: `.loki/dashboard-state.json.tmp`
  was reused across concurrent background writers. When two processes
  raced, one would clobber the other's content, then the loser's mv would
  fail with `No such file or directory` because the winner already moved
  the shared .tmp away. This flooded the agent's Bash tool output with
  dozens of `mv: rename .loki/dashboard-state.json.tmp ...` errors per
  iteration, breaking readability and confusing the agent. **Fix**: tmp
  file now uses PID + RANDOM suffix (`${output_file}.tmp.$$.$RANDOM`) so
  each process has its own unique tmp. Belt-and-suspenders: `mv` stderr
  silenced + cleanup on any residual failure.

- **Dashboard PID still killed by `kill_provider_child`** (v7.6.2 fix
  incomplete): v7.6.2 added a protected-PID list but only read `*.pid`
  files. The canonical `register_pid` helper (run.sh:873) writes
  `*.json` files named `<PID>.json` -- the dashboard's PID was registered
  as JSON and missed the protection set, so it got SIGKILL'd by the
  provider cascade. User saw `Killed: 9` for the dashboard within
  seconds of `loki start`. **Fix**: `kill_provider_child` now reads
  BOTH `*.pid` files (legacy) AND `*.json` files (canonical registry,
  filename IS the PID). Validates numeric + alive before adding.

### Verified

- `bash -n autonomy/run.sh` clean
- 23/23 local-ci PASS
- Code path inspection confirms register_pid's JSON registry now feeds
