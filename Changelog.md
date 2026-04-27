# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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
  enabling codex live web search. Opt-in only because it sends
  prompts to a search backend; users may want to keep this off in
  air-gapped or compliance-restricted environments.

### Tests

`loki-ts/tests/runner/providers.test.ts` updated for new argv shape:
- Old: `argv = [exec, --full-auto, prompt]`
- New: `argv = [exec, --ask-for-approval, never, --sandbox, danger-full-access, ..., prompt]`

Two NEW tests added:
- `LOKI_CODEX_OUTPUT_LAST=false disables --output-last-message`
- `LOKI_CODEX_WEB_SEARCH=true appends --search`

Total provider test count: 36 -> 38, all pass.

### Deferred to v7.5.x (need orchestrator-level changes, not provider)

- **`--json` / `--experimental-json` event stream**: would change the
  entire output-parsing pipeline; needs coordinated runner edit.
- **`codex exec resume --last`**: session continuity across
  iterations; needs runner to track session_id per attempt.
- **`codex mcp add/list`**: bidirectional MCP bridge between loki and
  codex (loki could expose `loki_complete_task` etc. to codex via
  MCP); requires loki to ship its own MCP-client adapter for codex.
- **Subagents parallelism**: codex now supports subagents; would
  close the "no parallelism in degraded mode" gap; needs runner
  contract changes for non-Claude providers.

### Gemini provider

No changes this release. Gemini-CLI v0.39.1 (latest as of 2026-04-26)
features (resume-session, Vertex AI auth, MCP) are documented but
deferred -- per user direction "Gemini doesn't have much" customer
base relative to Codex.

### Verification

- `bun run typecheck`: clean
- `bun test tests/runner/providers.test.ts`: 38 pass / 0 fail
- `bash -n providers/codex.sh`: clean
- Pre-push gate per CLAUDE.md: `bash scripts/local-ci.sh --fast`

14 version locations bumped 7.4.17 -> 7.4.18.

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

