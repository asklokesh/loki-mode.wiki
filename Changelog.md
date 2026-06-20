# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.83.0] - 2026-06-20

### UX: less friction, more wow

Six experience improvements that cut the number of commands and flags you need to
learn, make output worth screenshotting, and tell you the next step everywhere.
All additive and opt-out; default behavior is unchanged.

- One-command forward motion: `loki next` reads the build's own state and runs the
  right next step (resume / ship / why), confirm-then-run on a TTY, print-only
  with --dry-run or off a TTY. `loki ship` finishes a build in one command:
  optional preview, the same diff quality gates as review, and the exact
  branch-aware PR command on a clean result (print-only; never pushes).
- Zero-config `loki start`: when run with no spec it auto-discovers an on-disk
  spec (prd.md, a single top-level *.md/*.yaml), shows a resume hint if a previous
  build here was interrupted (naming the last checkpoint), and prints a one-line
  pre-flight summary. All opt-out; nothing changes when a spec is given or none
  is found.
- Visible delight: an inline completion card after a build, a "Building:" headline
  on start, app-live / last-run lines in status, and a polished COMPLETION.txt
  receipt. Display-only and TTY-gated (byte-identical off-TTY and under --json).
- Actionable guidance: the PRD-not-found messages are now unified and tell you
  exactly what to do; the instance-running path explains recovery; tab completion
  is spec-aware.
- Discoverability + first-run wow: `loki doctor` ends with a copy-paste next step,
  a one-command completions install, quickstart surfaced on the landing/welcome
  screen, and a drift-proof completion-coverage check so the command list cannot
  silently fall out of sync again.

Full suite green (1422 pytest + bun + shell suites); completion-coverage drift
check passing.

## [7.82.0] - 2026-06-20

### Hardening sweep: 36 verified bug fixes, real-cluster-proven deployment, UX polish

A large correctness + trust release. Every bug below was found by an adversarial
hunt and independently confirmed by a second reviewer before any fix (about half
the raw findings were refuted and dropped, so what shipped is real). Two of the
deployment fixes were caught only by running the published image on a real
Kubernetes cluster. Council 3/3 after a round that caught (and this release
corrects) an auth-hardening over-reach.

Trust and security
- Override council (Bun route): the stub judge now fails CLOSED. Self-authored
  counter-evidence can no longer lift a Critical/High code-review BLOCK; only a
  real adjudicator the agent does not control may. This matches the bash route
  and closes a cross-route trust inconsistency.
- Completion council: the devil's-advocate check no longer always vetoes a
  unanimous COMPLETE (it read test logs from a path nothing writes). It now reads
  the structured test-results record; a real failing build is still vetoed.
- Dashboard auth: data-bearing GET endpoints (cost, council transcripts,
  escalations, app-runner logs, findings, learnings, ...) now require the read
  scope under enterprise auth, closing an unauthenticated-read bypass. Probes,
  A2A discovery, the auth-bootstrap endpoint, and /metrics stay public (so k8s
  health checks and Prometheus scraping keep working).
- Audit log: the tamper-evident hash chain is now lock-protected against
  concurrent writes (it silently corrupted under concurrency before).

Deployment (found by running the real image on Kubernetes)
- The Docker image was missing redis-cli, boto3, and the lokistore package, so
  the reference queue-consumer's redis backend and the S3 object-store sync both
  failed at runtime despite the features being shipped. All three are now in the
  image (proven end-to-end against a real Redis and a real MinIO bucket).
- S3 object-store backend gained custom-endpoint support (LOKI_STORAGE_ENDPOINT /
  storage.endpoint), so MinIO/Ceph/R2 and other S3-compatible stores work, not
  just AWS.
- Helm HA: the chart no longer renders a multi-replica control plane onto one
  ReadWriteOnce audit volume (which hung pods with Multi-Attach and corrupted the
  single-writer audit chain). A render-time preflight fails loudly with guidance;
  values-ha/production default to a single audit writer. A ServiceMonitor
  template now actually ships for the documented observability.serviceMonitor knob.

Correctness (selected from the 36)
- loki why: added the missing "exited" status, aligned the completion-record
  vocabulary, and stopped surfacing a previous run's branch/PR as the current
  crashed run's.
- loki plan --json emits clean JSON (not ANSI) on error paths; --budget 0 is
  rejected (it used to pause before any work while status said "no limit");
  loki memory retrieve shows real source/score; preview/docker/deploy flag
  parsing no longer swallows the next flag as a value.
- The auto-resume wrapper no longer aborts on the first rate-limit retry; rate
  limit detection no longer false-positives on the agent's own generated output;
  config-file YAML fallback no longer collides same-named keys; event JSON
  escapes control characters; MCP mem_search collection filter returns results;
  memory retrieval no longer double-returns anti-patterns.

Experience
- Zero-config loki start: auto-discovers an on-disk spec, shows an interrupted-
  build resume hint, and prints a one-line pre-flight summary (all additive,
  opt-out, default behavior unchanged).
- Dashboard first-run launchpad and a shareable build summary.

Removed
- The experimental hierarchical (PageIndex-pattern) tree retrieval. A real-LLM
  benchmark measured it no better than keyword on the current corpus, so it is
  removed rather than shipped as dead weight. Default retrieval is unchanged.

About 14 new regression tests cover the above; full suite green (1422 pytest +
67 shell suites), helm lint clean across all worker modes.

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
