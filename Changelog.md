# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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
  to derive the package install dir, then matches that against
  manager-specific path patterns. PATH no longer matters for
  detection; whatever path you used to invoke loki, self-update
  works.

  Verified against three scenarios:
    - Bun-installed via `~/.bun/install/global/...`: detects "bun"
    - Source-tree clone: detects "unknown" + suggests `git pull`
    - Direct invocation by absolute path: works (was broken in v7.4.14)

- **Better "unknown manager" error message.** Old message was
  "Cannot detect package manager"; new one detects whether the
  install dir contains `.git` (= source clone) and suggests
  `git pull` + rebuild instead of pointing at npm/bun/brew which
  don't apply.

### Process honesty note

This bug was found by the loop's iteration-2 smoke test of v7.4.14,
not by a user report. The fix shipped within minutes of the bug
discovery. local-ci pre-push gate caught nothing (the parity matrix
doesn't exercise self-update edge cases yet); a self-update e2e test
is queued for v7.5.x.

14 version locations bumped 7.4.14 -> 7.4.15.

## [7.4.14] - 2026-04-26

PATCH release. Ships the deferred items v7.4.12 promised "v7.4.13":
the `loki self-update` command + a Bun-first README rewrite.

### Added

- **`loki self-update`** -- one upgrade command for everyone.
  Auto-detects which package manager installed loki by resolving the
  `loki` binary path: `~/.bun/bin/...` -> bun;
  `*/Cellar/loki-mode/...` -> brew; `npm prefix/bin/loki` -> npm.
  Then runs the right upgrade command without you having to remember
  which one applies.

  - `loki self-update`            -- upgrade in place via current manager
  - `loki self-update --to bun`   -- switch to Bun (recommended for v8)
  - `loki self-update --to npm`   -- switch to npm
  - `loki self-update --to brew`  -- switch to Homebrew
  - `loki self-update --check`    -- print detected manager and exit
  - `loki self-update --help`     -- show usage

  Cross-manager switches install via the new manager FIRST (so a
  failed install does not leave you with no loki), then uninstall
  the old one (best-effort; failures non-fatal because you already
  have the new binary).

  Combines what was originally planned as TWO commands (`loki
  self-update` for in-place + a separate `loki migrate` for npm->Bun)
  into one. `loki migrate` is taken (codebase migration tool); the
  cross-manager switch is now `loki self-update --to <mgr>`.

  Aliases: `loki update` and `loki self_update` both work.

### Changed

- **README install section rewritten Bun-first.** Quick Start now
  leads with `bun install -g loki-mode`. Other methods (Homebrew,
