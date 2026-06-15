# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.43.0] - 2026-06-14

Bug-hunt + greenfield-E2E hardening wave. A real first-time-user greenfield
fullstack E2E run (the first since v7.41.1) exposed three verified-completion
trust holes; a parallel adversarial bug-fleet found data-loss and concurrency
defects across the memory, event, MCP, app-runner, and provider subsystems. All
fixes are additive and reversible; the build_prompt bash<->Bun parity lock is
unchanged (60/60 golden fixtures byte-identical).

### Fixed
- Memory vector index no longer destroys itself on save: VectorIndex.save() used
  a tempfile suffix of ".npz.tmp", but numpy's savez appends ".npz", so the real
  data was written to tmp+".npz" and a 0-byte file was atomically moved into
  place. Every persisted index was being wiped on write. Suffix is now ".npz" so
  the atomic replace moves the actual data (memory/vector_index.py).
- Event bus subscribe() no longer drops events at or behind a subscriber's wall
  clock: the previous since=last_check window silently skipped events whose
  timestamp tied or trailed the poll time under clock skew. The time window is
  removed; deduplication is now purely id-based via _processed_ids
  (events/bus.py).
- MCP resource handlers (continuity, memory index, pending tasks) return a
  structured error envelope on any corrupt/unreadable state file instead of only
  catching PathTraversalError (an unhandled JSONDecodeError previously bubbled
  out); the memory-index handler parses and re-serializes so malformed JSON is
  reported, not forwarded (mcp/server.py).
- App-runner stop now reaps the full process tree on the default macOS path: when
  setsid is unavailable, deep worker processes were orphaned because only the
  direct child was signalled. Stop now snapshots descendants (BFS) once, then
  TERM -> grace -> KILL. The crash-counter (_APP_RUNNER_CRASH_COUNT) also resets
  to 0 on a healthy watchdog tick, so transient restarts no longer accumulate
  toward a false permanent-failure state (autonomy/app-runner.sh).
- Codex provider now pins the resolved model: provider_invoke and
  provider_invoke_with_tier pass an explicit --model, so codex no longer silently
  falls back to the installed CLI default (mispricing the run and ignoring
  _codex_validate_model) (providers/codex.sh).
- Dashboard XSS hardening: the council dashboard had no HTML escaping at all;
  agent name/type/task and the memory-browser item name are now escaped before
  insertion into the DOM (dashboard-ui/components/loki-council-dashboard.js,
  loki-memory-browser.js; dashboard/static/index.html rebuilt).
- Bun runner loop-termination correctness: council_approved,
  council_force_approved, completion_promise_fulfilled, and running are now in
  TERMINAL_STATUSES (mirroring run.sh), and the max-iteration guard uses >=
  (was >) with the default raised to 1000 and read from MAX_ITERATIONS
  (loki-ts/src/runner/state.ts, autonomous.ts).
- Verified-completion evidence gate no longer reads a clean committed tree as
  empty-diff fabrication when the run-start base SHA is unreachable (history
  rewrite / reset --hard): the unreachable-base fallback marks the diff axis
  inconclusive (pass-through) instead of blocking (autonomy/completion-council.sh).

### Fixed (greenfield-E2E trust holes)
- Test-coverage gate is no longer fail-open on no-runner projects: when no test
  runner is detected it now records pass:"inconclusive" instead of pass:true, so
  "tests never ran" is no longer indistinguishable from "tests passed" in
  test-results.json. The completion-council evidence gate already short-circuits
  runner=="none" to pass-through (before the passed-is-False check), so genuine
  no-test projects stay non-blocking while a detected runner that fails still
  writes pass:false and blocks (autonomy/run.sh).
- The critical-checklist hard gate now also guards the DEFAULT completion-promise
  / loki_complete_task route, not only the council-interval and dashboard
  force-review paths. An agent that left a priority:critical checklist item
  failing and claimed done on a non-council iteration previously bypassed the
  checklist gate entirely (autonomy/run.sh).
- New --allow-haiku flag on loki start: exports LOKI_ALLOW_HAIKU=true so a
  first-time evaluator can run the cheaper local-testing tier explicitly. Opt-in
  only; the default development tier remains opus (autonomy/loki).

### Tests
- New regression coverage: tests/memory/test_vector_index_save_load.py,
  tests/mcp/test_resource_corrupt_state.py, tests/test_event_bus_subscribe_skew.py,
  tests/test-app-runner-tree-stop.sh, tests/test-cli-allow-haiku-flag.sh,
  tests/test-completion-route-checklist-gate.sh, tests/test-coverage-gate-fail-open.sh.
  Evidence-gate unreachable-base case added to tests/test-evidence-gate.sh; codex
  --model assertions added to tests/test-provider-invocation.sh.

## [7.42.0] - 2026-06-14

Ten-team parallel hardening + documentation completeness wave (worktree-isolated,
file-sharded, merged after independent review). Closes the remaining deferred
bug-hunt findings and documents the v7.41.x default-on knobs across all surfaces.

### Fixed
- MCP LSP proxy no longer stalls the event loop: every tool handler offloads its
  blocking LSP I/O via anyio.to_thread, with per-request-id and stdin-write
  locking added since the handlers are now truly concurrent. lsp_get_diagnostics
  also sends textDocument/didChange when a file changed on disk, so it returns
  fresh diagnostics instead of the first-open snapshot.
- Dashboard app-runner liveness now detects PID reuse: a recycled PID whose
  process start time is later than the recorded launch is treated as stopped,
  instead of reporting a dead run as "running" forever.
- Healing hooks (currently unwired) made correct-when-wired:
  hook_post_healing_modify reverts only the healing edit via a pre-edit snapshot
  (no longer git-checkout-nukes unrelated uncommitted changes, and reports
  honestly for untracked files); hook_pre_healing_modify uses path-aware matching
  instead of substring containment.
- Completion council contrarian transcript fields (contrarian_triggered /
  contrarian_flipped) are recorded correctly from a pre-decrement snapshot
  (audit-trail only; the live vote was already correct).
- Admin commands (loki failover, projects, enterprise token) pass user values to
  their python helpers via environment variables instead of raw string
  interpolation, so a value containing a quote no longer silently no-ops while
  the file goes unwritten.
- Bun route captures LOKI_CAVEMAN_USER_MODE from the inherited
  CAVEMAN_DEFAULT_MODE at startup, so the caveman no-raise / opt-out guard is
  live on the Bun route (was dead; dormant until the Phase 6 sunset).

### Added
- Documented the v7.41.x default-on opt-out knobs
  (LOKI_REVIEW_INCONCLUSIVE_BLOCK, LOKI_COMPLETION_TEST_CAPTURE, LOKI_AUTO_DOCS,
  and the caveman compressor knobs) across wiki (Environment-Variables,
  Quality-Gates), README, and docs/INSTALLATION, with each default verified
  against source. Synced references/ and skills/ docs with the v7.41.x
  verification-integrity behavior. Fixed a stale README claim that Claude Fable
  was an available premium API tier (it collapses to Opus everywhere).

## [7.41.5] - 2026-06-14

Defensive hardening from the bug-hunt fleet's lower-severity findings. Each fix
has a regression test proven non-vacuous.

### Fixed
- Memory index no longer double-counts on episode re-save. _update_index_with_episode
  de-duplicated episode_ids but incremented episode_count/total_cost_usd/total_tokens
  unconditionally, so a resumed/checkpointed run (same trace id) inflated the
  dashboard Memory panel and `loki memory index`. The aggregates now increment
  only when the episode id is genuinely new to the topic.
- Memory pattern reads tolerate a corrupt non-dict entry. The pattern loops in
  engine.py (cleanup, get_pattern, find_patterns, index rebuild) now skip a
  non-dict element instead of raising AttributeError and aborting the whole read,
  preserving the per-file _load_json resilience.
- save_pattern no longer loses a save when patterns.json is valid JSON but lacks
  the "patterns" key (partial/external write). It now ensures the list exists
  before the upsert (was a bare subscript that raised KeyError silently).
- Completion council heuristic fallback now requires affirmative positive
  evidence to vote COMPLETE (default flipped from COMPLETE to CONTINUE), so an
  empty .loki/ with no test evidence no longer clears the threshold on
  "absence of failure". Legitimate finished projects (passing or no-test) still
  vote COMPLETE; the change is defense-in-depth behind the existing evidence
  gates. Reuses the same test-results.json signal as council_evidence_gate.
- log_debug writes to stderr, so LOKI_DEBUG=true no longer pollutes the
