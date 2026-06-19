# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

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
  exit 20 -> FailJob, pod eviction -> Ignore) with one durable volume at the
  workdir and `LOKI_DURABLE_STATE=1` set. The broken liveness probe (`pgrep -f loki`
  matched a hung process) and the phantom readiness probe (a file nothing created)
  are removed. Decorative, never-read `LOKI_CHECKPOINT_DIR` / `LOKI_AUDIT_LOG_PATH`
  env are removed. `worker.spec` selects what the Job builds (repo at the mounted
  workdir, a PRD path, or a GitHub issue ref). The control plane stays a Deployment;
  its audit mount now points at the path `dashboard/audit.py` actually writes. HPA /
  worker Service / worker PDB render only under an opt-in `worker.mode: deployment`
  (a reserved queue-consumer stub, off by default). Chart appVersion and image tag
  bumped to current. Requires Kubernetes 1.31+ for the podFailurePolicy exit-code
  contract.

Honest scope (NOT claimed): the worker audit is plain JSONL on the durable volume
(survives pod loss); it is not tamper-evident and not shipped to a SIEM (the
hash-chained audit is the control-plane chain; full SIEM ingestion is roadmap). The
`/workspace` volume is empty on a fresh install (the chart does not clone the repo
or place the PRD; the operator pre-seeds it or passes an issue ref). A Job's
template is immutable, so changing image/spec/resources means a new release, not an
in-place upgrade. One build per release (one Job + one RWO volume); concurrent
builds need separate releases. SSO/SAML, SCIM, app-level RBAC, and SOC2 remain
roadmap, not present. The object-store checkpoint sync, the queue-consumer and
serverless fleet modes, and the unified `--config` file loader are deferred to
later releases.

## [7.74.0] - 2026-06-18

### Trust-gate hardening (completion + override + registry)

A deep-hunt wave found and fixed trust-surface defects on the live `loki start` path.

- Override council fail-closed: the agent-authored counter-evidence override (the
  stub route reached by `loki start`) previously lifted a real Critical/High
  code_review BLOCK when the gated agent supplied a trusted proofType plus any
  artifact string. Because the gated agent authors the counter-evidence file
  itself, this was self-certification: a trust gate the gated party can bypass is
  not a gate. The stub route now lifts NOTHING. A code_review BLOCK is cleared only
  by the operator (review and fix, or the human-escape path), or by the real
  multi-judge override council (an adjudicator the agent does not control), which
  is unchanged. Escalation and docs re-framed to stop promising that self-supplied
  counter-evidence lifts a block.
- Completion-council quorum fix: the live multi-agent vote computed its quorum
  denominator from the number of findings the model returned, not the expected
  council size, so a degraded response with a single APPROVE could declare a run
  COMPLETE and silently skip the anti-sycophancy devil's-advocate. The quorum is
  now computed against the expected council size with an exact-quorum assertion;
  a partial or malformed response fails closed (never COMPLETE).
- Project registry corruption fix: `loki projects add|remove|sync` now go through
  the locked, atomic registry API (matching the v7.45.1 hardening) instead of an
  unlocked truncating write that could lose updates or expose a partial file to a
  concurrent reader.
- Smaller fixes in the CLI: honest errors instead of silent set -e aborts when a
  value flag is the last argument (`loki docker --image`, `loki watch --interval`
  / `--debounce`), and `loki context add` no longer crashes on filenames with an
  apostrophe.

## [7.73.0] - 2026-06-18

### Feature-branch by default + advisory PR (enterprise-ready git flow)

`loki start` now works out of a feature branch by default. It branches off the
branch you ran it from (no longer hardcoded to main), commits the work at session
end, and PRINTS the exact `git push` + `gh pr create` commands for YOU to open the
pull request. This is the enterprise path: for teams whose existing CI/CD pipeline
deploys on push/merge, "git commit + open a PR" IS the deploy, and Loki now leaves
you on a committed branch ready to PR.

