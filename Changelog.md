# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.79.0] - 2026-06-19

### Enterprise + local foundation: one config knob, pluggable storage, hardened webhooks, real auth gating

The first of two enterprise-hardening releases. Everything here is local-first by
default (zero new dependencies, behavior byte-identical when you set nothing);
enterprise backends and controls are strictly opt-in. Council 3/3 after a
two-round adversarial review that caught and closed real defects before ship.

Features
- Unified config file (#691): `loki start --config <file>` (aliases `--vars`,
  `--env-file`) loads one `.env` / YAML / JSON file, so Docker / compose / k8s /
  Vault operators inject a single mounted file instead of a wall of `LOKI_*` env
  vars. Locked precedence: CLI flags > `--config` > ambient env > auto
  `.loki/config.yaml` > settings.json > defaults. Secrets are referenced via
  `${VAR}` (resolved by bash indirect expansion, never eval), never inlined; a
  literal secret value warns on load and fails `loki config validate`. New
  `loki config example|schema|validate`, all generated from one canonical key map
  (the three config-mapping tables that used to drift are now one).
- Pluggable storage adapter (`lokistore/`): one local-first interface every
  durability feature binds to. Default is the same `.loki/` files you already
  use (zero new deps; importing it loads no cloud SDK). Opt in to `s3` / `gcs` /
  `azure-blob` (lazy-imported only when selected) via `storage.backend`.
- Object-store checkpoint sync (opt-in): with a non-local `storage.backend`, a
  build's checkpoints sync off-cluster and a pod rescheduled onto a fresh node
  hydrates and resumes. The Helm worker sets a stable `LOKI_RUN_ID` so keys match
  across pod restarts.
- Multi-build state isolation: per-build state is namespaced by `LOKI_SESSION_ID`,
  so two builds in one pod no longer clobber each other (legacy single-build path
  unchanged when unset).
- Post-release smoke CI: a new workflow installs and runs the PUBLISHED npm /
  Docker / Homebrew / SDK artifacts after each release and fails loud, replacing
  the previous manual post-release check.

Security and hardening
- Webhook trigger server rewrite: refuses to run (or accepts) any webhook when no
  HMAC secret is configured (was accept-all), constant-time signature compare,
  threaded with a bounded worker queue (no listener blocking, load-shed on
  storm), dispatches `loki start` (not the deprecated `loki run`), reaps children
  (no zombies), dedups redelivered webhooks, and rejects a malformed
  `owner/repo` so a webhook payload can never inject a CLI flag into the build.
- Two unauthenticated WebSocket paths closed: the `/lab` sub-app and the native
  `/ws/collab` endpoint were reachable without auth when enterprise auth was on
  (the collab path could mutate shared state); both now require a valid scoped
  token (close 1008 otherwise) and are pass-through when auth is off.
- Config-value validator fixed: `validate_yaml_value` used a regex bracket class
  that matched nothing and silently accepted shell metacharacters; it now
  rejects `$(...)`, backticks, pipes, etc.
- LokiStore path-traversal read closed: a leaf symlink inside the store base that
  pointed outside it was followed on read; reads now realpath-check the full
  target.
- Dashboard RBAC consistency: seven `/api/memory/*` reads and the `/api/collab/*`
  routes that were missing scope checks now match their gated siblings.

Honest scope (NOT overclaimed)
- `LOKI_ALLOWED_PATHS` is PARTIAL enforcement: it restricts the sandbox custom
  `--mount` host path and an operator-supplied sandbox command. It does NOT
  restrict provider-driven agent file writes (those go through the provider CLI,
  not run.sh; the container is their containment). Docs say exactly this.
- Object-store sync covers the `.loki` checkpoint state; the git `refs/loki/cp/*`
  worktree snapshots are not synced. SSO/SAML, SCIM, app-level/tenant RBAC, and
  SOC2 remain roadmap, not shipped.

Every claim above maps to enforced, tested behavior: full local test suite green
(1376 pytest + the new bash suites), local-ci 85/0, bash/Bun parity intact.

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
