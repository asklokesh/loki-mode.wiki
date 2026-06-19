# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.78.0] - 2026-06-19

### Dead-code removal + ALLOWED_PATHS honesty

Cleanup release. No behavior change for any live path.

- Removed 18 orphan bash functions from autonomy/run.sh (~946 lines), each proven
  to have zero callers across the whole repo including dynamic dispatch
  (eval / `type fn && fn` from autonomy/loki / traps / export -f / hook patterns)
  and the bash<->Bun parity mirrors. Removed: the unused notify_task_* /
  notify_phase_complete / notify_all_complete wrappers (the live helpers are
  notify_intervention_needed / notify_rate_limit), spawn_feature_stream,
  load_learnings_context, set_phase, save_learning, get_gate_failure_count,
  generate_dashboard (the largest dead block, ~431 lines; the CLI uses
  cmd_dashboard / server.py), list_checkpoints + rollback_to_checkpoint (the live
  path is the cmd_rollback CLI), get_phase_names, get_complexity_phases,
  enrich_from_knowledge_graph, store_to_knowledge_graph, and run_adversarial_testing.
  Functions that LOOK orphan but are reachable (export_tasks_to_github via the
  loki dispatch, check_command_allowed for external sandbox/hook callers) were
  kept.
- ALLOWED_PATHS honesty: LOKI_ALLOWED_PATHS was documented as a path-restriction
  security control but the value was read from config and never enforced by any
  runtime check. The docs/comments now state plainly that it is reserved and NOT
  enforced (agent writes are constrained by the OS user + container sandbox, not
  by this var), so no one relies on a control that does not exist. Wiring real
  enforcement is deferred to a dedicated, tested feature. (The sibling
  check_command_allowed / BLOCKED_COMMANDS helper is defined but, like
  ALLOWED_PATHS, is not invoked by the live run.sh loop today; it is retained for
  external callers such as sandbox.sh / hooks. Both are unchanged here.)
- Reconciled stale references to the removed functions in loki-ts comments
  (quality_gates.ts, checkpoint.ts), two bash tests, and NOTIFY_INTEGRATION.md.

local-ci 85/0. Full bash + memory + dashboard + loki-ts test sweep green.

## [7.77.0] - 2026-06-19

### WAVE13-TAIL hardening: council timeout, /lab auth, memory + durability

Final wave-13 bug-fix batch. Council 3/3.

- Council dispatch timeout (HIGH regression): the Phase C completion-council
  dispatch (autonomy/lib/voter-agents.sh) invoked `claude --agents` with no
  timeout, so a hung dispatch stalled the entire run indefinitely. It is now
  wrapped in `timeout ${LOKI_COUNCIL_REVIEW_TIMEOUT:-600}` (parity with the
  heuristic path); a timeout (exit 124) or any non-zero exit falls back to the
  heuristic council and can never become a false COMPLETE.
- Dashboard /lab auth (HIGH, enterprise-auth mode): the Purple Lab sub-app
  mounted at /lab bypassed the dashboard's auth because Starlette does not
  propagate a parent app's auth to a mounted sub-app, leaving file write/delete
  and process-spawn routes reachable unauthenticated when LOKI_ENTERPRISE_AUTH
  was on. A mount-boundary ASGI guard now enforces the same scoped token as the
  dashboard for all /lab/* requests; with auth off it is a pass-through (local
  dashboards unchanged). Read endpoints that were missing require_scope("read")
  (and /api/logs) are now consistent with their gated siblings.
- Memory: bounded the keyword-search episodic scan (was unbounded); removed the
  consolidation lock-file unlink that reintroduced a flock+unlink inode race
  (two consolidations could run concurrently); load_episode now sanitizes the
  episode id symmetrically with save_episode; store_episode validates the date
  string.
- Bun runtime durability: atomic writers now fsync the temp file before rename
  and fsync the parent directory after, so tmp+rename gives durability not just
  ordering. Subprocess stdout reads are capped at 16 MB.

local-ci 85/0. Memory 28 + 9 tests, loki-ts 1098 tests, council quorum 7/7 all
green; dashboard auth behavior verified (off = pass-through, on = 401/403/200).

## [7.76.0] - 2026-06-19

### Memory data-integrity fixes + dashboard UX

Two HIGH memory data-integrity fixes and three dashboard usability improvements.
Council 3/3. Memory: 28 + 9 existing tests pass plus adversarial concurrency
probes (200-800 threads, zero lost updates).

Memory:
- Lost-update fix in pattern usage counting: increment_pattern_usage now performs
  the entire read-mutate-write inside one exclusive file lock (new
  storage.increment_pattern_usage, mirroring the boost path). The old path read
  under a shared lock released immediately, mutated a detached object, then wrote
  it back wholesale, dropping concurrent increments. The lock is reentrant, so the
  inner atomic write does not deadlock.
- Ingest idempotency: episode ids are now derived deterministically from the stable
  session/task key (ep-<sha1[:12]>) with an existence check, so re-ingesting the
  same session no longer double-counts episodes / cost / tokens. Keyless ingests
  keep a random id (no false aliasing).
- Cross-project pattern JSONL append is now done under an exclusive flock with
  flush + fsync (buffer-all-rows-first), so concurrent writers cannot interleave or
  tear lines; the reader logs dropped corrupt lines instead of silently skipping.

Dashboard:
- Overview tasks list: pagination + compact-by-default cards + status/priority
  filtering, replacing the unbounded infinite scroll.
- App Runner: the embedded app preview uses the full available width, and when the
  running app exposes more than one service (UI plus API) the preview shows
  per-service tabs. The tab bar is latent for single-service apps. The iframe src
  is restricted to http/https and all labels/URLs are escaped.
- Sidebar: running apps are surfaced in a dedicated, emphasized group (dropdown +
  live count + tidy stop list), visually separated from inactive/known projects,
  replacing the clumsy flat pill stack. Focus/stop/poll behavior is unchanged.

## [7.75.0] - 2026-06-19

### Enterprise container deployment: pod-loss-safe run-to-completion

Loki Mode now deploys as a pod-loss-safe run-to-completion build in Kubernetes
(and the same model maps to ECS run-task and docker-run + systemd). A single build
is a k8s Job, not a long-lived Deployment, leaning on the platform's native
restart primitives instead of a custom retry loop. The architecture was decided by
a 3-reviewer council against the real code after the first proposal was rejected for
overclaiming resilience the code did not have. All new runtime behavior is OPT-IN
via `LOKI_DURABLE_STATE=1` (set automatically by the Helm chart). Local and CI runs
are byte-for-byte unaffected (verified by the council and the test suite).

- Durable-state substrate: all per-build state (`.loki/` checkpoints, state, queue,
  signals, logs, the agent feature branch, and the `refs/loki/cp/*` checkpoint refs
  in the checkout's `.git`) lives under the working directory, so mounting ONE
  durable volume at the container workdir makes a build survive pod loss with no
  path refactor. A startup assertion (`LOKI_DURABLE_STATE=1` only) fails fast with
  exit 20 if the mount is missing or read-only, instead of silently losing state on
  the first crash. The machine-global registry stays off the volume; `/tmp` scratch
  stays ephemeral.
- Crash-resume: in durable mode, a build whose pod was killed mid-run (status
  `running`) with a valid run-start-SHA baseline on the volume RESUMES from its last
  iteration on Job restart, instead of restarting from scratch. The agent branch,
  checkpoint refs, queue, and checklist all survive on the volume and the next
  iteration continues from them. Resume re-enters the RARV verification loop: a crash
  never inherits a gate PASS, and a completed-then-rerun is still a new run. Outside
  durable mode, the original safe reset behavior is unchanged.
- Platform exit-code contract: in durable mode the process exit code is `0` for a
  completed / human-stopped run, `20` for a deterministic terminal failure (failed
  gate, max iterations) so the Job's podFailurePolicy fails it immediately without
  burning retries, and a retryable nonzero for a crash so the Job retries and
  resumes. (Local/CI exit codes are unchanged.)
- Idempotent PR: the auto-PR and delegate-PR paths now check for an existing open PR
  for the head branch before creating one, so a platform retry never opens a
  duplicate PR. (Applies to the opt-in `LOKI_AUTO_PR=1` / `LOKI_DELEGATE_PR=1`
  paths; the default advisory-only path is unchanged.)
- Helm chart (`deploy/helm/autonomi`): the RARV worker is now a `batch/v1` Job
  (restartPolicy Never + backoffLimit + activeDeadlineSeconds + podFailurePolicy:
