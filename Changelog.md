# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.13.0] - 2026-05-30

### Added
- Auto-wiki + cited codebase Q&A (R5 of the competitive arc): Loki's answer to
  a per-repo knowledge base. `loki wiki generate | show | ask` builds a
  persistent per-project wiki (architecture overview, key modules, data flow)
  from the codebase under `.loki/wiki/`, and `loki wiki ask "<question>"`
  returns an answer grounded in the actual code with file:line citations.
- Citation integrity is structural, not best-effort: the model is shown numbered
  code chunks and cites by index only; each citation is mapped back to the real
  chunk's file:line and validated against disk before it is surfaced. A
  fabricated or non-resolving citation cannot survive (it is dropped). Generate
  citations are derived from the code scanner (real def/class line numbers).
- Dashboard wiki browser panel (Overview / Architecture / Key Modules / Data
  Flow / Ask tabs) and wiki API routes, so the wiki is a browsable, shareable
  team artifact. The `.loki/wiki/` directory (wiki.json + per-section markdown)
  is portable and readable without the dashboard.
- Incremental regeneration: the wiki is keyed by a codebase signature (git HEAD
  + per-file content hash); `loki wiki generate` skips when the codebase is
  unchanged, with `--force` to override.

### Notes
- No duplication: token-overlap retrieval reuses the scoring pattern from
  memory/knowledge_graph.py; the wiki index is intentionally dependency-free and
  CI-safe (distinct from the optional ChromaDB code index). bash and Bun routes
  delegate to one shared Python core (generate/ask) for parity.
- Council: 3-of-3 unanimous (round 2, after a one-line TypeScript test-typing
  fix). LLM calls are stubbed in tests (zero paid API calls in CI).
- NOT tested in this release: wiki quality on a very large (>1M LOC) codebase;
  semantic questions whose terms do not appear literally in the code (token-
  overlap retrieval, with ChromaDB noted as a future optional backend).

## [7.12.0] - 2026-05-30

### Added
- Zero-config killer first run (R7 of the competitive arc): `loki start "<one
  line brief>"` now works and produces a fast, visible artifact, lowering
  time-to-first-value so a new user gets a good first experience instead of a
  blank or heavy one. Built additively, reusing the existing start/quick/proof
  flow (no parallel second start path).

### Fixed
- `loki start "build a todo app"` previously errored "PRD file not found": a
  whitespace one-line brief was misrouted as a PRD file path. `detect_arg_type`
  now returns a brief type for whitespace args that match no file/issue/path
  pattern; single-token args, `.md`/`.yaml` PRDs, issue refs, and empty input
  all behave exactly as before (back-compat preserved).

### Notes
- The brief path applies a genuinely lighter profile (capped iterations, council
  off, simple tier, heavy phases off) for a fast first pass, then emits an R1
  proof-of-run as the visible artifact and prints honest "what next / go deeper"
  guidance (full-depth `loki start` or `loki start ./prd.md`). The end-of-run
  message is branched so the council-off brief path does not claim council
  verdicts. The brief PRD is kept distinct from `.loki/generated-prd.md` so it
  does not pollute the v7.8.1 generated-PRD-reuse signature.
- Council: 3-of-3 unanimous (first round). No duplication; existing PRD/issue/
  no-arg flows unchanged.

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

