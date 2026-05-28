# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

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
  `claude/hooks/loki-session-end.sh`. Idempotent (detects existing
  entry by command containing `loki-session-end.sh`); atomic tmp+rename;
  preserves all other settings.json keys. No-op under
  `LOKI_MEMORY_HOOK_DISABLED=true`. disable-hook removes by the same
  detection, idempotent on absent.
- `loki memory help` updated with the new subcommands.
- `tests/test-memory-wake-dead-code.sh` (9/9 PASS): crossproject CLI,
  graph dump, graph --export, graph rebuild write-path, rebuild
  idempotency, enable-hook verified-schema install + idempotent +
  settings preservation, disable-hook reverse, LOKI_MEMORY_HOOK_DISABLED
  honored, load_memory_context augmentation wiring.

### Verified

- Council: 2 Opus + 1 Sonnet unanimous APPROVE after 1 fix cycle.
  Opus 2 APPROVE (verified query_patterns/load_patterns signatures
  match -- the wake is real, not a swallowed no-op). Sonnet CONCERN on
  shellcheck SC2016 + stale help text -> both fixed. Opus 1 CONCERN on
  inert wake (write side had no caller) -> `graph rebuild` population
  path added + idempotency dedup fix -> re-review APPROVE.
- Local-CI: 23/23 PASS.

### Known boundaries (non-blocking, follow-up candidates)

- `graph rebuild` is manual / not auto-triggered post-consolidation.
  The full automatic chain (episode -> consolidate -> semantic pattern
  -> auto-rebuild -> graph) needs a hook or scheduler; deferred.
- enable-hook bakes an absolute path to loki-session-end.sh into
  settings.json. On npm/bun reinstall to a new versioned path the
  stored path goes stale and the hook silently fails; re-running
  enable-hook detects the OLD entry as already-installed and does NOT
  self-heal. Documented; follow-up to re-point stale entries.
- SessionEnd fires only on /clear (Claude Code limitation), not normal
  exits.

### NOT tested

- Real Claude Code SessionEnd firing the installed hook end-to-end.
- Cross-project augmentation surfacing real patterns in a live
  multi-project session (requires accumulated episodes + consolidation
  + rebuild; the wiring + population path are verified, the emergent
  behavior is not).

## [7.7.19] - 2026-05-28

PATCH release. Hotfix for a v7.7.18 capture wedge regression discovered
on real-user smoke from the npm package: the default Bun route did not
propagate stdin to the bash fall-through, so
`echo '{}' | loki memory ingest --from-stdin` silently failed unless
`LOKI_LEGACY_BASH=1` was set. Without this fix the capture wedge
primary CLI path was broken for 99% of users.

NOTE: this release is the hotfix-only ship. The "wake dead code" arc
originally planned for v7.7.19 (per ~/git/loki-plan/MEMORY-IMPROVEMENT-
PLAN-v7.7.17.md) slides to v7.7.20.

### Fixed

- `loki-ts/src/commands/memory.ts::runMemory` default-case fall-through:
  was using `run()` from `loki-ts/src/util/shell.ts` which spawns the
  bash subprocess without inheriting stdin. The shipped npm package
  always takes the Bun route by default, so piped JSON to
  `loki memory ingest --from-stdin` was lost. Now uses `Bun.spawn`
  directly with `stdin: "inherit"`, `stdout: "inherit"`, `stderr:
  "inherit"` so the bash subprocess sees the full pipe.
- Timeout cap (1h) preserved via direct `setTimeout` + `proc.kill("SIGKILL")`.

### Verified

- `tests/test-memory-capture-wedge.sh` 9/9 PASS including new Test 9
  (Bun route stdin propagation regression). The test pipes JSON via
  `BUN_FROM_SOURCE=1` so it exercises the actual default-route code
  path that was broken in v7.7.18.
- Real-user smoke: `bun install -g loki-mode@7.7.18` confirmed the
  bug pre-fix (json.loads on empty input); fix verified locally; will
  re-smoke post-v7.7.19 publish.

### NOT tested

- All OTHER bash fall-through commands in loki-ts/src/commands/memory.ts
  default case use the same fixed path. Other commands (provider,
  stats, etc.) that may have similar stdin issues NOT audited in this
  release; will sweep in a follow-up if needed.

## [7.7.18] - 2026-05-28

PATCH release. **Memory capture wedge -- the foundation unlock** for the
v7.7.17 through v7.7.23 memory improvement arc. Diagnosis at
~/git/loki-plan/MEMORY-DIAGNOSIS-2026-05-27.md root cause: `auto_capture_
episode` only fires inside `run_autonomous()` reached via `loki start
<prd>`. The 167 release sessions in 2026 happened in regular Claude
Code, never producing episodes. This release adds two voluntary
capture paths so EVERY developer session can populate `.loki/memory/`.

### Added

- **`memory/ingest.py` (NEW, ~440 LOC)**: two ingest entry points:
  - `ingest_from_claude_transcript(transcript_path, memory_base)` -> reads
    a Claude Code session transcript JSONL, extracts tool_use traces,
    produces an EpisodeTrace with populated action_log + files_read +
    files_modified. 50 MB file size cap + 50,000 entry cap so a
    runaway transcript cannot OOM the ingester (council fix Opus 2).
  - `ingest_from_summary(memory_base, goal, outcome, ...)` -> builds
    an episode from explicit fields (used by the MCP capture tool).
  - Secret scrubber + path-aware scrubber on every persisted string
    (mirrors v7.7.10 + v7.7.17; redacts `.aws/`, `.ssh/`, `.env*`,
    `id_rsa`, `credentials.json`, etc. with `[REDACTED:sensitive-*]`
    markers preserving directory context).
  - Honors `LOKI_MEMORY_CAPTURE_DISABLED=true` escape hatch.
