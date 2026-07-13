# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## v7.129.1

### Fixed: reliable parallel work across multiple GitHub issues

Addresses a client report of running several issues concurrently from one checkout.

- **Merge-queue log spam:** `check_merge_queue` re-logged unconsumed
  `MERGE_REQUESTED` signals on every orchestrator pass when auto-merge was off
  (`--pr` without `--ship`), producing a long "Merge requested: testing/docs"
  loop that looked stuck while real work completed. It now logs once per feature
  and preserves the signal (the PR is left for a human to merge).
- **Nested-agent fan-out:** the fixed `testing`/`docs` worktree sub-streams each
  spawn a further nested `claude` session; when Loki runs inside another agent
  session (Claude Code sets `CLAUDECODE`, or the Loki Mode skill) those collide
  on the shared checkout. They now default OFF when nested (opt back in with
  `LOKI_PARALLEL_TESTING`/`LOKI_PARALLEL_DOCS=true`). Non-nested behavior unchanged.
- **Shared-checkout concurrency guard:** running several `loki start` in one
  checkout with a shared `.loki/` collided on non-namespaced worktrees/branches
  (issue-mode namespaces pids per session, so the old lock never tripped for
  different issues). `loki start` now fails fast with the safe per-issue command
  when a live sibling shares the default `.loki/`; runs that isolate their own
  `LOKI_DIR` are exempt. Escape hatch: `LOKI_ALLOW_SHARED_CHECKOUT=1`.

Docs: `skills/github-integration.md` documents the reliable N-issues-at-once
pattern (isolated git worktree + `LOKI_DIR` per issue) and in-session skill usage.

## v7.129.0

### Added: structured `--json-schema` output across the review + completion trust paths

Adopted Claude Code's native `--json-schema` structured output (verified against CLI
v2.1.207) for the verdict paths that previously parsed the model's free text or
prose-wrapped JSON. Each reviewer now emits schema-forced JSON that an adapter
re-materializes into the exact legacy text the downstream consumers already parse, so
every gate decision, mergeability score, and existing test stays byte-identical. This
removes a class of fragility where a markdown-wrapped or malformed verdict could be
mis-read.

- **Code-review verdict** (`autonomy/run.sh` `_dispatch_reviewer`, TS
  `loki-ts/src/runner/quality_gates.ts` `claudeReviewer`): both routes emit
  `--json-schema` and re-materialize `VERDICT: X\nFINDINGS: ...`. New
  `loki-ts/data/code-review-schema.json`, `autonomy/lib/cr-rematerialize.py`.
- **Council-v2 reviewer** (`autonomy/council-v2.sh`): structured verdict with the
  sed-carve retained as the fail-closed fallback. New
  `loki-ts/data/council-v2-schema.json`.
- **Done-recognition gate** (`autonomy/lib/done-recognition.sh`): structured verdict so
  the requirements array is always valid JSON. New
  `loki-ts/data/done-recognition-schema.json`.

All adoptions are claude-provider-only (codex/cline/aider keep their text calls),
flag-gated on `loki_claude_flag_supported "--json-schema"` (old CLIs fall through to the
prior text path), and opt-out with `LOKI_REVIEW_JSON_SCHEMA=off`. Every failure mode
(rc!=0, empty, malformed JSON, missing/invalid verdict, wrong stop_reason) falls closed
to the pre-existing safe direction (blocking / REJECT / inconclusive), never a default
PASS. A cross-field guard forces a FAIL verdict whenever any finding is Critical/High,
so a self-contradictory PASS+Critical can never be waved through non-blocking.

Note: `--json-schema` takes the schema as INLINE content, not a file path (a path is
rejected by the CLI).

### Fixed: council structured dispatch was silently non-functional

The council voter dispatch passed a file PATH to `claude --json-schema` on both routes,
which the CLI rejects (`Unrecognized token '/'`), so every structured council dispatch
failed and fell back to the heuristic text path. Now passes the schema content inline on
both routes, with a regression guard that asserts content-not-path.

### Fixed: `node --test` detection on Node 20+/26

Node 20+ made the human "spec" reporter the default for `node --test` (Node 26 emits it
even under output capture), whose `i pass N` / check-mark lines the tests-gate count
parser and zero-tests detector do not match (they expect TAP `# pass N` / `ok N -`).
Both copies of the config-less fallback (`autonomy/run.sh`, `autonomy/verify.sh`) now
force `--test-reporter=tap` for a deterministic, version-independent format. TAP has been
a stable built-in reporter since Node 18; no behavior change on older Node.

### Fixed: verify tests-gate false BLOCKED when `timeout` is absent, and unittest zero-discovery

The `loki verify` tests gate wrapped every test-runner invocation in a bare `timeout`,
which exits 127 ("command not found") on a system without GNU `timeout`/`gtimeout` (bare
macOS), and that was misread as a test failure -> spurious BLOCKED verdict. It now
resolves a `timeout`/`gtimeout` prefix once and degrades to running without a wall-clock
cap when neither is present. Separately, `python3 -m unittest` on a pytest-style suite of
bare `def test_*` functions discovers zero `TestCase` tests and exits 5; that is now
routed through the zero-tests guard as inconclusive (applicable-but-ran-no-tests) rather
than fail.

### Fixed: PRD-reuse mis-flagged by Loki's own session artifacts

`compute_codebase_signature` counted `HANDOFF.md` / `USAGE.md` (written and committed to
the repo root by the session-end completion path) as a codebase change, so a subsequent
PRD-reuse check saw a spurious "codebase changed" and flipped reuse to update, suppressing
the reuse disclosure. Those self-generated artifacts are now excluded from the signature.

## v7.128.2

### Fixed: cockpit fills the terminal + honest fleet (no stale-run zombies)

Three fixes that make `loki cockpit` genuinely useful instead of a tiny,
noisy-looking frame:

- Image scales to the terminal width. The inline image previously rendered at its
  native pixel size, so it appeared small in a corner of a large window. The
  encoder now sets the iTerm2 `width=<cols>` / Kitty `c=<cols>` from the terminal
  width so the cockpit fills the pane.
- Stale-run reconciliation. A reaped or crashed `loki start` left its registry
  entry frozen at status "running"/"building" with a dead pid, so the fleet
  accumulated 100+ zombie "BUILDING" entries. `get_fleet_runs` now reports a
  dead-pid in-flight entry as "stale", and the new `registry.reconcile_stale_runs()`
  (run opportunistically by the cockpit) marks them "stopped". The fleet header
  now reads "FLEET (N active / M total)" (or "M total, none active") so a long
  tail of finished runs is not alarming, and the list is ordered live-first.
- A not-running fleet entry no longer displays a frozen in-flight phase; it shows
  its reconciled status.

Tests: registry reconcile (3 new, tests/dashboard/test_registry_prune.py),
encoder width scaling + fleet header (cockpit.test.ts, now 26). Full bun suite
1190/0.

## v7.128.1

### Fixed: duplicate banner on `loki start` (new handoff + legacy ASCII banner)

The v7.126.0 `loki start` handoff renders the Autonomi brand banner, but run.sh
still printed its legacy ASCII "LOKI MODE" banner right after it, so an
interactive `loki start` showed TWO banners back to back. cmd_start now exports
`LOKI_BRAND_SHOWN=1` when the handoff runs, and run.sh skips the legacy banner in
that case. The legacy banner is unchanged on the non-handoff path (CI / --bg /
--yes / non-interactive / direct run.sh). New test tests/test-start-banner-dedup.sh.

## v7.128.0

### Added: `loki cockpit` renders the inline image out of the box (bundled wasm)

The cockpit now draws its full inline image on graphics-capable terminals
(iTerm2 / Kitty / WezTerm / Ghostty) with NOTHING to install. The SVG-to-PNG
rasterizer is a bundled, platform-independent WebAssembly build of resvg
(`@resvg/resvg-wasm`, shipped as `loki-ts/data/resvg.wasm`), so there is no
native compile step and no per-arch binary. Native `@resvg/resvg-js` is still
used automatically if a user happens to have it (fastest path); otherwise the
bundled wasm renders the frame. Only if both are somehow unavailable does the
cockpit fall back honestly to the text summary + browser dashboard.

