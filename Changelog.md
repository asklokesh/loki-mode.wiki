# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.100.0] - 2026-06-30

### Zero-friction adoption: offline taste path + shareable receipt badge

- **`loki demo --offline` (and `loki tour`)**: a zero-key, zero-spend, no-network
  taste path. It replays a bundled real Evidence Receipt and prints its honest
  headline + facts in under a second, so a newcomer can see what Loki produces
  WITHOUT installing a provider CLI, logging in, or spending anything. It is
  clearly framed as a SAMPLE/replay (never presented as a verdict on the user's
  own code) and never renders a green/verified signal unless the bundled
  receipt's real headline is VERIFIED (it is VERIFIED WITH GAPS, shown as such).
- **`loki proof share` receipt badge**: after sharing, prints a copy-paste
  "Verified by Loki" markdown badge for READMEs/PRs/posts. The badge color and
  text derive ONLY from the receipt's honest headline: green only for VERIFIED,
  a distinct badge for VERIFIED WITH GAPS, red for NOT VERIFIED, and no badge at
  all when there is no verifiable headline (no fake-green, no new network egress).
- **README leads with `loki quickstart`**: the guided one-command first build is
  now the headline path; `loki init` + `loki start` remain as the explicit path.


## [7.99.1] - 2026-06-30

### Memory retrieval: dimension-mismatch degrades to keyword search

- **Vector search no longer crashes on an embedding dimension change**
  (`memory/retrieval.py`): when the embedding engine has fallen back to a
  different model/dimension since a vector index was built, the query vector no
  longer matches the index and `VectorSearchIndex.search` raises ValueError.
  `retrieve_by_similarity` now catches that and degrades to keyword search (the
  same honest fallback the staleness path uses) instead of crashing or returning
  wrong-dimension neighbors. Regression test added. (Supersedes the reverted
  embeddings-only signal from the wave-7 batch, which was inert.)


## [7.99.0] - 2026-06-30

### Memory integrity + checklist/cost trust fixes + dashboard reuse (wave-7 hunt)

- **Anti-pattern memory** (`memory/retrieval.py`): anti-patterns were
  double-counted when present in both patterns.json and the legacy
  anti-patterns.json (now deduped); `search_all_namespaces` omitted the
  `anti_patterns` collection entirely, so "do not repeat this mistake" memories
  were silently missed in cross-namespace search (now included); vector-index
  staleness was checked only for the `semantic` collection after consolidation
  (now also the `anti_patterns` collection invalidates over its source files).
- **Dashboard no longer killed when a build starts** (`autonomy/run.sh`): on
  `loki start`, `start_dashboard` acquired the dashboard port by killing any
  python/uvicorn process already listening there - which dropped a user's own
  live dashboard mid-use (connection refused, websocket failure). It now probes
  `/api/status` first and REUSES a healthy dashboard already serving on the port
  (skips launching a second server) instead of killing it; only a non-serving
  stuck dashboard is reclaimed (opt out: `LOKI_DASHBOARD_FORCE_RECLAIM=1`). The
  shutdown/teardown port-reclaim path got the same probe-before-kill guard.
- **Checklist no-fake-green** (`autonomy/checklist-verify.py`): the tests_pass
  check ran with `--passWithNoTests`, so a zero-match test pattern reported
  SUCCESS - a checklist item that REQUIRES test verification passing with no
  tests run. It now requires at least one test to be discovered.
- **Cost aggregation glob** (`dashboard/server.py`): cost totals globbed
  `*.json` (including non-iteration files); now uses `iteration-*.json`,
  consistent with the budget-snapshot and cost-timeline readers.

  Found by the wave-7 adversarial hunt.

## [7.98.0] - 2026-06-30

### Council trust-config fixes + zero-friction adoption

- **COUNCIL_THRESHOLD now honored (tighten-only, bash route)** (`autonomy/completion-council.sh`):
  the operator's `LOKI_COUNCIL_THRESHOLD` was silently ignored by the vote (a
  hardcoded 2/3 formula was used), so setting a stricter threshold was a no-op
  while the logs claimed it was active. The effective threshold is now
  max(2/3-majority floor, operator threshold), clamped to council size: an
  operator can TIGHTEN the completion gate but never weaken it below the safety
  floor. Shared `_council_effective_threshold` helper used at all three vote
  sites (council_vote, council_aggregate_votes, council_evaluate). This covers
  the live bash route; the dormant Bun runner council (not yet wired into the
  completion-decision path) carries the same latent gap and is a tracked
  follow-up.
- **COUNCIL_SIZE guarded** (`autonomy/completion-council.sh`): a non-positive or
  non-numeric `LOKI_COUNCIL_SIZE` made the 2/3 floor 0 and could let an empty
  council "approve" by default; it now falls back to a sane size (3).
- **Fallback completion signal always valid JSON** (`autonomy/run.sh`): the
  COMPLETION_REQUESTED fallback synthesized its payload with a bare redirect that
  truncated the file before python ran; a python crash mid-write could leave an
  empty/partial file that downstream json.loads silently dropped. It now writes
  to a temp file and atomically renames, with a hand-built valid-JSON fallback
  when python is unavailable.
- **Zero-friction: catch "Claude installed but not logged in" in preflight**
  (`autonomy/run.sh`): when claude is the provider, no `ANTHROPIC_API_KEY`, and
  no credentials file exists (never logged in), the build used to enter, make a
  failing call, and 401 - forcing the user to run `loki why`. It now fails fast
  with the same one-step `claude login` fix (opt out: `LOKI_SKIP_AUTH_PREFLIGHT=1`).
- **Docs: floating Docker tag** (`README.md`): the raw-docker quickstart pinned a
  stale `:7.58.1`; now uses `:latest` so the copy-paste pulls the current image.

  Found by wave-6 adversarial hunt + a zero-friction adoption analysis.

## [7.97.0] - 2026-06-29

### Wave-5 hardening: memory, events, healing, provider parity + FIX A rework

- **Memory** (`memory/storage.py`, `memory/engine.py`): importance calc clamps a
  non-numeric/negative access_count (was a TypeError on stored strings); shared
  namespace charset validation so __init__ and with_namespace cannot drift, and
  with_namespace rejects empty/whitespace/non-string (was silently resolving to
  root); a corrupt ISO timestamp on one record no longer crashes the whole
  retrieval batch (tolerant parse keeps the record retrievable).
- **Memory namespace + RAG** (`memory/retrieval.py`, `memory/rag_injector.py`):
  unstamped legacy entries are EXCLUDED from a namespaced query by default
  (closes a silent cross-namespace read leak; opt-in escape hatch retained);
  memory fields are sanitized before entering the prompt (prompt-injection
  hardening: control-char strip, newline collapse, markdown-header/code-fence
  defang, length cap).
- **Events** (`events/bus.py`, `events/emit.sh`): widened the deterministic
  dedup id from 32-bit to 64-bit (collisions could silently drop distinct
  events); event-file write is now temp-file + atomic rename (was non-atomic,
  could expose truncated JSON to readers); removed dead/malformed sed escape
  entries (the awk pass already emits valid JSON for control chars).
- **Healing** (`autonomy/hooks/migration-hooks.sh`): snapshot pairing contract
  enforced (a revert with no matching snapshot fails loudly instead of silently).
- **Provider parity** (`autonomy/run.sh`): Claude parallel-worktree invocations
  now apply the same auto-flags (effort, max-budget, fallback model, mcp-config)
  as the main invocation.
- **FIX A rework** (`loki-ts/src/runner/autonomous.ts`): the Bun runner honors
  the quality-gate verdict with CORRECT bash parity - it refuses completion only
  on a real code_review BLOCK (gated on hardGates), not on the broad
  blocked||escalated that over-blocked clean runs in the reverted first attempt.
  Clean runs still complete (autonomous.test.ts 17/17, not edited to pass).

  The mcp code-index staleness finding was investigated and REFUTED (the path
  already uses an atomic manifest rename); no change made.

## [7.96.0] - 2026-06-29

### Trust moat: council force-review path fails closed

- **Council force-review path now fails CLOSED** (`autonomy/run.sh`): the
  interval force-review gate chain had the same fail-open hole fixed on the
  default route in v7.95.0 (a missing gate fn silently skipped), letting a
