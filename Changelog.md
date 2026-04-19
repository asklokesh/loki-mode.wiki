# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [6.78.0] - CI hardening: pre-push hook, Release gated on tests, claude-review scoped to internal PRs, Pydantic v2 config migration

After v6.77.1 shipped a test-suite-red commit to main (caught only because I
happened to be watching CI), it's clear the release pipeline needed two
reinforcements: a local guard that runs the tests before `git push`, and a
server-side gate that blocks the Release workflow from running until tests
pass. Both land in this release.

### Added
- **Pre-push git hook** (`.githooks/pre-push`): runs `bash -n` on
  `autonomy/run.sh` and `autonomy/loki`, then `python3 -m pytest -q`.
  Aborts the push if anything fails. Bypass with `PRE_PUSH_SKIP=1 git push`
  (intentionally inconvenient).
- **`scripts/install-hooks.sh`**: one-shot installer that sets
  `git config core.hooksPath .githooks`. Idempotent.

### Changed
- **`.github/workflows/release.yml`**: new `gate` job runs `bash -n` and
  `pytest` before any publish job. All downstream jobs (`release`,
  `publish-npm`, `publish-docker`, `publish-vscode`, `publish-ts-sdk`,
  `publish-python-sdk`, `update-homebrew`, `notify-slack`) cannot start
  until the gate passes. This is why v6.77.1's in-flight Release was
  manually cancelled; v6.78.0 makes the cancellation automatic.
- **`.github/workflows/claude-code-review.yml`**: guarded with
  `if: github.event.pull_request.head.repo.fork == false`. Fork PRs no
  longer show a perpetually-red claude-review check they cannot fix
  (GitHub does not expose secrets or OIDC tokens to fork-triggered
  workflows). Internal PRs still get the AI review.
- **`collab/api.py`**: migrated `class Config: from_attributes = True`
  on `UserResponse` to the Pydantic v2 `model_config = ConfigDict(...)`
  idiom, removing the `PydanticDeprecatedSince20` warning from CI logs.

### Verification
- `.githooks/pre-push` executes locally: bash syntax clean, 567/567
  pytest green.
- `python3 -m pytest -W error::DeprecationWarning tests/test_api_v2.py`
  passes (was emitting the Pydantic v2 warning previously).
- `python3 -c "import yaml; yaml.safe_load(open('.github/workflows/release.yml'))"`:
  YAML valid; `release` job declares `needs: gate`.

## [6.77.2] - Test fix: update test_task_ids_hierarchical for scoped IDs

v6.77.1 added change-scoping to OpenSpec task IDs (`openspec-<change>-N.M`),
but the pre-existing `tests/test_openspec_adapter.py::TestTasksParser::
test_task_ids_hierarchical` still asserted the old unscoped `openspec-N.M`
format and started failing on CI. Fix: rewrite the assertion to recognize
the scoped form while still verifying the trailing `N.M` is numeric.
Local full suite: 567/567 pass.

## [6.77.1] - Orchestrator robustness: unbound var, Grep quoting, OpenSpec sentinel scoping

Three independent bugs that affected the autonomous loop. All three were first
surfaced by external contributors (thank you @alilxxey for reports feeding into
#152 and #153, and @vishnujayvel for #151); the fixes are re-implemented here
under the maintainer's release cadence so version-bump and CHANGELOG cadence
stay consistent.

### Fixed
- **`track_iteration_start` unbound-variable crash** (`autonomy/run.sh:3598`):
  under `set -uo pipefail`, `local task_json` without an initializer becomes
  unset. When the pending queue is empty (iteration 2+ on many runs), the
  enrichment block is skipped and the subsequent `[[ -z "$task_json" ]]`
  check fires "unbound variable" and kills the run. Fix: initialize
  `local task_json=""`, guard the intermediate reads with `${var:-}`, and
  fall back cleanly if `python3` exits non-zero.
- **Claude stream processor `NameError` on every Grep tool call**
  (`autonomy/run.sh:9843`): the Grep branch used an f-string containing a
  single-quoted Python literal (`tool_input.get('pattern', '')`) inside a
  `python3 -u -c '...'` heredoc that is itself wrapped in bash single
  quotes. The inner single quote closed bash SQ mid-code, Python saw a bare
  identifier, and every Grep tool call crashed with `NameError`. Fix: use
  double quotes and string concatenation so no SQ appears in the Python
  block. Matches the style already used by the neighbouring Glob branch.
- **OpenSpec sentinel leaks tasks across changes**
  (`autonomy/run.sh populate_openspec_queue`, `autonomy/openspec-adapter.py
  parse_tasks`): the sentinel `.loki/queue/.openspec-populated` was a
  single-touch marker, so switching `--openspec A` to `--openspec B` left
  change A's tasks in the pending queue and silently skipped loading B.
  Fix: sentinel now stores change path + content hash (two lines); same
  change + same content preserves progress on crash-restart; different
  path purges OpenSpec tasks from all three queue files and repopulates;
  different hash does the same. `parse_tasks()` gains an optional
  `change_name` argument that scopes task IDs as
  `openspec-<change>-<num>` so tasks from different changes cannot
  collide. Legacy single-line sentinels are safely treated as stale and
  trigger a clean reload.

### Added
- `tests/test-openspec-sentinel.sh` — 10 focused integration tests covering
  the six state transitions (fresh run, crash-restart, change switch,
  content edit, non-OpenSpec task preservation, legacy-sentinel upgrade).
  All 10 pass.
- `purge_openspec_from_queue()` helper in `autonomy/run.sh` that uses `jq`
  to atomically rewrite queue files keeping only `source != "openspec"`
  tasks.
- `_openspec_content_hash()` helper using Python `hashlib.md5` so hashing
  is identical on macOS and Linux (no `md5sum` vs `md5 -q` fork).

### Closed
- PR #152 (@alilxxey) — `task_json` init. Rolled into this release.
- PR #153 (@alilxxey) — Grep branch quoting. Rolled into this release.
- PR #151 (@vishnujayvel) — OpenSpec sentinel scope. Rolled into this release.

## [6.77.0] - Claude Opus 4.7 + dynamic model catalog + magic extractor fixes

Two areas of progress this release: (1) Claude Opus 4.7 becomes the default
Opus-tier model with 1M context and adaptive thinking, and a single catalog
file replaces hardcoded dated model IDs across providers. (2) Magic Modules
extractors now work on arbitrary project layouts (not just loki-mode's) and
the memory bridge's happy path works end-to-end against the real memory API.

### Added
- **Dynamic model catalog** (`providers/model_catalog.json`, `providers/models.sh`):
  single source of truth for provider/tier -> model ID mapping. New releases
  update one JSON file; every provider, doc, and dashboard picks it up.
  Resolution order: `LOKI_<PROVIDER>_MODEL_<TIER>` env > `LOKI_<PROVIDER>_MODEL` >
  catalog `latest_<tier>` entry.
- **Opus 4.7 defaults** (`providers/claude.sh`): 1M context at standard pricing,
  xhigh default effort, adaptive thinking. Claude CLI aliases `opus`/`sonnet`/
  `haiku` always resolve to the latest model -- no dated suffixes in shell.
- **Regression tests** (`tests/test_magic_extractors.py`): 10 unit tests covering
  design token extraction on generic layouts, PRD compound-name rules, MCP
  tool registration/callability, and the memory bridge store-then-recall path.

### Fixed
- **Design token extractor** (`magic/core/design_tokens.py`): previously only
  scanned loki-mode-specific paths (`web-app/src/`, `dashboard-ui/`) and
  returned 0 colors / 0 spacing for any other project. Now uses generic
  `**/*.css`, `**/*.tsx`, etc. patterns with an exclusion list
  (node_modules, dist, build, caches, VCS).
- **PRD scanner compound names** (`magic/core/prd_scanner.py`): phrases like
  "dashboard includes navigation" produced noisy compound names like
  `DashboardIncludesNavigation`, and "navigation sidebar search bar" spanned
  two unrelated components into `NavigationSidebarSearchBar`. Stop-word list
  now covers verb forms (includes, contains, built, ...) and modifier
  scanning stops at another UI component keyword.
- **Memory bridge API mismatch** (`magic/core/memory_bridge.py`): previously
  called `MemoryEngine(project_dir=...)` and `store_episode(content=..., tags=...)`
  which do not exist. Now correctly uses `MemoryEngine(base_path=...)`,
  constructs `EpisodeTrace` / `SemanticPattern` dataclasses, and calls
  `retrieve_relevant(context=..., top_k=...)`.

### Changed
