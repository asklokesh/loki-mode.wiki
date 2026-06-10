# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.28.0] - 2026-06-10

### Added
- Held-out spec evals (anti-reward-hacking for the checklist, default-on when
  reserved). Before the first verification, `checklist_select_heldout`
  (`autonomy/prd-checklist.sh`) deterministically reserves a slice of checklist
  items as held-out: `count = clamp(round(0.25 * N), 1, 5)` for checklists with
  `N >= 4` items (smaller checklists reserve nothing). Selection is reproducible,
  not random: items are ranked by `sha256(id)` and the first `count` are taken,
  then written once to `.loki/checklist/held-out.json` (idempotent). Held-out
  item IDs are excluded from everything the build loop sees (checklist summary,
  visible counts, per-iteration checklist gate), so the build agent cannot tune
  to those specific acceptance checks. The completion council evaluates them only
  at the ship gate via `council_heldout_gate` (`autonomy/completion-council.sh`),
  wired into `council_evaluate` and into both non-council completion routes in
  `autonomy/run.sh` (the completion-promise route and the force-review route). A
  held-out item whose status is `failing` (and not waived) blocks completion like
  any other critical failure. Each evaluation records a `heldout_eval` trust
  event. Opt out with `LOKI_HELDOUT_GATE=0`. Honest limit: this guards the PROMPT
  FEED, not the filesystem. The reservation lives on disk at
  `.loki/checklist/held-out.json`; an agent with read access to the working tree
  can open that file and learn which items were held out. The guarantee is that
  held-out items are kept out of the build loop's own prompt context, not that
  they are sandboxed.
- Evidence-gate inconclusive disclosure. When the verified-completion evidence
  gate cannot establish a diff baseline (reason `no_git_repo` or
  `no_run_start_sha`) it still passes through (it never blocks a non-git project),
  but completion is no longer independently verified. Instead of passing silently,
  the gate writes `.loki/state/evidence-inconclusive.json` (recording the reason,
  iteration, and timestamp), emits an `evidence_inconclusive` trust event, and
  `.loki/COMPLETION.txt` carries one honest line:
  `Evidence gate: inconclusive (<reason>) - completion not independently
  verified`. The record is removed automatically on a later run that resolves a
  conclusive baseline. This is a diff-baseline-only disclosure: red tests still
  block completion independently, regardless of the inconclusive state.
- `loki spec` (living-spec family: `lock` / `status` / `sync`). Binds spec
  requirements to content hashes in `.loki/spec/spec.lock` at lock time, then
  detects drift deterministically with no LLM cost. `loki spec lock` builds or
  refreshes the lock; `loki spec status` recomputes hashes and reports drift,
  emitting `.loki/spec/drift-report.json`; `loki spec sync` refreshes the lock
  after human review. Exit codes are CI-gate usable: 0 in-sync (status) or lock
  written (lock/sync), 1 drift detected (status), 2 usage or spec-not-found. When
  a spec lock exists, `loki verify` folds a single Medium `SPEC_DRIFT` finding
  (CONCERNS) into its evidence; graceful no-op when no lock is present.
- `loki grill` (Devil's-Advocate spec interrogation, pre-build). Invokes the
  provider once with a Devil's-Advocate prompt to surface the hardest questions
  exposing spec ambiguities, missing acceptance criteria, unstated assumptions,
  and security/scale blind spots; writes `.loki/grill/report.md`. Honest about
  its provider dependency: requires the provider CLI and fails cleanly with no
  fabricated questions when it is absent. Exit codes: 0 success, 2 usage or
  spec-not-found, 3 provider unavailable or interrogation failed (never silent).
- Claude Code slash-command packaging. Three command wrappers live in the
  repository under `.claude/commands/` (repo-local Claude Code config, not part
  of the npm tarball): `loki-verify.md`, `loki-spec-status.md`, and
  `loki-grill.md`, exposing `loki verify`, `loki spec status`, and `loki grill`
  as in-editor slash commands. The underlying CLI commands themselves ship in
  the package.
- `mcpName` in `package.json` (`io.github.asklokesh/loki-mode`) for the official
  MCP registry.

### Changed
- Test hardening. The spec and verify suites now isolate from the host's global
  and system git config (a hostile `commit.gpgsign` or identity setting can no
  longer break the suite), and a route-level wiring regression test asserts that
  `council_heldout_gate` is invoked from both completion routes in `run.sh` and
  from the council evaluate path, failing loudly if any wiring is silently
  removed.

### Fixed
- CRITICAL: completion claims are no longer dropped by the gate chain. The
  completion signal is consumed on first read, and the completion-promise
  chain checked it up to five times per iteration (reverify guard, code-review
  block, evidence gate, held-out gate, success), so with passing gates the
  success arm found nothing and runs iterated to max-iterations despite a
  valid claim (a real build dropped 9+ valid claims and burned 12 extra paid
  iterations). The claim is now evaluated exactly once per iteration into a
  single variable that all arms test; gate-rejected claims still require a
  fresh re-claim next iteration. A static wiring test prevents the multi-call
  pattern from returning.
- Cost capture and the USD budget breaker work on every project path. The
  context tracker derived Claude's session-dir slug with a slash-only replace
  while Claude Code sanitizes every non-alphanumeric character, so any project
  path containing underscores or dots silently recorded cost_usd=0 and left
  the LOKI_BUDGET_LIMIT breaker inert (a real $14.55 run recorded $0). The
  stream parser now captures Claude's own total_cost_usd per iteration into
  .loki/metrics/result-cost-<iter>.json and the efficiency writer prefers
  those authoritative values; the slug rule now mirrors Claude's sanitization
  with the old rule kept as a stale-session fallback.
- Held-out reservations survive checklist regeneration honestly. A regenerated
  PRD/checklist orphans the reserved ids; previously the gate recorded PASS
  with zero matches and the build prompt stopped excluding anything (silent
  loss of the whole guarantee in both directions). Stale reservations now
  deterministically re-select (logged + heldout_stale trust event), partial
  mismatches keep survivors with the drop logged, a zero-match gate records
  STALE (never PASS), duplicate checklist ids skip reservation entirely, and
  the checklist summary never collapses to empty for a non-empty checklist.
- Both non-council completion routes re-verify the checklist once before
  evaluating the council hard gates, so the evidence and held-out gates no
  longer read stale verification statuses on the promise path.
- A locked spec whose file was deleted now surfaces a Medium SPEC_DRIFT
  finding instead of passing silently, and never falls back to comparing
  against a different spec candidate.
- `loki spec lock` on a repo with no commits records an honest `no-commits`
  sentinel instead of the literal string "HEAD"; `loki grill` validates the
  provider before logging that the interrogation is starting; a stale
  held-out block file is removed on the NONE and STALE verdicts.

### Tests
- tests/test-heldout-evals.sh: 32/32. tests/test-spec.sh: 34/34.
  tests/test-verify.sh: 11/11. tests/test-evidence-gate.sh: 48/48.
  tests/test-completion-claim.sh: 10/10. tests/test-cost-capture.sh: 6/6.
  tests/test-cli-commands.sh: 23/23 on both routes (Bun and
  LOKI_LEGACY_BASH=1), including the new grill success-path regression test.
  All suites wired into scripts/local-ci.sh (48 checks, full run green).

## [7.27.0] - 2026-06-09

### Added
- `loki verify [base-ref]`: standalone deterministic verification of any branch or PR diff.
  Runs build, tests, and static analysis scoped to changed files; diff-scoped secret scan;
  dependency audit. Exit codes: 0 VERIFIED / 1 CONCERNS / 2 BLOCKED for CI gating.
  Machine-readable evidence written to `.loki/verify/evidence.json` and `report.md`.
  Inconclusive evidence is never reported VERIFIED. Empty diffs yield CONCERNS. Bare
  root-level test files are detected so discoverable tests are never silently skipped.
  No LLM review in this MVP (stated in help text). Tests: 11/11.
- `loki trust-metrics`: aggregates evidence-gate block rate, per-gate failure distribution
  (median and p90), council rejection/split rate, and cost-per-verified-task from a new
  durable append-only `.loki/metrics/trust-events.jsonl`. Honesty rule: un-instrumented
  projects report `available: false`, never fabricated zeros. Tests: 12/12;
  evidence-gate regression suite: 33/33.
- Provider honesty labels. Claude Code is labeled Tier 1 E2E-verified primary. Codex,
  Cline, and Aider are labeled Experimental. Codex harness fixed: `--skip-git-repo-check`
  added at all invocation sites (previously hard-failed on fresh non-git directories).
  Documented CLI flags corrected (`cline -y`).
- Live App Preview iframe reloads when the app's healthcheck flips to serving. Previously
  an iframe loaded during the app boot window stayed blank for the entire session.

### Changed
- Presentation deck rebranded to Autonomi (Autonomi's Loki Mode; roles/domains framing;
