# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.15.0] - 2026-05-30

### Added
- Open-core hooks (R9 of the competitive arc): the seams for hosted + enterprise
  + paid plans WITHOUT gating any existing free feature or faking a service.
  Loki stays fully functional open-source with zero hosted backend.
- `loki proof share --hosted <id>`: publishes the already-redacted proof artifact
  to an operator-supplied `LOKI_HOSTED_ENDPOINT` (both bash and Bun routes). With
  no endpoint set, it prints an honest "no official hosted backend yet; set
  LOKI_HOSTED_ENDPOINT or use a gist" message and exits non-zero. It never
  fabricates a URL and only reports the URL the operator endpoint returns.
- Tier seam (`LOKI_TIER`, default `oss`; `LOKI_LICENSE_KEY` optional): a no-op
  ALLOW for OSS, wired ONLY into the opt-in `--hosted` seam, never into any free
  command. License verification is a documented stub (no backend yet).
- docs/OPEN-CORE-BOUNDARY.md: the explicit free-forever vs hosted/paid boundary,
  with a binding commitment never to move an existing free feature behind a
  paywall.

### Security
- The `--hosted` publish guard fails CLOSED: it refuses unless the proof's
  redaction was confirmed applied (`redaction.applied == true`), on both routes.
  This prevents publishing an old/degraded proof whose HTML might carry secrets
  to the operator endpoint (council round 1 found the Bun route fail-OPENED on
  absent redaction metadata; fixed + regression-tested on both routes).

### Notes
- Council: 3-of-3 unanimous (round 2, after the fail-closed redaction fix).
- NOT shipped: a live Loki hosted backend / SaaS / license server (R9 ships the
  seams only); the proof.json public_url is printed, not written back.

## [7.14.0] - 2026-05-30

### Added
- 1-click rollback + checkpoint UX (R6 of the competitive arc): deterministic,
  obvious rollback so autonomous runs can be undone in one action. Enhances the
  existing checkpoint/rollback in place (no parallel system).
- `loki rollback latest` and `loki rollback to <id>` (plus `loki rollback list`):
  one-command restore of `.loki/` state, with a per-iteration "you can undo this"
  signal and an automatic pre-rollback snapshot so a rollback is itself
  undoable ("undo your undo"); the snapshot id is printed for the user.
- Dashboard rollback control: 1-click restore with a confirm, surfacing the
  pre-rollback snapshot id in a notice so dashboard users can undo the undo too.

### Fixed
- Rollback safety invariant: if the automatic pre-rollback snapshot fails,
  rollback now ABORTS by default (preserving current state) instead of silently
  proceeding to a destructive restore; pass `--force` to roll back without a
  safety snapshot. Proven by tests that assert state is preserved on snapshot
  failure.

### Notes
- The `.loki/` state restore is atomic (tmp + rename). Working-tree code restore
  is opt-in (`--code` / the surfaced `git stash apply refs/loki/cp/<id>`): a
  divergent apply aborts or shows conflict markers (exit 1), never a silent
  half-apply, so uncommitted work is protected.
- Council: 3-of-3 unanimous (round 2, after fixing the snapshot-failure safety
  invariant and surfacing the undo handle in the dashboard).
- NOT tested in this release: rollback across a force-pushed/rewritten git
  history; restoring newly-added (untracked) files (tracked-files scope is
  documented in the CLI output).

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
