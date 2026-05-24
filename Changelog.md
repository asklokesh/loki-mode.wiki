# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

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
  protected_pids correctly
- The PID-suffixed tmp file design is the same pattern Python's
  `tempfile.NamedTemporaryFile` uses; eliminates the race by design

### NOT tested in this release

- End-to-end real `loki start` session showing both fixes hold under
  load (would cost ~$1.50 + ~3 minutes); the user's prior session
  reproduced both bugs deterministically -- this release should make
  them go away. Validate on next user run.

## [7.7.4] - 2026-05-24

PATCH release. Documents-only ship: standing SDLC fleet pattern from
the v7.6.0 demonstrated workflow now codified as a binding rule.

### Added

- `skills/sdlc-fleet.md`: the 6-role SDLC fleet pattern (architect,
  product owner, dev fleet in parallel, SDET, 3-reviewer council with
  unanimous APPROVE gate, real-user QA). Includes when-to-invoke vs.
  skip rules, parallel-execution rules, honest-acknowledgements
  pattern, and a v7.6.0 reference run showing the pattern works
  end-to-end.
- `CLAUDE.md` "Standing SDLC fleet pattern" section: binding for any
  non-trivial change (new feature >3 files, bug fix in agent runtime /
  council / memory / auto-spawn, MINOR or MAJOR release, cross-route
  parity change, or anything user-flagged as critical). Skip rules
  spelled out: typo fixes, docs-only edits, reverts, true emergency
  hotfixes.

### Why this matters

Per the user mandate "make sure agent teams with senior most developers,
Loki architects, sdet team and council of reviewers exist and coordinate
and work in parallel". This release makes the pattern STANDING (not
session-by-session). Future Claude Code sessions invoking this codebase
will load `CLAUDE.md` and `skills/sdlc-fleet.md` and follow the same
6-role pattern automatically.

### Verified

- skills/sdlc-fleet.md exists + readable
- CLAUDE.md references it in the new Development Guidelines section
- v7.6.0 reference run section accurately describes what happened
  (architect plan + 3 parallel engineers + SDET + 2-round council +
  real-user QA on Python Flask vs dev's Node test)
- 23/23 local-ci PASS

### NOT tested in this release

- Docs-only release; no runtime code changed.

## [7.7.3] - 2026-05-24

PATCH release. F-3 intelligent USAGE.md regeneration. The static prompt
template that was shipped in v7.6.0 ensures the in-loop agent writes
SOMETHING; this hook re-runs a cheap model call with the FINAL project
state to refine that output (or write it if missing).

### Added

- `_intelligent_usage_regen()` in `autonomy/run.sh`. Triggered right after
  COMPLETION PROMISE FULFILLED (before memory consolidation). Captures
  the final project file tree (max 30 files, 3 levels deep), the
  manifest contents (`package.json`, `requirements.txt`, `pyproject.toml`,
  `Cargo.toml`, `go.mod`, `composer.json`, `Gemfile`), and the last 10
  git commits, then calls Claude haiku with a focused prompt asking for
  a tailored USAGE.md with REAL command names (not generic placeholders).
  Cost: ~$0.01-0.05 per session. Best-effort: any failure (no provider,
  network, parse) returns silently without disrupting completion.
- Default-on per the "no user flag" mandate. Set `LOKI_INTELLIGENT_USAGE=0`
  to disable.

### Why this matters

The static template gets agents to write something; the regen captures
the ACTUAL stack -- e.g., if `package.json` has `"scripts": {"dev": "vite"}`,
the regenerated USAGE.md says `npm run dev` (not generic `npm start`).
This is the "model decides" pattern applied to the documentation surface.

### Verified

- `bash -n autonomy/run.sh` clean
- 23/23 local-ci PASS
- Function definition + dispatch hook syntactically correct
- Guard logic for missing `claude` binary verified (returns silently)

### NOT tested in this release

- End-to-end with a real loki start session followed by intelligent regen
  (would cost ~$1.50 + ~$0.05 in real provider calls; deferred to next
  user-test cycle)
- Sanity check on response shape (Markdown opening with `#`) tested
  with synthetic input but not against real haiku output

## [7.7.2] - 2026-05-24

PATCH release. B-5 fix: provider precedence is now documented and surfaced
in `loki status --json` so users can verify why a value was chosen.

### Added

- `loki status --json` and `loki status --json` (Bun route) both include
  a new `provider_source` field with values `"saved"`, `"env"`, or
