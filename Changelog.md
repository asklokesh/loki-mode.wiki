# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.64.0] - 2026-06-17

### Wave-5 bug-hunt fixes (server.py, mcp, app-runner) + coverage gate repair

Eleven bugs found by a read-only adversarial sweep of previously un-hunted live
surfaces, each re-verified against source and fixed with a non-vacuous regression
test (proven to fail pre-fix). Plus the every-release Coverage check, red since it
gained a threshold, root-caused and fixed.

- **Coverage CI gate repaired** (.github/workflows/coverage.yml): the job ran
  `bun test --coverage --coverage-reporter=lcov`, which writes lcov.info but pipes
  NO text summary, so the `^All files` line-% parse found nothing and the gate
  failed every run ("could not parse line coverage"). Now emits BOTH `text` (for
  the parse) and `lcov` (for the artifact), and strips ANSI before parsing.
- **/api/logs secret redaction** (dashboard/server.py): the endpoint returned raw
  session-log lines while its sibling /api/app-runner/logs redacted; now both run
  through the same redactor (sk-ant-/ghp_/Bearer/AWS secrets no longer leak).
- **WebSocket broadcast backpressure** (dashboard/server.py): one stalled client
  could freeze the broadcast + the 2s state pusher for all clients; sends now run
  concurrently with a per-client timeout and a dead client is dropped.
- **Cost/metrics/budget endpoints hardened** (dashboard/server.py): a corrupt
  efficiency or budget file (non-object JSON, non-numeric value) returned 500;
  now guarded (isinstance + AttributeError) and degrades cleanly.
- **MCP telemetry start/complete balance** (mcp/server.py): loki_findings and
  loki_counter_evidence_template emitted 'start' but skipped 'complete' on
  early-return paths, leaking start-times and corrupting execution-time signals;
  now balanced on every path.
- **MCP async loop no longer blocked** (mcp/server.py): loki_code_search ran a
  synchronous reindex subprocess (up to 300s) and a blocking ChromaDB query
  directly on the event loop; both offloaded via asyncio.to_thread.
- **MCP robustness** (mcp/server.py): loki_get_co_changes coerces mixed-type
  counts before sorting (was a TypeError crash); loki_task_queue_add uses
  setdefault (was a KeyError on a malformed queue).
- **app-runner PID-reuse + restart** (autonomy/app-runner.sh): health-check and
  watchdog now verify a process-identity token (ps lstart+comm) before trusting a
  reused PID (a foreign process is no longer reported healthy, and the watchdog no
  longer signals an innocent stranger); a failed restart now logs an error and
  returns non-zero instead of silently leaving the app stopped.

Gate green: pytest 1196 passed, bun typecheck clean, bun --coverage 1067 pass/0 fail.

## [7.63.1] - 2026-06-17

### Hotfix: doctor install-hint bash/Bun parity (GH Bun Parity went red on v7.63.0)

v7.63.0 added the per-provider doctor install hint on the Bun route's STDOUT to
match bash. That matched the local-ci parity harness (which captures 2>&1) but
broke the canonical GH bun-parity gate, which captures STDOUT only
(`>out 2>/dev/null`): the bash route emits the hint to STDERR, so on a runner
with all providers absent the Bun route showed four extra stdout lines and the
gate went red. Fix: emit the hint on STDERR (matching bash run.sh `>&2`), so it
is invisible to the stdout-only gate and aligned under 2>&1. Added a regression
test that captures stdout only (mirroring the gate) and asserts the Bun route
emits no per-provider Install line on stdout. Verified parity under BOTH capture
modes (stdout-only and 2>&1).

## [7.63.0] - 2026-06-17

### PRD-reuse on rerun + Docker UX (features) plus wave-4 crash/data fixes

Two coherent batches, each developed in parallel with non-vacuous regression tests
and each cleared by an independent 3-of-3 reviewer council. Full local gate green:
pytest 1181 passed, bun typecheck clean, bun 1064 pass (1 known non-hermetic flake
that passes in isolation), all bash syntax OK.

#### Features

- **PRD-reuse: `loki start` continues from the last PRD on rerun.** First run with a
  PRD/spec file persists it to `.loki/generated-prd.md` (source=user); first run with no
  file generates one from codebase analysis (source=generated, unchanged). A later run
  with NO file continues from the persisted PRD instead of re-analyzing. A later run WITH
  a file makes that the new PRD (brownfield: the app exists, a new spec applies). This is
  an intelligent default auto-decided from the file argument plus persisted state, not a
  new flag. Identical semantics on both the bash route (`autonomy/run.sh`) and the Bun
  route (`loki-ts/src/runner/prd_reuse.ts`). A user-provided PRD is always reused as-is
  and never triggers the generated-PRD update path; `--fresh-prd` / `LOKI_PRD_REGEN`
  re-runs analysis.
- **`loki docker start` opens the dashboard on a host port.** It now starts (or reuses)
  the host dashboard and auto-opens the browser, gated like local `loki start`
  (TTY, not background, `LOKI_NO_AUTO_OPEN` honored). The dashboard shows both local and
  docker runs (the host dashboard already aggregates both; the container stays
  dashboard-off to avoid a port collision).
- **`loki docker start` prunes old images after pulling latest.** After pulling
  `asklokesh/loki-mode:latest`, it removes only dangling/old `asklokesh/loki-mode` images
  that are not in use by a running container (never the just-pulled latest, never an
  in-use image, never a non-loki-mode image, never a blanket `docker image prune -a`).
  Default-on; opt out with `LOKI_DOCKER_PRUNE=0`. Honest output of what was reclaimed.
- **`loki stop` reaps the docker container.** Fixes the case where `loki docker start`
  ran a container but `loki stop` reported "No active session running" while the
  container kept running. The docker run is tracked in `.loki/docker/run.json`;
  `loki stop` (folder-scoped) stops and removes this project's loki-mode container,
  with a deterministic-name fallback if the state file is missing. `loki stop --all`
  reaps every loki-mode container on the machine.

#### Wave-4 crash and data-integrity fixes (read-only hunt on previously un-hunted live surfaces)

- **sandbox.sh:** two `((x++))` post-increments aborted `loki sandbox stop` and
  `loki sandbox cleanup` under `set -e` on the first iteration (leaving containers and
  worktrees behind); replaced with `x=$((x+1))`. The desktop env-file and readonly state
  copy that wrote secrets/state to predictable, never-deleted temp paths now use
  `mktemp` + restricted perms + lifecycle cleanup.
- **spec-interrogation.sh:** the unanchored `pg` driver token substring-matched words like
  "upgrade" in package.json, falsely blocking a clean spec until max iterations; driver
  detection now matches dependency names with boundaries. Reworded "no issues" negatives
  are skipped and non-`N.`/`- ` finding formats are parsed (with an unparsed-line count).
- **prd-checklist.sh:** a non-numeric or empty `LOKI_CHECKLIST_INTERVAL` crashed the
  sourced RARV loop (`set -u` unbound-variable in arithmetic); the guard now normalizes
  any invalid value to the default.
- **Bun council (`council.ts` / `voter_agents.ts`):** the reviewer subcall had no timeout,
  so a hung reviewer wedged the loop forever despite a "we never hang" comment; added a
  killable timeout (`LOKI_COUNCIL_TIMEOUT_MS`, default 10 min) with documented
  fall-through, and stderr is no longer left undrained. A corrupt `failed.json` is now
  treated as CANNOT_VALIDATE, not APPROVE.
- **Bun prompt builder (`build_prompt.ts`):** a non-string queue task id threw and
  discarded the entire prompt for an iteration (now coerced); the runner adapter passed
  PRD content where a path was contracted (now passes the path); the gate-failures read
  is capped at the first 8000 bytes on both routes (parity with bash `head -c 8000`).
- **migration_engine.py:** per-instance locks gave no cross-request safety (lost manifest
  updates under concurrent advance/start-phase); now an `fcntl` file lock per migration
  serializes the read-modify-write. Advancing an already-advanced phase returns 409 not
  500. Migration ids get a random suffix to avoid same-second collisions.

## [7.62.0] - 2026-06-17

### Parallel-worktree cleanup batch (9 isolated fixes, file-disjoint)

Nine fixes developed in parallel isolated git worktrees, each with a non-vacuous
regression test, merged conflict-free (zero file overlap). Full pytest gate: 1176
passed; all 6 standalone tests pass.

CI hardening:
- **Release gate now runs bun typecheck + test** (release.yml): publish-npm and
  publish-docker ship the loki-ts Bun dist, but the gate was python-only. A broken
  TS build or failing bun test can no longer reach npm/Docker.
- **bun-parity stops blanking doctor pass/fail/warning counts** (bun-parity.yml):
  the blocking gate normalized away the exact count-shift class that broke v7.58.0
  (doctor crash off-TTY). It now keeps the counts, matching the nightly parity-drift.

Reliability:
