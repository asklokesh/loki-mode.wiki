# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [6.79.0] - Release-gate dep fix, contributor docs, state-machine doc auto-regen, providers/models endpoint, model-catalog probe cron

v6.78.0 introduced a `gate` job in the Release workflow that successfully blocked
the publish jobs -- but the gate itself failed because its pip install was
narrower than the matrix Tests workflow, so v6.78.0 never reached npm/Docker
despite passing the full Tests matrix. This release fixes the gate and adds the
remaining Release 2 work: contributor policy, doc-staleness automation, the
backend half of the dynamic model catalog wiring, and a weekly cron that surfaces
new provider models for review.

### Fixed
- **Release gate dependency install** (`.github/workflows/release.yml`):
  the gate now installs the same package set as `python-tests` in
  `test.yml` (`fastapi httpx pydantic sqlalchemy[asyncio] aiosqlite uvicorn`).
  Previously it pip-installed only `pytest`, so the test collection failed
  with `ModuleNotFoundError: httpx / sqlalchemy` and blocked the publish.

### Added
- **`/api/providers/models` endpoint** (`dashboard/server.py`): returns
  `providers/model_catalog.json` verbatim with a degraded fallback if the
  file is missing. Future frontend rebuilds can drop hardcoded model lists
  in favour of this endpoint -- this release ships the backend half only,
  so the change is purely additive.
- **`tools/regen-state-machine-refs.py`**: scans
  `docs/architecture/STATE-MACHINES.md` for ``<file>:<line> (func_name)``
  patterns, locates each named function in the source, and reports or fixes
  any drift. Run `--fix` to rewrite, `--strict` for CI gating. Initial run
  on this commit corrected 12 stale line references (run.sh and
  completion-council.sh have grown since v6.6.1).
- **`tools/probe-model-catalog.py`**: probes Anthropic / OpenAI / Google
  docs pages for model IDs not yet in `model_catalog.json` and emits a
  human or `--json` report. Conservative regex set, no auto-rewrite.
- **`.github/workflows/model-catalog-probe.yml`**: weekly cron (Mondays
  14:00 UTC) runs the probe. If new candidates appear, opens or updates a
  draft PR on `auto/model-catalog-probe` with the report. Idempotent.
- **`CONTRIBUTING.md` updates**: documents the pre-push hook installer,
  the fact that `claude-review` is intentionally skipped on fork PRs, the
  no-version-bump-in-PR rule, and the maintainer-may-re-implement
  convention with explicit credit. Spells out when a PR is closed
  vs. merged so contributor expectations are clear up front.

### Changed
- `docs/architecture/STATE-MACHINES.md`: 12 line-number references updated
  by `regen-state-machine-refs.py --fix`. Function names are unchanged;
  only the trailing line numbers moved as the source files grew.

### Verification
- Pre-push hook: 567/567 pytest pass.
- `python3 tools/regen-state-machine-refs.py` -> "OK -- no drift".
- `python3 -c "import yaml; yaml.safe_load(open('.github/workflows/model-catalog-probe.yml'))"`: valid.
- Endpoint smoke-tested: `dashboard/server.py` imports cleanly, catalog
  file resolves to 5 providers (`claude codex gemini cline aider`).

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
