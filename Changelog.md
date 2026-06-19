# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.81.1] - 2026-06-19

### Fix: CI Shell-tests green (V2 python test runner-contract)

- The v7.81.0 worktree-bundle python test was registered in tests/run-all-tests.sh
  as `run_test "..." "python3 <file>"`, but that runner invokes the entry via
  `bash "$file"` (it expects a single bash-executable file, not a command string),
  so it ran `bash "python3 <file>"` -> "No such file or directory" and the CI
  "Shell tests" job failed. local-ci passed because its run_check runs the entry
  as a shell command string (different contract), masking the bug.
- Fixed with a bash wrapper (tests/run-checkpoint-worktree-bundle-tests.sh) that
  exec's the python test, registered uniformly in both gates -- matching the
  existing python-test wrapper pattern. No product code changed; the test itself
  always passed (10/10). Full run-all-tests.sh now green (61 suites).

## [7.81.0] - 2026-06-19

### Gap-closure: honest-gaps and known issues from the two-release arc, closed

Every item is opt-in; local-first and default behavior are unchanged. Council 3/3
after an adversarial bug-hunt that found (and this release fixes) a queue-item flag
injection and a retry double-launch race.

- Object-store checkpoint sync now also syncs the git refs/loki/cp/* worktree
  snapshots (opt-in, storage.backend != local). Previously only the .loki
  checkpoint metadata transferred, so a fresh-node resume could not restore the
  working tree. Each snapshot is exported as a git bundle and re-fetched + the ref
  re-created on hydrate. Best-effort; gated on git; snapshots capture tracked
  changes only (same limit as the local checkpoint).
- ALLOWED_PATHS is now genuinely enforced for the sandboxed write path: with
  LOKI_ALLOWED_PATHS set and sandbox mode on, the worker refuses (fail-closed) to
  mount the workspace writable if it is outside the allowlist, instead of always
  mounting it. The non-sandbox host path remains unmediated and is documented as
  such (no overclaim).
- Fleet view gains retry: POST /api/fleet/runs/{id}/retry re-launches a finished
  build from its own project directory against a recovered in-tree spec (control
  scope; honest 409 when no spec is recoverable or a build is already running). A
  check-and-claim under the registry lock prevents two concurrent retries from
  double-launching.
- Helm deployment and serverless modes are now usable, not just documented: the
  image ships a reference redis/file queue-consumer (autonomy/queue-consumer.sh),
  wired as the default queue.command, in loop mode for the Deployment and one-shot
  mode for the serverless ScaledJob. Other queue backends remain bring-your-own.
- loki bench degrades honestly on a packaged install (carried from 7.80.1).

Security and hardening (from the bug-hunt)
- Queue-item flag injection closed: a work item that is a single loki flag (e.g.
  "--ship") was parsed by `loki start` as a flag and could change build mode. The
  consumer now rejects a leading-dash spec as malformed, and `loki start` gained a
  `--` end-of-options handler so an untrusted spec can never be read as a flag.
- Retry double-launch race (TOCTOU) closed via the lock-held check-and-claim above.
- Checkpoint-bundle ref-injection guard (_safe_cp_id) rejects git-special ref
  forms from a crafted object-store key, applied symmetrically on sync and hydrate.

Honesty
- The hierarchical (PageIndex-pattern) tree retrieval was benchmarked against a
  real LLM: guided descent measured WORSE than plain keyword on the current tree
  shape (recall 2/6 vs 6/6) at higher cost. No improvement is claimed; the mode
  stays opt-in and experimental. The benchmark records the result and the root
  cause (intermediate tree nodes do not advertise descendant symbol names).
- README enterprise-auth wording corrected from "OIDC/SSO" to "OIDC bearer-token
  validation (the foundation for SSO; browser SAML login is roadmap)", matching
  docs/ENTERPRISE-IDENTITY-ROADMAP.md. SSO/SAML/SCIM/SOC2 remain roadmap.

local-ci green; full test suite (1408 pytest + bash suites) green; helm lint clean
across all worker modes.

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
