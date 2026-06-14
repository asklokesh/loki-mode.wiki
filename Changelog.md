# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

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
  detect_rate_limit command-substitution capture (which silently skipped the
  rate-limit reset wait and retried too early into a live limit).

## [7.41.4] - 2026-06-14

Bun-route parity hardening. The autonomous live route is bash today, so these
are dormant in production, but the Bun route must agree with bash byte-for-byte
before the Phase 6 bash sunset wires it in, and the cross-route parity matrix is
an enforced gate. All fixes mirror the bash source of truth exactly.

### Fixed
- Bun `applyMaxTierCeiling` normalizes `LOKI_MAX_TIER` (lowercase + trim, empty
  means no ceiling) before comparing, matching claude.sh:352. A user-typed
  `LOKI_MAX_TIER="Sonnet"` / `" haiku "` is now honored instead of silently
  blown past. The sonnet ceiling now also caps a `fable` session tier down to
  development (claude.sh:358-362), not only `planning`.
- Bun `claudeTierToModel` reads `LOKI_ALLOW_HAIKU` with exact `=== "true"`,
  matching bash (claude.sh:294, claude-flags.sh:104) and Bun's own
  `fallbackForPrimary`. `LOKI_ALLOW_HAIKU=1` no longer dispatches haiku on one
  path while bash and the rest of the Bun route resolve sonnet.
- Bun caveman `cavemanActivateEnv` branches on whether `LOKI_CAVEMAN_LEVEL` is
  SET (not merely truthy), so an exported-empty `LOKI_CAVEMAN_LEVEL=""` resolves
  to the `full` override like bash (claude-flags.sh:543/709) instead of inferring
  `lite`. The wenyan-* compression ranks now mirror bash exactly so a user's
  global `CAVEMAN_DEFAULT_MODE=wenyan-lite` is honored (no-raise), not raised to
  full.

### Notes
- `applyCodexMaxTier` is intentionally left raw (no normalization): codex.sh
  also compares `LOKI_MAX_TIER` raw, so normalizing only the Bun codex side
  would create drift. Locked with a guard test.
- `getProviderTierParam` (rarv.ts) is unchanged: it mirrors bash's legacy
  fallback table, which applies no max-tier clamp; the clamp lives in
  `applyMaxTierCeiling` on the dispatch path.

## [7.41.3] - 2026-06-14

Accuracy + autonomy hardening from a 10-agent adversarial bug-hunt across the
trust-gate, app-runner, dashboard, healing, and memory surfaces. Every fix has a
concrete trigger and a regression test; latent / dormant-Bun-route / dead-code
findings were deferred (tracked in internal/v7413-bughunt-findings.md).

### Fixed
- Completion gate now blocks on the most-severe code-review state. The guard
  matched `code_review` (BLOCKED) and `code_review_ESCALATED` but not
  `code_review_PAUSED`, so an iteration that hit the PAUSE limit AND claimed
  completion could return "fulfilled", bypassing the human-intervention PAUSE.
- Council vote parsing no longer drops or misreads verdicts: (a) the verdict
  capture no longer `tail`-truncates, so a reviewer that lists many issues can no
  longer push its own `VOTE:` line out of the window and be silently counted as
  REJECT; (b) the matcher is word-bounded and markdown-tolerant, so `VOTE:
  APPROVED` / `VOTE: APPROVE_WITH_CONCERNS` no longer count as a clean APPROVE and
  `**VOTE:** APPROVE` now parses; ambiguous verdicts resolve conservatively.
- council-v2 now uses the ceiling(2/3) quorum like every other council path
  (was a flat threshold of 2, which approved at 2/5 when COUNCIL_SIZE=5); an
  explicit LOKI_COUNCIL_THRESHOLD is still honored.
- App-runner port reconcile liveness-verifies a reconciled port before
  committing it, so a metrics-server port (e.g. 9464) or a DB-connection port
  (5432) logged after the serving URL can no longer become the dashboard preview
  URL, and a correct recorded port is no longer clobbered when the fast-path
  health check flakes. Adds serving-keyword filtering and a Spring Boot
  `port(s): N` parser.
- Dashboard no longer freezes the event loop: `/api/wiki/ask` (up to 180s) and
  `/api/checkpoints` (git + copytree) now run via `asyncio.to_thread`, so one
  request can no longer stall liveness/status/WebSocket for every other client.
  The checkpoint git-sha is now read with the correct project cwd.
- `loki monitor --help` (and `loki assets --help`) now print help and exit 0
  even when Docker / python3 is unavailable, instead of erroring on a
  precondition before reaching the help arm.
- Healing test gate fails CLOSED: when a healing run has no detectable test
  command and LOKI_TEST_COMMAND is unset, the phase gate now BLOCKS with an
  actionable message instead of treating "no tests" as "tests passed" (the
  behavioral-preservation safety net was silently absent). Non-healing callers
  are unchanged.
- Memory consolidation preserves a merged pattern's importance, access_count,
  and last_accessed (previously reset to schema defaults on every merge, so a
  hot, high-importance pattern was repeatedly demoted to the floor, corrupting
  decay and retrieval ranking).

## [7.41.2] - 2026-06-14

CI integrity patch. The v7.41.1 release shipped to npm but its Tests workflow
went red on two test-only defects (the runtime code was unaffected). This patch
makes the suite green again and adds a permanent guard for the class of
regression that v7.41.1 introduced.

### Fixed
- Shell tests: `tests/test-completion-summary.sh` now accepts the v7.41.1
  pathspec-filtered `review_cmd` (`git diff <sha>..HEAD -- . ':(exclude).loki/'`);
  the glob previously required the command to end at `..HEAD`.
- ShellCheck: `_loki_caveman_infer_level` in `autonomy/lib/claude-flags.sh` is
  annotated `# shellcheck disable=SC2120` (its `$1` is intentionally optional with
  a global fallback). Older shellcheck on CI flagged SC2120 as a warning and
  failed the lint gate; newer shellcheck does not.

### Added
- `tests/test-plan-json-smoke.sh`: a fast direct regression guard asserting
  `loki plan --json` exits 0, emits valid JSON with a populated
  `cost.iterations_by_model`, and never prints "unbound variable" (the v7.41.1
  heredoc `$5`-unbound regression). Wired into `tests/run-all-tests.sh`.

## [7.41.1] - 2026-06-14

Accuracy + autonomy hardening. A real first-time-user E2E (published CLI, haiku,
greenfield + brownfield fullstack builds) confirmed both flows produce working,
tested apps, but surfaced verification-machinery gaps that are now closed. Every
fix makes Loki more accurate and more autonomous; all are intelligent defaults
with opt-out env knobs, never a required user decision.

### Fixed
- Code-review gate no longer runs blind on .loki/ churn. The reviewer-prompt diff
  (run_code_review) now excludes .loki/ and .git/ via git pathspec, mirroring the
  evidence gate. Previously, when .loki/ was git-tracked, the diff could balloon
  (observed 2.18 MB), the reviewer model returned empty, all reviewers recorded
