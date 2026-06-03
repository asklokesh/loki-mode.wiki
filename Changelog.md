# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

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
- The integrity hash proves the artifact was not altered after emission; it does
  not assert authorship (signed/authenticated proofs are a future enhancement).
- `deployment.deployed_url` is local-only today; a public hosted URL is reserved
  for a later release.
- NOT tested in this release: real end-to-end gist publication against the live
  GitHub API (the share path is verified with a mocked `gh`); the proof page
  rendered in every browser engine (verified self-contained + rendered in a
  headless browser).

## [7.8.3] - 2026-05-30

### Fixed
- bin/loki: the backgrounded telemetry subshells (the v7.8.2 `cli_command`
  emit and the first-run `installed` emit) now fully detach their file
  descriptors (`</dev/null >/dev/null 2>&1 &`). Previously the backgrounded
  child inherited and held the shim's stdout open, which changed pipe-teardown
  timing and produced a macOS-only broken-pipe in callers that capture the
  shim's output via a pipe (surfaced as a `loki completions zsh` failure in the
  CI shim-route test harness on macOS; Linux teardown timing masked it). No
  user-facing behavior change; telemetry still fires identically and the
  existing opt-out still suppresses it. Verified with 20 consecutive
  shim-route test runs on macOS (0 failures).

## [7.8.2] - 2026-05-29

### Added
- Bun-route usage analytics: the `bin/loki` shim now emits the `cli_command`
  product-analytics event for Bun-routed commands (version, status, stats,
  doctor, provider, memory, rollback, internal, kpis). These commands bypass
  the bash `main()` that fires `cli_command`, so Bun-routed invocations were
  previously invisible to usage analytics. The emit reuses the existing
  PostHog client (`autonomy/telemetry.sh`), is fire-and-forget and backgrounded
  (no added latency), honors the existing opt-out (`LOKI_TELEMETRY_DISABLED=true`
  / `DO_NOT_TRACK=1`), and sends only the subcommand name (never args, flags,
  or paths). No double-counting: the bash route still emits its own copy from
  `main()`, and the two routes are mutually exclusive per invocation.

### Notes
- No behavior change to any command, no new flags, no new env vars. The
  existing opt-out continues to suppress all telemetry including this new emit.
- NOT tested in this release: real end-to-end PostHog ingestion (verified only
  via a local curl-intercept that the event fires when enabled and is
  suppressed when opted out); channel detection (docker/homebrew/npm) on a
  fresh install of each distribution channel.

## [7.8.1] - 2026-05-29
