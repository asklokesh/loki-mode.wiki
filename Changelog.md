# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [7.4.17] - 2026-04-26

PATCH release. Fixes 3 real bugs surfaced by a `loki quick "build a
landing page with a signup form"` user run, plus enriches the dashboard
task-detail modal so it actually shows what we have.

### Fixed

- **pytest gate fired on JS-only projects** with a `tests/` directory
  containing `*.test.js` files. The mere existence of `tests/` was
  treated as a Python project signal -> pytest collected 0 tests ->
  gate FAILED -> next iteration's prompt got "QUALITY GATE FAILURES:
  test_coverage" injected, telling the LLM to "fix" non-existent
  Python tests. v7.4.17 now requires `setup.py` / `pyproject.toml` /
  `setup.cfg` / `pytest.ini` / `conftest.py` OR actual `test_*.py` /
  `*_test.py` / `conftest.py` files inside `tests/`. Closes the
  user-reproduced "false test_coverage gate FAILED" cycle.

- **Completion was never recognized when `loki_complete_task` MCP
  tool wasn't surfaced.** User's run showed the LLM say "the
  loki_complete_task MCP tool isn't loaded in this environment, so
  completion is signaled via the checklist". The runner kept
  iterating because no `.loki/signals/TASK_COMPLETION_CLAIMED`
  file got written. v7.4.17 adds a file-based fallback at
  `.loki/signals/COMPLETION_REQUESTED` -- the LLM can simply
  `touch` that file (optionally with a statement); the runner
  synthesizes a completion payload with confidence=medium. The
  prompt now tells the LLM about this fallback explicitly.

- **Dashboard task-detail modal was empty for #todo-* tasks** (and
  hid the User Story for #prd-* tasks even though the backend was
  sending it). Two fixes:
  (a) `autonomy/run.sh` now enriches TodoWrite items with title,
      description, source tag, and activeForm. The modal at least
      explains "this is the LLM's internal scratch list, not a
      PRD-derived work item".
  (b) `dashboard-ui/components/loki-task-board.js` now renders
      `User Story` and `Source` modal sections (both gated on
      data presence). PRD-derived tasks have user_story populated
      from the parser; TodoWrite items have source="claude_code_
      todowrite". Both were silently dropped before.

### Added (dashboard frontend rebuild)

- `dashboard/static/index.html` regenerated with the new modal
  sections (514.3 KB; written to both `dashboard-ui/dist/` and
  `dashboard/static/`).

### Process honesty note

This release is reactive: the user shipped real production traffic
(`loki quick`, then `loki start docs/PRD.md`) and surfaced 4 bugs
in 2 sessions. The user-mandated monitor/test/fix loop is the only
way these get caught -- synthetic CI doesn't run pytest gate against
JS-only fixtures, doesn't simulate missing MCP tools, and clicks
no dashboard modals.

Codex / Gemini integration upgrades (latest CLI features documented
in providers/codex.sh + gemini.sh) deferred to v7.4.18 -- they need
their own scoping and a Codex stub-binary test harness expansion.

14 version locations bumped 7.4.16 -> 7.4.17.

## [7.4.16] - 2026-04-26

PATCH release. Production-blocking bug reported by a Bun-installed user:
`loki start docs/PRD.md` paused immediately after the first action with
"Checkpoint pause requested - pausing now" -- without the user pressing
Ctrl+C.

### Fixed (CRITICAL)

- **Stale `PAUSE_AT_CHECKPOINT` survived across sessions** and triggered
  immediate pause on next `loki start`. Root cause: the init cleanup at
  `autonomy/run.sh:3052` cleaned `PAUSE`, `STOP`, `HUMAN_INPUT.md` but
  was never updated when `PAUSE_AT_CHECKPOINT` (and siblings `PAUSED.md`
  + `COMPLETED`) were added to the signal-file family later. Classic
  regression -- new files added without updating cleanup.

  The user's reproduction:
  1. Prior session: user pressed Ctrl+C in checkpoint mode
     -> `.loki/PAUSE_AT_CHECKPOINT` created (run.sh:11467)
     -> session exited normally
  2. Next session: `loki start docs/PRD.md`
     -> init_loki_dir cleaned PAUSE/STOP/HUMAN_INPUT only
     -> PAUSE_AT_CHECKPOINT survived
     -> PRD-driven mode auto-switched to checkpoint (run.sh:10276)
     -> first intervention check saw PAUSE_AT_CHECKPOINT + checkpoint mode
     -> "Checkpoint pause requested - pausing now"

  v5.20.13 originally added stale-control-file cleanup
  ("Clean stale control files on start"); this PATCH extends it to the
  3 signal files added since then.

  Verified by reproducer: seeded `.loki/PAUSE_AT_CHECKPOINT`, ran
  `init_loki_dir`, confirmed file is gone.

### Fixed (parity, prevents same bug on Bun route)

- **TS runner (autonomous.ts) had ZERO stale-signal cleanup** at
  startup. `ensureLokiDirs` only `mkdir`'d directories. Added
  `cleanStaleSignalFiles` mirroring the bash list (PAUSE,
  PAUSE_AT_CHECKPOINT, PAUSED.md, STOP, COMPLETED, HUMAN_INPUT.md).
  Without this, the Bun-route runner would have suffered the EXACT
  same bug -- and worse, since it had nothing to begin with.

### Verification

- Reproducer: seed all 3 stale signal files in `.loki/`, run
  `init_loki_dir`, confirm cleanup
- `bash scripts/local-ci.sh --fast`: all checks pass
- `bash -n autonomy/run.sh`: clean
- `bun run typecheck` + `bun test`: 549 pass / 0 fail

### Process honesty note

This bug was reported by a real user running the Bun-installed copy
in production. It would NOT have been caught by local-ci or the parity
matrix because both run in fresh `.loki/` dirs (no stale state). The
user's "monitor/test/fix/repeat" loop at the project level worked --
real signal from real users surfaced what synthetic tests missed.

Discord-reported items (Codex state, parallel BMAD sessions, BMAD
per-story scoping, awesome-agent-orchestrators PR submission) are
queued for v7.4.17 to keep this fix atomic and shippable now.

14 version locations bumped 7.4.15 -> 7.4.16.

## [7.4.15] - 2026-04-26

PATCH release. Fixes a real bug found in the v7.4.14 post-release
smoke test (the "monitor/test/fix/release/repeat" loop, iteration 2).

### Fixed

- **`loki self-update --check` failed when loki was invoked via
  absolute path or via a symlink directory not on PATH.** The v7.4.14
  detection logic used `command -v loki` which searches the caller's
  PATH; users running `~/.bun/bin/loki self-update` (the literal path
  they just typed) saw "loki is not on PATH. Cannot self-update."
  even though they were obviously running loki.

  v7.4.15 uses `${BASH_SOURCE[0]}` (the running script's actual path)
