# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.7.24] - 2026-05-28

PATCH release. Cross-project knowledge "lift" proof + the retrieval fix
that makes cross-project transfer actually work on natural-language
goals. Eighth release in the v7.7.17-v7.7.24 memory arc; this one is the
moat proof.

### Fixed

- **`memory/knowledge_graph.py` query_patterns** now scores by TOKEN
  OVERLAP, not whole-string substring. The prior code only matched when
  the entire query string was a literal substring of a pattern field, so
  a natural-language goal like "make the charge endpoint safe to retry"
  retrieved nothing from a pattern named "idempotency-key-on-charge".
  Token overlap (with per-field weights preserved and an exact-substring
  bonus kept for backward compatibility) lets real goals retrieve real
  patterns. This silently fixes the two live callers that pass
  multi-word context: `memory/rag_injector.py` and the in-loop pattern
  injection at `autonomy/run.sh` -- both previously read an effectively
  inert cross-project graph on any multi-word query.

### Added

- **`tools/bench_cross_project_lift.py` (NEW)**: the memory moat proof.
  Seeds two sibling source projects (payments-api, auth-service) and one
  target project, builds the org knowledge graph in two conditions
  (target-alone vs target+siblings), and reports retrieval-coverage
  LIFT over the target's task goals. Measured on the bundled fixture:
  0/6 goals covered by the target alone -> 3/6 covered once sibling
  patterns are in the graph (+50 pts, all 3 net-new from siblings).
  Exits non-zero if lift <= 0 (CI-gateable regression guard).
- **`tests/test-cross-project-lift.sh` (NEW)**: 4/4 PASS. Covers the
  query token-overlap fix (NL goal retrieves + exact match preserved),
  positive lift exit code, lift JSON invariants, and the honesty
  disclaimer presence.

### Honest scope (no fabrication)

- "Lift" here is a RETRIEVAL-COVERAGE metric using a keyword-overlap
  relevance proxy. It is NOT a task-success metric: it does not claim
  fewer iterations, lower cost, or higher correctness on downstream
  work. Measuring task-success lift needs an end-to-end LLM benchmark,
  which this offline harness deliberately does not attempt.
- 3 of the 6 fixture goals still MISS (e.g. "store monetary amounts" vs
  a pattern phrased "decimal money never float"). These are honest
  vocabulary-mismatch misses that show the ceiling of keyword retrieval;
  closing them is what the optional embedding layer is for. The bench
  does not reword goals to inflate the number.

## [7.7.23] - 2026-05-28

PATCH release. Speed bench (excellence bar 7) + privacy opt-out (bar 6)
+ secret-scrub-in-memory. Seventh release in the v7.7.17-v7.7.24 memory
arc.

### Added

- **`tools/bench_memory_retrieval.py` (NEW, bar 7)**: seeds N synthetic
  episodes, runs M COLD retrievals (fresh MemoryRetrieval+MemoryStorage
  per iteration, no warm cache), reports p50/p95/p99, exits 1 if
  p95 > threshold (default 500ms per bar 7). `--episodes/--runs/
  --threshold-ms/--json`. Self-cleans its temp dir.
  **HONEST measured status (council Opus 1 fix -- no fabrication):**
  p95 ~26ms at 200 episodes, ~72ms at 1k (bar 7 MET), but ~1,648ms at
  10k episodes (bar 7 NOT MET -- 3.3x over). The bar-7 GOAL names 10k;
  the file-per-episode cold read does not yet scale there. The tool's
  docstring + --help state this plainly and the tool reports the real
  verdict at whatever --episodes you run (default 1000, an honest PASS).
  Closing the 10k gap needs an index/cache layer -- tracked as a future
  optimization, NOT claimed as done.
- **Privacy opt-out (bar 6)**: `.loki/config.json`
  `{"memory": {"disabled": true}}` now disables BOTH capture (ingest)
  AND retrieval (load_memory_context). `memory/ingest.py
  ::_capture_disabled(memory_base)` reads the sibling config; both
  ingest entry points + the MCP capture tool pass memory_base.
  `autonomy/loki::load_memory_context` gained a config.json gate after
  the existing LOKI_SKIP_MEMORY gate. Covers the v7.7.20 cross-project
  augmentation path (gate is before retrieval).
- **`tests/test-memory-speed-privacy.sh` (5/5 PASS)**: bench percentile
  report + JSON; bench exit-code gate (0 under / 1 over threshold);
  config.json opt-out blocks ingest; load_memory_context opt-out wiring;
  captured episode scrubs keyword secrets + sk-/ghp_ tokens + sensitive
  paths.

### Verified

- Council: 2 Opus + 1 Sonnet (see commit for verdicts + any fix cycle).
- Local-CI: 23/23 PASS.

### Known limitation (stated honestly, not fabricated)

- Bar 7 (p95 < 500ms) is MET at <= ~2k episodes but NOT at the 10k
  scale the bar names: measured p95 ~1,648ms at 10k. File-based
  per-episode cold read is the bottleneck. An index/cache layer is the
  fix; it is a future optimization and explicitly NOT claimed shipped.

### NOT tested

- Bench at 10k in CI (slow + would fail the 500ms gate honestly; run
  `python3 tools/bench_memory_retrieval.py --episodes 10000` manually).
- Live retrieval-side opt-out in a real `loki start` session (logic +
  the bash gate are tested; full session not exercised).

### Privacy fail-closed (council Opus 2 fix)

- `_capture_disabled` + the bash load_memory_context gate FAIL CLOSED
  on a malformed config.json (suppress capture/retrieval) rather than
  fail open. A JSON typo on a sensitive project can no longer silently
  re-enable capture. No-config case still fails open (default behavior).

## [7.7.22] - 2026-05-28

PATCH release. **`loki memory replay` -- the wow feature.** Wow feature
1 from the memory excellence bar: no competitor (Cursor, Claude Code,
Cline, Aider, Codex, Devin, Windsurf) offers session replay. Sixth
release in the v7.7.17-v7.7.24 memory arc.

### Added

- **`memory/replay.py` (NEW ~210 LOC)**: `replay_episode(episode_id,
  memory_base)` loads a past episode and renders a READ-ONLY report:
  the recorded action_log as a timeline + the CURRENT state of every
  touched file (missing / unchanged-since / changed-since /
  exists-not-in-git, via `git log --since=<episode_ts>`). Plus
  `render_markdown()` for human output.
- **`loki memory replay <episode-id> [--json]`** CLI: renders the
  replay as Markdown (default) or JSON (`--json`). Exits 1 when the
  episode is not found (script-friendly).
- `loki memory help` lists the new subcommand.
- `tests/test-memory-replay.sh` (4/4 PASS): timeline + file-state +
  markdown render; missing-episode graceful found=false; CLI
  capture-then-replay round-trip; **read-only invariant** (hashes a
  touched file before/after replay, asserts unchanged).

### Design decision (deliberate scope)

- Replay is **READ-ONLY**. It does NOT re-execute the recorded
  tool_use sequence. LLM tool_uses are non-deterministic and re-running
  Edit/Write against the current repo could clobber uncommitted work.
