# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [7.4.20] - 2026-04-27

PATCH release. Fixes a code-review gate regression observed in the wild
on `agentbudget`: the `legacy-healing-auditor` reviewer pinned 9 of 10
iterations to a forced PAUSE on a greenfield project that has no
healing artifacts.

### Fixed: legacy-healing-auditor now gated on healing-mode signals

`skills/quality-gates.md` documents Gate 10 as conditional ("triggered
when `LOKI_HEAL_MODE=true` or `.loki/healing/friction-map.json`
exists"), but the reviewer-selection code unconditionally included
`legacy-healing-auditor` in the keyword pool. Common diff tokens like
`refactor`, `adapter`, and `migrate` routinely landed it in the top-2
slots on greenfield projects, where it would BLOCK on missing
characterization tests / missing adapter layers that the project never
agreed to maintain.

The auditor is now excluded from the selection pool unless one of:

- `LOKI_HEAL_MODE=true` (or `1`) env var is set, OR
- `.loki/healing/friction-map.json` exists in the project root

Effect on agentbudget-class projects: pool_size drops from 5 to 4 and
the auditor never fires. Healing projects (`loki heal ...`) get the
unchanged pre-v7.4.20 behavior.

Implemented symmetrically:
- `loki-ts/src/runner/quality_gates.ts` -- new `isHealingActive(cwd)`
  helper + `selectReviewers(diff, files, { healingActive })` opt
- `autonomy/run.sh:6332` -- new `LOKI_REVIEW_HEALING_ACTIVE` env var
  threaded into the SPECIALIST_SELECT python heredoc

### Verified locally before push

- `bun test`: 556 pass / 0 fail (4 new tests for the gating)
- `bun run typecheck`: clean
- `bash -n autonomy/run.sh`: clean
- Bash heredoc smoke test: confirmed pool_size=4 with healing OFF and
  pool_size=5 with `LOKI_REVIEW_HEALING_ACTIVE=true`

### NOT tested in this release

- End-to-end re-run of the agentbudget PRD with v7.4.20 to confirm the
  10-iteration PAUSE is gone. The fix is mechanically verified
  (auditor never reaches the reviewer-dispatch loop on a greenfield
  project) but a full PRD re-run is deferred.
- Counter-evidence override path (the broader fix discussed in chat)
  is NOT in this release. Reviewers can still BLOCK on findings the
  developer agent has factual evidence against. Tracked separately.

14 version locations bumped 7.4.19 -> 7.4.20.

## [7.4.19] - 2026-04-26

PATCH release. Two Discord-reported workflow gaps closed: parallel
BMAD stories and per-epic/per-story BMAD scope. No runtime behavior
changes outside the documented env vars.

### Added: BMAD per-epic / per-story scope filter

New env var `LOKI_BMAD_STORY_ID` narrows the BMAD context injected
into each iteration prompt to a single epic, story, or task subtree.

- Case-insensitive substring match against `id`, `key`, `name`,
  `story_id`, and `epic_id` on every node in the BMAD tree.
- Walks `epics`, `stories`, `tasks`, `items`, and `children` arrays
  so it works with both flat and deeply nested BMAD plans.
- If the filter matches nothing, Loki falls back to the full tree
  rather than silently injecting an empty plan -- a typo in the env
  var never hides all the work.

Implemented in `loki-ts/src/runner/build_prompt.ts`:
- `filterBmadTreeByStory(tree, storyId)` (new)
- `buildBmadContext()` and `formatBmadTasks()` honor the filter

Existing 551 Bun tests still pass after the change.

### Documented: parallel BMAD stories via `LOKI_DIR`

`UPGRADING.md` now documents the supported pattern for running two
or more BMAD stories in parallel from the same repo. Each session
needs its own state directory:

```bash
LOKI_DIR=.loki-story-A loki start prd-story-A.md
LOKI_DIR=.loki-story-B loki start prd-story-B.md
```

Each `LOKI_DIR` gets its own pid lock, queue, checkpoints, memory,
and event stream. For stronger isolation, pair `LOKI_DIR` with
`git worktree add`.

This is documentation only -- the underlying `LOKI_DIR` plumbing
already worked; users just had no canonical place to find it.

### Verified locally before push

- `bun test` -> 551 pass / 0 fail
- 14 version locations bumped in this commit
- `tests/test-cli-commands.sh` not touched (no CLI surface change)

### NOT tested in this release

- Two real concurrent `loki start` runs in the same repo with
  different `LOKI_DIR` values. Documentation mirrors the existing
  state-directory contract; integration test deferred.
- BMAD filter against a real published BMAD plan (only unit-tested
  against synthetic trees). Manual smoke test deferred.

## [7.4.18] - 2026-04-26

PATCH release. Codex provider upgraded to align with `@openai/codex`
v0.125.0 (latest as of 2026-04-26). Codex is identified as the next
big customer base after Claude, so parity matters.

### Changed: Codex provider argv

`--full-auto` (legacy preset) replaced with the explicit flags it
expands to:

- `--ask-for-approval never`        (was: implicit via `--full-auto`)
- `--sandbox danger-full-access`    (was: implicit via `--full-auto`)

Forward-compatible if the preset is renamed/removed in a future
codex release. Readable in `ps`/process listings -- you can see
exactly what is being granted to codex without grokking the preset.

`--full-auto` still works in v0.125 and earlier; we are not
broken-compat -- we are just opting into the canonical form.

Applied symmetrically to:
- `loki-ts/src/runner/providers.ts` (Bun-route)
- `providers/codex.sh` (bash-route)

### Added: Codex CLI v0.125 features (opt-in via env)

- **`LOKI_CODEX_OUTPUT_LAST` (default: `true`)**: appends
  `--output-last-message <path>.last-message` so the final response
  text is captured to a separate file. Cleaner than text-scraping
  the streaming output. Set to `false` to opt out.

- **`LOKI_CODEX_WEB_SEARCH` (default: `false`)**: appends `--search`
