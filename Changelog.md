# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.11.0] - 2026-05-30

### Added
- Cost + observability dashboard (R3 of the competitive arc): transparent,
  anti-surprise cost visibility, counter-positioned against the market's #1
  churn driver (surprise AI bills). All built by ENHANCING the existing cost
  surfaces in place, not duplicating them.
- `loki cost` CLI (`--json`, `--last N`): current-run spend, per-model routing,
  per-run history, and budget status, reading the shared
  `autonomy/lib/efficiency_cost.py` (single source of truth; "not recorded"
  rather than a fabricated $0.00 when no cost data exists).
- New `/api/cost/timeline` endpoint: intra-run per-iteration cumulative spend +
  per-run history with project totals + read-time budget status, additive to the
  existing `/api/cost`.
- A self-contained `/cost` dashboard panel: budget gauge with an 80% warn line,
  model-routing-by-spend, per-run table, inline cumulative chart.
- Pre-cap budget WARNING at 80% (previously only a hard stop at 100%), added to
  the existing `check_budget_limit` (bash) and `checkBudgetLimit` (Bun) without
  changing the hard-cap behavior, so an autonomous run flags a budget approach
  before it stops.
- Proactive budget alerting: the budget status now broadcasts over the existing
  dashboard WebSocket loop and shows a persistent banner (amber at 80%, red at
  100%) on every dashboard page, with a poll fallback for late-joining clients,
  so a user not watching the terminal still sees the warning before the cap.

### Notes
- Council: 3-of-3 unanimous (round 2, after adding the proactive in-dashboard
  budget banner; round 1 flagged the warning was passive-pull-only).
- No duplication: every cost surface reuses the existing efficiency accounting;
  thresholds (80% / 100%) are consistent across the bash runner, Bun runner,
  dashboard, and CLI.
- NOT tested in this release: the budget banner rendered in every browser engine
  (verified self-contained + reproducible build + endpoint/broadcast tests).

## [7.10.1] - 2026-05-30

### Fixed
- benchmarks/bench/run.sh had a malformed shellcheck directive
  (`# shellcheck disable=SC2086 -- comment` on one line), which shellcheck
  itself cannot parse (SC1072/SC1073 error). The CI Shell-tests job runs
  shellcheck via tests/run-all-tests.sh and went red on v7.10.0 because of it
  (local-ci ran bash -n on the file but not the shellcheck linter, so it slipped
  through). Moved the explanation to its own comment line above a bare
  `# shellcheck disable=SC2086`. The file is now clean at both -S error and
  -S warning. No behavior change.

## [7.10.0] - 2026-05-30

### Added
- Head-to-head benchmark harness (R2 of the competitive arc): `loki bench`
  (run | vs | list | verify | report). A reproducible harness that runs a task
  on Loki and competitors and produces a results table, built so a third party
  can reproduce or refute the numbers. Core design principle (from research on
  why vendor benchmarks get dismissed): the harness is the product, not the
  number, and Loki NEVER grades itself.
- Held-out grading: success is decided ONLY by a grader that runs the task's
  held-out acceptance test (exit code) AFTER the agent finishes, outside the
  agent. Adapters are structurally forbidden from reporting success/quality
  (validated + rejected). No council/RARV-C/LLM-judge participates in scoring.
  The held-out test is applied as an overlay so an agent that overwrites the
  in-workdir test still fails.
- Frozen public tasks: a SWE-bench Verified subset loader (offline, no network
  in tests) materializes pinned public instances into the task-spec format with
  the acceptance test held out of the agent prompt (anti-contamination). Pinned
  instance IDs are honestly labeled unverified-as-Verified-split pending offline
  confirmation; they must be confirmed before any published run.
- Competitor adapters: real Aider and Claude Code adapters (CLI, headless) plus
  an honest manual adapter for tools with no automatable local CLI (Devin,
  Cursor) that records externally-supplied numbers with mandatory provenance,
  stamped unverified and EXCLUDED from the winner. Competitor numbers are never
  fabricated.
- Data-driven report (`benchmarks/bench/report.py`): winner is whoever has the
  highest grader success-rate (a Loki-loses input renders the competitor as
  winner, regression-tested); null cost renders "not recorded" not "$0.00"; a
  mandatory methodology + disclaimers section (reproduce-it-yourself, provenance,
  read-only grader, variance, two-column cost, contamination disclosure,
  published failures). Sample outputs carry a prominent mock-data banner.
- Shared cost module `autonomy/lib/efficiency_cost.py` extracted from the R1
  proof generator so benchmark cost and proof cost are computed identically.

### Notes
- bash + Bun parity: `loki bench` runs through the bash route on both runtimes
  (the Bun shim falls through); no separate Bun command.
- Scope of this release: R2 ships the reproducible HARNESS plus a small pinned
  PUBLIC subset. It does NOT ship a full paid cross-tool leaderboard: CI is
  fully mocked (zero paid API calls) and the full paid head-to-head across tools
  is deferred until a budget is authorized.
- NOT tested in this release: real paid runs of any competitor adapter (CI mocks
  all adapters); SWE-bench Verified split membership of the pinned IDs (labeled
  unverified); real end-to-end SWE-bench evaluation wiring (grader stub until a
  real acceptance command is supplied).

## [7.9.1] - 2026-05-30

### Fixed
- Proof-of-run council section was blank on real runs. The generator read the
  per-verdict field as `verdict`/`decision` and expected flat
  `council/votes/*.json` files, but completion-council.sh actually writes the
  outcome as `result` (APPROVED/REJECTED) in `verdicts[]` plus aggregate
  `approve_votes`/`reject_votes` in `council/state.json`, with per-iteration
  detail under `council/votes/iteration-N/`. The proof's council verdict and
  reviewer rows therefore came out empty, blanking the central trust signal on
  every real proof page. The generator now reads `result`, derives the
  approve/reject ratio and threshold from the aggregate, and synthesizes a
  council-tally row when no flat per-reviewer files exist. Caught by R1
  real-user UAT. Added regression tests for the real APPROVED and REJECTED
  council shapes (tests/test_proof_generator.py).

## [7.9.0] - 2026-05-30

### Added
- Shareable proof-of-run (R1 of the competitive arc). Every run now emits a
  self-contained, shareable proof artifact under `.loki/proofs/<run_id>/`
  (`proof.json` + `index.html`) summarizing what the run built and how cheaply +
  reliably: itemized cost USD + token breakdown, files-changed diffstat,
  per-reviewer council verdicts (with evidence, not a bare badge), quality gates,
  wall-clock time, provider/model, and an integrity hash. The page leads with the
  itemized bill and ranks every claim by stranger-verifiability (clickable
  deployed URL, linked diff), states limitations honestly, and carries a
  "Run this yourself" CTA. Default-on at run completion, fire-and-forget (never
  blocks or alters the run), opt-out via `LOKI_PROOF=0`.
- `loki proof` command (list | show | open | share) on both the bash and Bun
  routes, plus shell completions. `loki proof share <id>` publishes the proof as
  a GitHub gist, but ONLY after showing a redaction preview and an explicit
  confirm (publishing is opt-in, never automatic); `--yes` skips the prompt for
  automation, `--hosted` is reserved for a future hosted endpoint.
- Redaction layer (`autonomy/lib/proof_redact.py`): a single chokepoint that runs
  once before serialization and refuses to emit if it did not run. Scrubs API
  keys (Anthropic/OpenAI/Google/GitHub/AWS/Slack), Bearer tokens, JWTs, PEM
  private-key blocks, quoted-and-bare secret assignments (password, passphrase,
  token, api_key, client_secret, etc.), DB/URI connection-string credentials, and
  absolute user paths, in both `proof.json` and the rendered HTML.
- Dashboard proof routes (`/api/proofs`, `/api/proofs/{id}`,
  `/api/proofs/{id}/html`) with a path-traversal guard, plus a `proofs.html`
  index page.

### Notes
- Both runtimes invoke the same Python generator, so artifacts are identical
  across the bash and Bun routes.
