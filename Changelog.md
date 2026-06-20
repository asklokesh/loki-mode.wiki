# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.85.0] - 2026-06-20

### Evidence Receipt: verify it yourself, Loki never lies about done

Loki already generated a proof-of-run at the end of every build. This release
hardens it into a non-forgeable Evidence Receipt: the deterministic facts are
separated from AI judgments, gaps are surfaced honestly, and you can re-verify
the receipt against your repo yourself.

- Facts vs assessments: the receipt now splits deterministic, re-derivable FACTS
  (git diff + sha, the build command and its exit code, the test command, exit
  code, and pass/fail counts, per-gate status) from AI ASSESSMENTS (council
  verdict, completion claim), which are clearly labeled as judgment, not proof.
- Honest headline: a receipt reads VERIFIED only when tests actually ran and
  passed, the build succeeded, and there is a real diff with no gaps. If tests
  did not run or a gate was skipped, it reads VERIFIED WITH GAPS or NOT VERIFIED
  and lists every gap with a reason. A "tests not run" state can never render as
  green.
- Verify it yourself: `loki proof verify <id>` re-hashes the receipt (tamper
  check) and re-derives the diff from the recorded base commit against the
  current branch (drift check); exit 0 means clean, exit 1 means tampered or
  drifted. The shareable receipt page prints the exact command and the base
  commit so a skeptic can re-run it. `loki receipt` is a friendly alias.
- Real test provenance: the test runner now records the command it ran, its exit
  code, and pass/fail counts (unknown is recorded as unknown, never as zero), so
  the receipt rests on real execution rather than a self-reported flag.

Both routes share one generator (no drift). About 24 new tests lock the honesty
guarantees, including that an untampered receipt verifies clean and a post-build
commit is detected as drift.

## [7.84.0] - 2026-06-20

### Enterprise-grade dashboard overhaul

A ground-up restructure + polish of the dashboard so it looks and feels like a
tool teams already trust. The previous layout had two redundant project dropdowns,
several blank views (Quality, Analytics, Trust, Wiki), an over-long unpruned
project list, a leftover developer API-URL control, and a task board that lost its
column headers on scroll. All fixed, plus a full information-architecture pass.

- Navigation restructured: the 16 flat items are grouped into clear sections
  (Build, Quality & Trust, Insights, Ops, Wiki) with a redesigned top bar. Every
  deep link / section id is preserved.
- One project switcher: the two stacked dropdowns are collapsed into a single
  switcher; the project list is now pruned (dead paths removed) so it stays short
  and relevant instead of accumulating every directory ever opened.
- No more blank views: Quality, Analytics, Trust, and Wiki now render polished,
  branded empty states with a clear next action (Run quality scan, Start a build,
  generate the wiki) instead of an empty panel. Quality shows all eight gates.
- Task board keeps its column headers pinned while cards scroll, and the sidebar
  scrolls cleanly without cutting off.
- The leftover developer API-URL input is no longer in the always-visible footer
  (moved behind a settings affordance); theme + settings live in a tidy footer.
- Consistent enterprise design pass (spacing, density, cards, light + dark) using
  the shared design tokens.

Verified with a Playwright screenshot pass across every view in light and dark.
A standalone, offline-browseable build ships in artifacts/dashboard-preview/.

## [7.83.1] - 2026-06-20

### Fix: loki ship now reviews the work being shipped

A post-release adversarial hunt found that `loki ship` (new in v7.83.0) ran its
quality gate on the uncommitted diff, but a Loki build auto-commits the session's
work to the loki/session-* branch -- so by ship time the working tree is clean,
the review saw an empty diff, and ship reported "clean" and advised a PR without
gating the actual branch work. ship was always print-only (it never pushed), so
nothing unsafe shipped, but the gate it advertises was a no-op exactly when it
mattered. Fix: on a clean loki/* branch with no explicit scope, ship now reviews
the branch-vs-base range (resolved from base-branch.txt), so the shippable work
is gated. Explicit scope flags are still respected; ship stays print-only.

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
