# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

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
- **MCP tool `loki_memory_capture_session_summary`** in `mcp/server.py`:
  agents call voluntarily at iteration close with goal + outcome +
  files_modified + files_read + tool_calls_summary. Returns
  `{"episode_path": "<path>"}` JSON.
- **CLI `loki memory ingest`** in `autonomy/loki`:
  - `loki memory ingest --from-claude-transcript <path>` reads a JSONL
    transcript and produces an Episode.
  - `loki memory ingest --from-stdin` accepts a JSON summary doc on
    stdin for shell-pipe integration.
- **Sample hook script `claude/hooks/loki-session-end.sh`** (MANUAL
  install): supports BOTH stdin JSON payload (`transcript_path` key,
  Claude Code's documented format) AND `$CLAUDE_TRANSCRIPT_PATH` env
  var fallback. Install instructions document the correct Claude Code
  schema `{matcher, hooks:[{type:"command", command}]}` for users who
  want zero-touch capture.

### Verified

- Council: 2 Opus + 1 Sonnet unanimous APPROVE after 1 fix cycle.
  Opus 1 CONCERN on hook command quoting + Sonnet APPROVE first pass
  + Opus 2 CONCERN on hook schema unverified + path-aware scrubber gap
  + transcript size cap missing -> all fixed -> Opus 1/2 re-review
  APPROVE.
- WebSearch empirically validated Opus 2's claim: Claude Code
  SessionEnd schema is `{matcher, hooks:[{type:"command",command:...}]}`,
  fires only on `/clear` (not normal exits), payload is JSON on stdin
  (not env var). The originally-planned `loki memory enable-hook`
  installer was REMOVED from v7.7.18 to avoid silently shipping a
  broken hook config. Deferred to v7.7.19 with proper schema.
- Test `tests/test-memory-capture-wedge.sh` 8/8 PASS:
  - ingest_from_summary writes episode with populated fields
  - ingest_from_claude_transcript extracts goal + files + action_log
  - LOKI_MEMORY_CAPTURE_DISABLED escape hatch blocks ingest
  - secret scrubber redacts sk- tokens + credential keywords
  - `loki memory ingest --from-stdin` CLI round-trip
  - path-aware scrub redacts .aws/.ssh/.env + keeps safe paths
  - transcript >50MB skipped with .errors.log entry
  - sample hook script supports both stdin JSON + env var formats
- Local-CI: 23/23 PASS first attempt.

### Deferred to v7.7.19

- `loki memory enable-hook` / `disable-hook` installer: deferred until
  the Claude Code SessionEnd schema is verified empirically against a
  real install. Users wanting zero-touch capture can manually install
  per the instructions in `claude/hooks/loki-session-end.sh`. The MCP
  tool + ingest CLI are the verified primary value for v7.7.18.

### NOT tested

- The sample hook script firing inside a real Claude Code SessionEnd
  event (the script is syntactically clean + locally tested in
  isolation; end-to-end with Claude Code's hook runner pending v7.7.19).
- Privacy scrub coverage beyond v7.7.10 + new path-aware redaction.
- Concurrency: two MCP capture calls firing simultaneously from
  different agents (storage layer uses atomic per-episode writes with
  unique IDs so collision is unlikely but not stress-tested).

## [7.7.17] - 2026-05-28

PATCH release. Memory subsystem observability. First release in the
v7.7.17 through v7.7.23 memory improvement arc (plan at
`~/git/loki-plan/MEMORY-IMPROVEMENT-PLAN-v7.7.17.md`). Foundation for
v7.7.18 capture wedge. Diagnosis at `~/git/loki-plan/MEMORY-DIAGNOSIS-
2026-05-27.md` flagged "silent-fail everywhere" as the top issue
masking any future memory regression. v7.7.17 surfaces those failures.

### Fixed

- `autonomy/run.sh::store_episode_trace` (line 8724),
  `auto_capture_episode` (line 9087), `run_memory_consolidation`
  (line 9136): replaced the silent-fail `except Exception: pass`
  pattern with explicit structured logging to
  `.loki/memory/.errors.log` via the new `memory.error_log` module.
  Log itself never raises (outer try/except guards even against
  module import failure of the logger).
- `loki doctor --json`: new `memory` field exposes
  `errors_log_path` + `recent_errors` (last 5) + `recent_error_count`
  + `status` (pass/warn). Bash + Bun routes emit byte-identical field
  values (council fix Opus 2: previously bash was relative path, Bun
  was absolute; locked in by test 9 parity assertion).

### Added

- `memory/error_log.py` (~155 LOC): structured error log helper.
  Tab-separated single-line records: `timestamp \\t function \\t
  error_class \\t message \\t traceback_snippet`. Rotates at 10 MB
  (current -> `.log.1`, shift `.log.1` -> `.log.2` -> `.log.3`, drop
  oldest). Tail-only read (last 64 KB) so an oversize log cannot OOM
  the doctor command (council fix Opus 2). Secret scrubber (council
  fix Opus 2): credential keywords (api_key/secret/password/token/
  private_key/credential/bearer) replaced with `[REDACTED]`; literal
  high-entropy token shapes (sk-, ghp_/ghs_, xox*, AIza, AKIA)
  redacted inline. Mirrors v7.7.10 USAGE.md regen scrubber.
- `tests/test-memory-error-log.sh` (9/9 PASS):
  - log_memory_error writes + read_recent_errors reads 2 records
  - log_memory_error never raises on unwriteable path
  - read_recent_errors returns [] when no log present
  - rotation fires at 10 MB threshold
  - bash doctor --json surfaces memory.recent_errors with seeded record
  - bun doctor --json same (bash/bun parity)
  - scrubber redacts sk- tokens + credential keywords before write
  - tail-only read finds last records in 5 MB+ file (no OOM)
  - bash + Bun emit identical errors_log_path string

### Verified

- Council: 2 Opus + 1 Sonnet unanimous APPROVE after 1 fix cycle.
  Opus 1 APPROVE first-pass. Opus 2 CONCERN on (a) doctor OOM risk,
  (b) path parity break, (c) missing secret scrubber -> all fixed
  with reproducer tests -> re-review APPROVE. Sonnet APPROVE first-pass.
- Local-CI: 23/23 PASS first attempt.
- Test 5/6 exercise the SHIPPED bash + Bun doctor surfaces against a
  seeded `.errors.log`.
