# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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
  Docker, npm) follow in a comparison table. Adds `loki self-update`
  as the canonical upgrade path. Sets the v8.0.0 direction
  explicitly: "v8 will be Bun-only".
  npm install still works without Bun (bash fallback), still gets
  feature parity, still works for everyone -- just no longer the
  recommended default.

### Verification

- `bash -n autonomy/loki`: clean
- `bash bin/loki self-update --check`: detects current manager
  correctly (verified bun: `~/.bun/install/global/...`, brew:
  Cellar paths)
- `bash bin/loki self-update --help`: prints usage
- `bash scripts/local-ci.sh`: per CLAUDE.md "Local CI Before Every
  Push" gate; results below

14 version locations bumped 7.4.13 -> 7.4.14.

## [7.4.13] - 2026-04-26

PATCH release. Fixes a real production bug found in the v7.4.12
post-release validation cycle.

### Fixed

- **First-run telemetry never fired for Bun-route users.** v7.4.12
  moved the install-event hook into `autonomy/loki main()`. But the
  8 ported commands (`version`, `status`, `doctor`, `stats`,
  `provider`, `memory`) bypass main() entirely -- bin/loki shim
  routes them straight to `bun loki-ts/dist/loki.js`. So fresh
  installs whose first command was a ported one (very likely --
  `loki version` is the obvious first thing to type) never created
  `~/.loki-first-run` and never fired the "installed" event. The
  v7.4.12 CHANGELOG claim that telemetry was "preserved" was
  partially wrong.

  v7.4.13 moves the hook into bin/loki shim itself (bash, runs
  before the route decision) so it fires regardless of which
  command + which route. Marker file unchanged
  (`~/.loki-first-run`); opt-out unchanged
  (`LOKI_TELEMETRY_DISABLED`, `DO_NOT_TRACK`); fire-and-forget
  contract preserved.

  Verified by `rm ~/.loki-first-run && bash bin/loki version` --
  marker is created.

### Process honesty note

This bug was found by manual production smoke after the v7.4.12
release shipped. It would NOT have been caught by local-ci because
the parity matrix doesn't exercise telemetry side effects. Adding
a telemetry-fires test is queued for v7.5.x once we have a stub
PostHog endpoint.

The user-mandated "monitor/test/fix/find bugs/fix/release/repeat"
loop caught this on iteration 1, before any user reported it.

14 version locations bumped 7.4.12 -> 7.4.13.

## [7.4.12] - 2026-04-26

PATCH release. Drops the npm `postinstall` script (was confusing
Bun users with "blocked 2 postinstalls" messages and arcane
`bun pm trust` instructions). Drops the redundant `loki-mode`
