# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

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

PATCH release. Makes `loki start` with no PRD smarter: it reuses the previously
generated PRD instead of regenerating it every run, and the first-run analysis
is sharper.

### Changed

- **Staleness-aware generated-PRD reuse.** On a no-PRD run, Loki now computes a
  cheap, clone-stable codebase signature (git HEAD + a dirty-flag, or a
  path+size file hash off-git; `.loki/` and `.git/` churn excluded) stored at
  `.loki/state/prd-signature.json`, and decides:
  - first run (no generated PRD) -> generate a fresh PRD;
  - signature unchanged -> REUSE the existing `.loki/generated-prd.md` as-is
    (no regeneration);
  - codebase changed -> UPDATE the PRD incrementally (reconcile, do not
    regenerate from scratch);
  - no recorded signature (older generated PRD) -> update (safe default).
  Previously every no-PRD run blindly reused the generated PRD with no staleness
  check, and the first run always regenerated. The decision is made once per run
  so the cached prompt prefix stays stable across iterations. The user-PRD path
  is unchanged (no signature is written for user-supplied PRDs).
- **Sharper first-run codebase analysis.** The CODEBASE_ANALYSIS_MODE
  instruction is now a focused three-pass prompt (orient on high-signal
  manifests, locate entrypoints/API/tests, then write a fixed-section PRD)
  instead of a blind full scan. More efficient and more accurate, and the fixed
  section template makes later incremental updates tractable.

### Added

- **`loki start --regen-prd`** (alias `--regenerate-prd` / `--regen`, or
  `LOKI_PRD_REGEN=1`) forces a fresh PRD, overriding reuse.

## [7.8.0] - 2026-05-29

MINOR release. Two additive Claude Code feature adoptions. Both are gated on
the installed CLI supporting the flag and fall back to the exact current
behavior, so nothing changes for users on an older Claude Code.

A prior audit of Claude Code 2.1.157 vs Loki's usage confirmed NOTHING is
broken or missing-critical: all flags Loki passes are active with unchanged
semantics and the stream-json output schema (which Loki's parser consumes) is
intact. These two adoptions are pure improvements.

### Added

- **`--setting-sources user,project,local`** on the Claude provider invocation
  (when supported). Pins which settings sources Claude Code loads so Loki's
  invocation does not drift if the implicit default changes upstream.
  Behavior-neutral (these are the standard sources). Opt out with
  `LOKI_SETTING_SOURCES=off`.
- **`--include-partial-messages`** so the agent's output streams to the
  dashboard and terminal in real time (incremental deltas) instead of appearing
  only at message boundaries. The stream-json parser gained an additive
  `stream_event` branch that renders `content_block_delta` text live and
  de-dupes against the final assistant message (no double-print). When partial
  messages are off or unsupported, no `stream_event` lines arrive and the parser
  behaves exactly as before. Opt out with `LOKI_PARTIAL_MESSAGES=off`.

### Deferred

- Session continuity (`--session-id` / `--resume`) was investigated and
  deliberately NOT adopted: the token savings it would offer are already
