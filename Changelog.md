# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.80.1] - 2026-06-19

### Post-release hardening (UX + test integrity)

- loki bench now degrades honestly on a packaged install. The benchmark harness
  (~8MB, mostly historical result dumps) is intentionally not shipped in the npm
  package; cmd_bench previously emitted a bare "harness not found" that read like
  a broken install. It now explains it is a development/research feature and
  points to running it from a source checkout (rc 0, not a failure).
- Test integrity: the state-baseline-lifecycle test harness extracted load_state
  but not its _loki_state_file dependency (added with the v7.79.0 multi-build
  state isolation), so the harness silently skipped the load/reset block and went
  red in CI while the runtime was correct. The harness now extracts both
  functions. No runtime behavior change (verified: load_state resets
  ITERATION_COUNT to 0 on a terminal status exactly as before).
- CI parity: local-ci cherry-picked individual shell suites instead of mirroring
  the CI "Shell tests" job (tests/run-all-tests.sh), so the harness break above
  passed the local gate and only failed post-push. local-ci now mirrors the
  state-baseline, loki-why, and bench suites so this class is caught pre-push.

## [7.80.0] - 2026-06-19

### Fleet + retrieval + scale: the second enterprise foundation release

Builds on v7.79.0. Everything new is opt-in; local-first and default behavior are
unchanged. Council 3/3 after an adversarial bug-hunt that caught and closed real
defects (a Helm autoscaler collision and a latent recursion DoS) before ship.

Features
- Fleet observability: a cross-project view of every run (status, cost,
  iteration, duration) at GET /api/fleet/runs + /summary + /runs/{id}, with a
  control-scoped cancel and a new dashboard "Fleet" panel. Built by REUSING the
  existing project registry and per-project .loki state (no new database, no k8s
  operator). Honest scope: v1 polls the shared metadata store; a Job-watching
  controller/CRD and cross-project retry are future work (cancel only today).
- Hierarchical, structure-aware retrieval (the PageIndex pattern, native and
  optional): a table-of-contents tree over the code index and large specs plus an
  LLM-reasoning tree search, as an opt-in retrieval mode (LOKI_RETRIEVAL_MODE=tree)
  alongside the existing keyword and vector paths. OFF by default (default
  retrieval is byte-unchanged and the tree modules are not even imported on the
  default path), no new heavy dependencies, no external service, tree cache via
  the local store. Honest benchmark: on a no-LLM micro-benchmark recall is
  COMPARABLE to keyword (no improvement claimed); the structure-aware value is
  LLM-guided descent on large trees.
- Helm scale modes (opt-in): a long-running queue-consumer Deployment with an
  optional KEDA ScaledObject (worker.mode=deployment), and a scale-to-zero,
  event-driven KEDA ScaledJob (worker.mode=serverless), alongside the default
  run-to-completion Job. Each mode's tradeoffs are documented honestly (the scale
  modes need a queue + KEDA installed + a consumer command; they are not turnkey).
  A render-time guard fails loudly on an unknown worker.mode or on enabling both
  a plain HPA and KEDA (which would thrash replicas).
- Helm init-container repo clone (opt-in, workspace.initClone.enabled): seeds the
  /workspace volume with a repo checkout and spec before the worker runs, closing
  the empty-volume gap on a fresh install. The token is read from a Secret at
  runtime, never inlined into the manifest.
- loki why: an actionable failure/outcome diagnosis that reads the already-captured
  run state, completion record, and handoff to explain what happened and what to
  do next (--json for the raw record). Read-only; never fabricates.
- Enterprise identity roadmap (docs/ENTERPRISE-IDENTITY-ROADMAP.md): an honest
  current-vs-roadmap scoping of SSO/SAML, SCIM, tenant RBAC, and SOC2, with every
  shipped claim cited to a real auth function. These remain roadmap, not shipped.

Fixes
- Packaging: the lokistore/ package (a runtime dependency of the opt-in
  object-store sync) is now included in the npm files list (it was omitted in
  v7.79.0, so enabling a cloud backend on an npm install would have failed to
  import).
- Helm: the worker image tag now follows Chart.appVersion (single source of
  truth) instead of a literal that had drifted to a stale version.
- Hardening from the bug-hunt: tree builders cap nesting depth and the tree-cache
  deserializer rejects a pathologically deep forged cache (no recursion DoS); the
  manifest fingerprint uses a collision-free encoding; the fleet cancel verifies a
  pid still belongs to the project before signaling it (never kills a stale-reused
  pid) and the Cancel button confirms first.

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
