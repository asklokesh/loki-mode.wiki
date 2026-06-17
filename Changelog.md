# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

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
  weighted score). All fixed; weighted-score order now preserved under budget.
- **emit.sh now writes events.jsonl** (events/emit.sh): events emitted via the
  shell helper landed only in the pending dir and were invisible to the
  dashboard (which reads .loki/events.jsonl). Now appends the flat-schema record
  the dashboard consumes.
- **get_logs lines param bounded** (dashboard/server.py): a negative/zero lines
  value inverted the tail contract; now Query(ge=1, le=10000) -> clean 422.

Each fix ships with a non-vacuous regression test. Full pytest gate: 1176 passed.

## [7.60.0] - 2026-06-17

### Security hardening: 5 HIGH findings from the adversarial sweep

- **Policy enforcement now fails CLOSED on a malformed policy file**
  (src/policies/check.js, engine.js): a corrupt .loki/policies.json previously
  caused check.js to return ALLOW with a misleading "No policies configured"
  reason, silently disabling all policy enforcement. A present-but-unparseable
  policy file now denies (exit 1). A genuinely absent policy file still allows.
- **Tenant lifecycle ops are global-admin-only** (dashboard/api_v2.py):
  create_tenant required only the control scope and skipped tenant enforcement,
  so a tenant-scoped (non-admin) token could create arbitrary tenants outside
  any isolation boundary. create/update/delete tenant now require global admin.
- **Authorization/Cookie headers are now redacted** (autonomy/lib/proof_redact.py):
  a negative lookahead + Bearer-only rule meant `Authorization: Basic ...`,
  lowercase auth headers, and `Cookie:`/`Set-Cookie:` leaked their credentials
  in proofs and crash reports. A header-line rule now redacts the value (scheme
  word preserved) without over-redacting normal lines.
- **Dockerfile.sandbox dead-image fixed** (Dockerfile.sandbox): the runtime
  stage never put the claude binary on PATH (loki start died "No AI provider CLI
  found"), the claude install was unvalidated, and loki-ts/data/ was missing
  (stale fallback pricing). All three fixed and verified with a real build +
  `claude --version` in-container.
- **cmd_magic python-literal injection closed** (autonomy/loki): magic
  generate/update interpolated raw --description/--tags/--name into a python -c
  body; now passed via environment variables (the established LOKI_MEM_QUERY
  pattern) plus --name validation. cmd_memory export filename hardened too.

Each fix ships with a non-vacuous regression test. Full pytest gate: 1172 passed.

## [7.59.2] - 2026-06-17

### Fix: release gate broken by test-isolation pollution (v7.59.0/.1 stranded)

- tests/dashboard/test_control_app_auth.py (added in v7.59.0) called
  importlib.reload(dashboard.auth), which rebinds auth.get_current_token to a
  new function object. FastAPI dependency_overrides are keyed by callable
  identity, so after the reload all 20 tenant-isolation tests overrode a stale
  callable and hit real auth (401) instead of the tenant check (403), failing
  the full-suite Release gate (v7.59.0 and v7.59.1 tags stranded; npm stuck at
  7.58.1). Fixed by running the enterprise-auth assertions in subprocesses so
  the parent interpreter never reloads dashboard modules. Full pytest tree now
  1167 passed, 0 failed (verified locally, the exact release-gate command).

## [7.59.1] - 2026-06-17

### Fix: v7.59.0 release gate broke on numpy-less CI env

- tests/test_embeddings_edge_cases.py hard-imported numpy, which the Release
  gate's Python env does not install, so pytest collection errored and failed
  the whole release (v7.59.0 published to npm at 7.58.1, the Release workflow
  went red). Guarded the import with a clean pytest skip when numpy is absent,
  matching the optional-dep treatment of the embeddings module itself.

## [7.59.0] - 2026-06-17

