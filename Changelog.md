# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.70.0] - 2026-06-18

### Deep bug-hunt sweep (wave-11): cross-route trust guards + fail-closed healing gate + 6 more

A 12-agent file-sharded verify-then-fix hunt covering the deferred cross-file
follow-ups from wave-10 plus fresh surfaces. Every finding reproduced before
fixing; STALE findings refuted with evidence (the rarv/autonomous/state Bun
runner was hunted and found parity-correct, no changes). Council 3/3; local-ci
84/84 (now including a dist-freshness gate); bun 1093, python 1337.

Trust surfaces:
- Override stub-judge artifact check (BOTH routes): the deterministic override
  judge (used when the LLM judge panel is unavailable) approved an override
  purely on a trusted proofType, never checking evidence.artifacts. So
  counter-evidence with a trusted proofType but empty/whitespace-only/forged
  artifacts lifted a BLOCK with zero real verification. Both the Bun
  quality_gates.ts path and the live `loki internal phase1-hooks override` path
  (internal_phase1.ts) now require at least one non-empty artifact before a
  trusted proofType yields APPROVE_OVERRIDE; empty -> the BLOCK stays.
- Healing friction gate (bash): hook_pre_healing_modify, whose job is to BLOCK
  removal of unclassified business-rule friction, failed OPEN on a corrupt or
  empty friction-map.json (the python check ended with `|| echo "OK"`). It now
  fails closed (BLOCK) on a parse error, matching every sibling gate in the file.

Provider cost ceiling:
- LOKI_MAX_TIER is now honored case-insensitively for the Codex provider on both
  routes (providers/codex.sh resolve_model_for_tier and providers.ts
  applyCodexMaxTier). Previously a mixed-case or whitespace value ("Haiku",
  " haiku ") capped Claude but fell through to the default on Codex, silently
  bypassing the cost ceiling. Normalization mirrors the Claude precedent exactly.

PRD reuse:
- Persisting a user PRD that contains non-ASCII characters (smart quotes,
  accents, CJK, emoji) no longer corrupts it: the persist did a lossy latin1
  round-trip (`toString("binary")` then utf8 write), which also made the next
  same-spec run misclassify the PRD as hand-edited. Now a byte-exact rename.

Memory:
- Progressive-disclosure Layer-3 gate now uses the keyword-boosted effective
  score (not the un-boosted stored relevance), so the topics most relevant to
  the query are actually loaded into full detail (sibling of the WT9 fix); plus
  a dead local removed.

Honesty:
- The Aider provider now discloses its no-parallel limitation in its degraded
  reasons; a misleading Claude max-tier comment was corrected (behavior
  unchanged, parity-locked).

### CI
- local-ci now gates dist freshness: it rebuilds loki-ts/dist/loki.js and
  asserts the committed bundle matches a fresh build (ignoring the per-build
  debugId line), so a forgotten rebuild can no longer ship stale runtime
  behavior (the class that affected v7.68.0 and was caught in v7.69.0 review).

## [7.69.0] - 2026-06-18

### Deep bug-hunt sweep (wave-10): 9 fixes across council, app-runner, MCP, dashboard, memory, Bun runner, CLI

A 12-agent file-sharded verify-then-fix hunt over previously deep-un-hunted
surfaces. Every finding was reproduced before fixing; STALE findings were
refuted with evidence. Reviewed by a 3-reviewer council (2 Opus + 1 Sonnet) to
unanimous approve. local-ci 84/84; bun 1087, python 1336.

Trust surfaces (the headline fixes):
- Completion council (bash): a provider TIMEOUT on the force-review path yielded
  EMPTY output that fell through to the heuristic reviewer, which defaults to
  APPROVE on benign evidence -- so a full provider timeout could produce a 2/3
  or 3/3 APPROVE and mark the project COMPLETE. A timeout (rc 124/137/143) now
  forces VOTE:REJECT before the heuristic fallback. The legitimate no-provider
  degraded mode (rc 0, CLI absent) is untouched.
- Override council (Bun): two distinct blocking findings from the same reviewer
  whose raw text differed only after char 80 collapsed to one canonicalFindingId,
  so a finding with no counter-evidence of its own could be lifted on a sibling's
  evidence. Any findingId shared by more than one finding is now force-rejected
  (the BLOCK stays) without calling judges. The id formula (a dev-agent emit
  contract) is unchanged.

Memory subsystem:
- engine.py: cleanup_old and rebuild_index no longer crash on a record with an
  explicit-null source_episodes/timestamp (one bad record aborted the whole
  pass); get_stats total_memories no longer undercounts (the incremental updater
  disagreed with rebuild_index, now counts every episode).
- token_economics.py: optimize_context no longer crashes on a record with an
  explicit-null score (null-on-.get class, matching the existing confidence guard).
- vector_index.py: a missing numpy now raises a clear ImportError at construction
  instead of an opaque AttributeError deep inside save/add (the NUMPY_AVAILABLE
  flag was dead).

Server surfaces:
- MCP server: the per-tool timing stack leaked on early-return paths (file
  not found, empty input, path-traversal handlers) across 7 tools -- an unbounded
  slow memory leak in the long-running stdio server and a source of wrong timing
  signals under concurrency. Every orphan return now emits its completion event.
- Dashboard: the shared rate-limiter mutated its dict without a lock, so
  concurrent requests (sync handlers run in Starlette's threadpool) could raise
  "dictionary changed size during iteration" and 500 a trivial rate-limit guard.
  Now guarded by a per-instance lock.

App runner + CLI:
- app-runner.sh: two restart/cleanup paths removed app.pid without the paired
  app.token, leaving stale identity state; both now remove the token.
- loki: loki onboard --format json|yaml and loki cluster run no longer produce
  malformed output / silently skip work when a value (project name, cluster id)
  contains a quote or apostrophe (heredoc-interpolation injection class; values
  now passed via the environment). The inert spawn_timeout/spawn_retries config
  knobs (no consumer since the run.sh timeout-helper removal) are now marked
  deprecated and no longer export dead env vars.

Refuted (verified STALE, no change): app-runner BSD grep \\s portability and the
image-tag edge case, the completion-council no-provider heuristic-APPROVE mode
(supported degraded mode), and several memory/Bun candidates. Deferred as
separate scoped follow-ups (cross-file): codex LOKI_MAX_TIER case-normalization
parity, the quality_gates.ts stub-judge artifact check, and read-scope on GET
dashboard routes in enterprise mode.

## [7.68.0] - 2026-06-18

### Queued bug-hunt tail (wave-9) + CI test-isolation repair

A file-sharded verify-then-fix fleet cleared the WAVE8 queued MED/LOW findings.
Each finding was reproduced before fixing; STALE findings were refuted with
evidence rather than "fixed". Reviewed by a 3-reviewer council (2 Opus + 1
Sonnet) to unanimous approve. local-ci 84/84 on a quiet box.

CI / test-isolation:
- The two `loki internal phase1-hooks` H2 batch-abort tests stubbed
  learnings_writer via Bun's `mock.module`, a GLOBAL registry with no reliable
  per-test revert (`mock.restore()` does not touch it). Under cross-file test
  discovery ordering on Linux the throwing stub leaked into the learnings_writer
  suite, producing a nondeterministic CI red on the Tests and Coverage workflows
  (green on macOS where readdir order differs). Replaced with a module-local
  test seam reset deterministically in afterEach. Production behavior unchanged.

Memory subsystem:
- Consolidation no longer inflates pattern confidence on idempotent re-runs: the
  +0.05 merge boost is now gated on genuinely new source_episodes, so
  re-running consolidate() over an unchanged episode set is a no-op for
  confidence (was ratcheting +0.05 per run).
- Retrieval-time importance boost is now persisted to disk via a lock-spanning
