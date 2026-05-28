# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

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
  The `--apply` re-execution mode is deferred to a future release with
  proper sandboxing + confirmation. Documented in the report's `mode`
  field and the CLI.

### Verified

- Council: 2 Opus + 1 Sonnet (verdicts: see commit). Read-only
  invariant test, git-argv-list (no shell injection; file path after
  `--` pathspec separator), 10s git timeout, graceful missing-episode +
  malformed-episode handling (top-level try/except).
- Local-CI: 23/23 PASS.

### NOT tested

- Replay of an episode with a very large action_log (rendering is
  unbounded; episodes are capped at 100 action_log entries by the
  v7.7.18 ingester so this is bounded in practice).
- `git log --since` behavior with a clock-skewed episode timestamp
  (best-effort; returns "exists-no-timestamp" on parse failure).

## [7.7.21] - 2026-05-28

PATCH release. Token economics UI (excellence bar 5). Fifth release in
the v7.7.17-v7.7.24 memory arc. Surfaces per-retrieval cost + cache hit
rate + top-accessed patterns in the dashboard + a normalized API.

### Fixed

- `/api/memory/economics` endpoint shape defect: the pre-v7.7.21
  fallback returned camelCase keys (`discoveryTokens`) that did NOT
  match the snake_case file (`metrics.discovery_tokens`). Now reads the
  file correctly, computes cache `hit_rate = cache_hits/(cache_hits+
  cache_misses)`, surfaces top-10 most-accessed episodes/semantic
  patterns (ranked by access_count then importance), returns normalized
  snake_case + backward-compat camelCase aliases + `raw` passthrough.

### Added

- Dashboard "Token Economics" tile in the Memory panel: hit rate %,
  total tokens, savings %, top-5 retrieved patterns. Auto-refreshes
  every 30s.
- `tests/test-memory-economics-endpoint.sh` (9/9 PASS).

### Security / robustness (council fixes)

- **Auth (Opus 2)**: `/api/memory/economics` now carries
  `Depends(auth.require_scope("read"))` matching sibling memory
  endpoints (was unauthenticated -- a regression-adjacent gap).
- **Symlink traversal (Opus 2)**: top-patterns scan replaced recursive
  glob with `os.walk(followlinks=False)` + realpath containment check
  (every candidate must resolve under `.loki/memory/`). Prevents a
  symlink under `episodic/` from exfiltrating outside JSON or
  amplifying a DoS via a symlink to a huge tree. Mirrors the sibling
  `get_skill` endpoint's containment. Test 9 plants a symlink to an
  outside high-access "LEAKED" episode and asserts it does NOT surface.
- **Scan bound (Opus 1)**: hard `MAX_SCAN=300` files-scanned cap per
  subdir applied DURING the walk (not just on surfaced results), so a
  large store + the 30s auto-refresh cannot make the request
  unboundedly slow.
- **XSS (Opus 1)**: dashboard tile builds the top-patterns list via DOM
  `textContent` (createElement + removeChild) instead of `innerHTML`
  single-char escape. Agent/PRD-derived summaries can no longer inject
  markup.

### Verified

- Council: 2 Opus + 1 Sonnet unanimous APPROVE after 1 fix cycle.
  Sonnet APPROVE first-pass. Opus 1 CONCERN (XSS + perf) -> fixed.
  Opus 2 CONCERN (auth + symlink) -> fixed. Re-review APPROVE.
- Local-CI: 23/23 PASS.

### NOT tested

- Live dashboard tile render in a browser (grep-verified in built
  index.html; Playwright not executed).
- setInterval teardown on SPA re-render (pre-existing pattern shared
  with loadUsage; minor leak, non-blocking).
- Real token_economics.json from a multi-iteration session (logic
  tested against seeded fixtures).

## [7.7.20] - 2026-05-28

PATCH release. Wakes previously-dead memory code + ships the SessionEnd
hook installer with the VERIFIED Claude Code schema (deferred from
v7.7.18). Fourth release in the v7.7.17 through v7.7.24 memory arc.

### Added

- **Cross-project knowledge graph woken** (diagnosis flagged
  `memory/knowledge_graph.py` + `cross_project.py` as ZERO-call-site
  dead code):
  - `autonomy/loki::load_memory_context` now augments local episodic
    retrieval with `OrganizationKnowledgeGraph.query_patterns(goal)`
    results under `output['cross_project']`. Best-effort, isolated in
    its own try/except so a failure never breaks the main retrieval.
    Opt out with `LOKI_SKIP_CROSS_PROJECT=true`.
  - `loki memory crossproject [--for <goal>]`: lists cross-project
    patterns matching a goal.
  - `loki memory graph [--export <path>]`: dumps/exports the org
    knowledge graph (read-only).
  - `loki memory graph rebuild`: the WRITE-side population path
    (council fix Opus 1). Mines `.loki/memory/semantic/*.json` across
    all discovered projects, dedups the union with existing patterns,
    truncate-rewrites the org graph. Idempotent (repeated runs do not
    accumulate duplicates -- council fix Opus 1). Without this the read
    side was an inert wake reading an always-empty graph.
- **`loki memory enable-hook` / `disable-hook`** (deferred from
  v7.7.18): installs a Claude Code SessionEnd hook using the VERIFIED
  schema `{matcher: "clear", hooks: [{type: "command", command}]}`
  (WebSearch-confirmed). Points at the shipped
