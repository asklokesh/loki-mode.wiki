# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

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
- **App Runner non-compose watchdog runs a health check** (app-runner.sh): a
  hung-but-alive HTTP app (passes kill -0, no longer serving) is now detected and
  restarted; the HTTP-fail path writes ok:false instead of a misleading ok:true.
- **Benchmark harness: atomic results write + resume + dead-flag removal**
  (run-benchmarks.sh): intermediate results now write via temp+os.replace (a crash
  mid-write no longer corrupts the file), a new --resume <dir> skips already-solved
  instances (no redundant paid calls), and the misleading unused --parallel flag is
  removed.
- **Checkpoint prune sorts by basename** (run.sh): the index rebuild sorted full
  metadata paths with -t- -k3, so a hyphen in the cwd path (the repo is literally
  loki-mode) shifted the epoch field and corrupted rollback ordering. Now sorts on
  the checkpoint dir basename.

Memory:
- **Valid ISO timestamps + Layer-2 budget gating** (cross_project.py,
  knowledge_graph.py, layers/loader.py): dropped the double-Z suffix that produced
  invalid +00:00Z timestamps (broke fromisoformat), and gated Layer-2 timeline
  loading on the remaining token budget so an oversized timeline no longer overspends
  max_tokens.
- **Index/timeline layer dead cache removed + non-mutating relevance boost**
  (layers/index_layer.py, timeline_layer.py): removed a _cache field that was written
  but never read (3 disk reads per query; a real cache would serve stale data across
  the separate writer/reader processes), and the keyword match boost now lives on a
  transient match_score so a topic's returned relevance_score reflects its stored
  value.

Audit + docs:
- **verifyManifestLink detects trailing-truncation** (src/audit/crosslink.js): a
  truncated audit chain (dropping the manifest-link anchor) re-linked cleanly and read
  as valid; it now cross-checks the witness file's agentEntries high-water mark and
  flags truncation.
- **Template complexity buckets + stack row corrected** (templates/README.md): the
  simple-todo-app stack was wrong (listed React/Express/SQLite; it is vanilla
  JS/localStorage), and the Simple/Standard/Complex gallery now matches how
  detect_complexity actually classifies each template by section count.

## [7.61.0] - 2026-06-17

### Verification-gate honesty + correctness (6 MEDIUM findings)

Lead theme: gates that silently pass when they should fail (the on-brand-critical class).
- **Coverage gate fails loudly on parse drift** (.github/workflows/coverage.yml):
  an unparseable coverage line printed a warning and exit 0, silently disabling
  the 70% threshold. Now exit 1 (::error::).
- **License audit checks the PINNED version, not @latest** (scripts/license-audit.sh):
  the audit queried the bare (latest) package license and used the pinned range
  only as a fallback, so it could pass a non-permissive version that actually
  ships. The pinned/resolved range is now queried first.
- **Benchmark patch-validation is no longer a no-op** (benchmarks/run-benchmarks.sh):
  `has_changes = "+" in patch or "-" in patch` was always true (every diff has
  +++/--- headers), so the empty-patch QA gate could never fire. Now counts real
  change lines only.
- **Memory retrieval correctness** (memory/retrieval.py, token_economics.py):
  detect_task_type crashed on a present-but-None goal/action/phase; skills step
  joins crashed on null/non-str steps; and a token budget threw away task-aware
  ranking (optimize_context re-ranked on raw score, ignoring the computed
