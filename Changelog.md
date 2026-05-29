# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.7.31] - 2026-05-29

PATCH release. Makes the dashboard Stop button (and `loki stop`) take effect
within ~1s instead of up to 60s, stops a dead session from showing as
"running" in the switcher, and fixes the autonomous agent refusing to do work
because it read the user's global CLAUDE.md.

### Fixed

- **Dashboard Stop button (and `loki stop`) did not stop execution
  promptly.** The inter-iteration countdown slept in 10s chunks (60s for long
  waits) and never checked the STOP file, and bash deferred the Stop endpoint's
  SIGTERM until the current sleep chunk finished. So a Stop issued during the
  wait did nothing for up to 60s, and the app the runner had started kept
  logging the whole time. The countdown now ticks every 1s and checks the
  STOP/PAUSE signal on every tick, so Stop and SIGTERM take effect within ~1s.
  Reproduced and verified.
- **A dead session showed as "running" in the multi-project switcher.**
  `/api/running-projects` fell back to `session.json` status when a recorded
  pid was dead, so a hard-killed or crashed session whose `session.json` still
  said "running" stayed green and the Stop button targeted a dead pid. A
  recorded-but-dead pid is now authoritative; the `session.json` fallback only
  applies to legacy sessions that never recorded a pid.
- **The autonomous agent refused to work and exited in ~30s.** When `loki
  start` spawned the Claude provider, the agent read the user's global
  `~/.claude/CLAUDE.md` (rules like "always ask for clarification", "never
  commit without permission"), judged it to conflict with Loki's "never ask,
  never stop" prompt (which was only a user-message instruction, lower
  precedence), called AskUserQuestion, and exited having done nothing. Loki now
  passes `--append-system-prompt` with an authorization + precedence override
  so the loki_system instructions win for the authorized autonomous session.
  An appended system prompt outranks CLAUDE.md memory (verified empirically:
  with a conflicting CLAUDE.md, the agent refused without the flag and proceeded
  with it). Default-on; opt out with `LOKI_AUTONOMY_OVERRIDE=off`. Loki never
  edits the user's CLAUDE.md. Applied on both the bash and Bun routes (override
  text kept byte-identical between `providers/claude.sh` and
  `loki-ts/src/providers/claude_flags.ts`). The override is deliberately
  narrow: it does not relax any safety rule, it keeps git checkpoints local
  only (never push/force-push) and staged by explicit path (never `git add
  -A`), and it leaves destructive or irreversible actions (deleting data,
  dropping databases, publishing, rotating secrets, touching production) out of
  scope. Note: with the override on, `loki start` will make local atomic git
  checkpoints in the target repo as it works (this is Loki's existing RALPH
  checkpoint behavior, now unblocked); it never pushes. Council voter agents do
  NOT receive the override, so reviewers keep their ability to raise CONCERN or
  REJECT.

### Docs

- README install section now lists prerequisites (provider CLI, Python 3.10+,
  Git, curl; recommended Bun, Node/npm, jq, Docker) before the install
  commands. Refreshed the Runtime Architecture section to reflect that the Bun
  migration is on `main` (not a feature branch) and the current routed-command
  set, and fixed stale Docker image tags in the install table.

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
