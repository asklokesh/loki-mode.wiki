# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.34.0] - 2026-06-11

### Added
- Claude session-id stamping (Phase 1, correlation-only): every run writes a
  deterministic per-run UUID (UUIDv5 of the trust-run-id) to
  `.loki/state/claude-session.json` and surfaces it as `claude_session_id` on
  the dashboard `/api/status`, so a run can be correlated with its Claude
  session. Opt-in `LOKI_SESSION_STAMP=1` additionally passes a distinct
  per-iteration `--session-id` to the main-loop Claude call (never to subcalls;
  never a pinned id across the run, so context is not accumulated). Default OFF
  keeps the Claude argv byte-identical to v7.33.0. Bash and Bun routes derive
  the same UUID byte-for-byte. Gated on CLI support.
- `LOKI_NO_SESSION_PERSIST=1` (opt-in, default OFF): passes
  `--no-session-persistence` so a run leaves no Claude session state on disk
  (useful for ephemeral/CI runs). Gated on CLI support.
- Both new env knobs documented in wiki/Environment-Variables.md;
  `claude_session_id` documented in wiki/API-Reference.md.

### Fixed
- CLI honesty: `loki config` help no longer advertises a nonexistent
  `config provider` subcommand; cold `loki status` tips now point at the
  canonical `loki analyze context show` / `loki analyze code overview`
  (instead of deprecated aliases that emitted a deprecation note); README.md
  and docs/INSTALLATION.md use the canonical command names
  (`loki modernize heal`, `loki analyze onboard`, `loki preview`,
  `loki api start`) with "was:" annotations.

## [7.33.0] - 2026-06-11

### Added
- Embedded three Claude Code 2.1.170 CLI flags, all default-on with env
  opt-outs and gated on CLI support (older `claude` degrades to no-op):
  - `--strict-mcp-config` (`LOKI_STRICT_MCP=0` to disable): added wherever
    Loki already passes an explicit `--mcp-config` bundle, so a run loads MCP
    servers only from that curated bundle (which includes your
    `~/.claude/mcp.json` overlay) and ignores all other MCP sources, keeping
    runs reproducible.
  - `--bare` (`LOKI_BARE_SUBCALLS=0` to disable): added to cheap,
    self-contained internal subcalls (USAGE generation, conflict resolution,
    bash-route reviewer/adversarial/council votes, the grill) for a faster,
    cheaper, cache-friendlier call. Never applied to the main RARV loop.
    Auth-gated: `--bare` reads Anthropic auth strictly from
    `ANTHROPIC_API_KEY`/`apiKeyHelper`, so Loki only enables it when one is
    present; subscription/OAuth logins run full-auth unchanged.
  - `--disallowedTools` (`LOKI_REVIEW_TOOL_GUARD=0` to disable): added to
    reviewer/adversarial/council subcalls denying Edit/Write/NotebookEdit and
    the git mutation forms (commit/reset/push/checkout/clean/rm/stash,
    including the `git -C`/`--git-dir`/`-c` flag-prefixed forms), so a review
    agent does not casually mutate the working tree. Read-only git stays
    allowed. A guardrail, not a sandbox.
- The three new env knobs are documented in `wiki/Environment-Variables.md`.

## [7.32.3] - 2026-06-10

### Fixed
- Non-git codebase signature was blind to same-size content edits (path+size
  pairs only), so a stale generated PRD could be silently reused with a false
  "codebase unchanged" disclosure. The files: signature now also streams file
  content through the hash (clone-stable, batched via xargs so cost scales
  with bytes, measured ~0.2s per 10k files). Trees over
  `LOKI_PRD_SIG_CONTENT_BUDGET` bytes (default 50MB, documented in
  wiki/Environment-Variables.md) fall back to the previous fast listing
  (`files-shallow:`), where the limitation is documented honestly.
- The one-time signature-format upgrade is invisible and honest: a stored
  old-format signature whose listing fields match decides reuse (no false
  "Codebase changed" disclosure, no spurious update cycle) and the persisted
  date is preserved. Corrupted or truncated stored signatures still fall to
  update, as before.
- Empty-tree signature no longer embeds a double-zero count.
- Git projects are unaffected (git status already detects all edits).

## [7.32.2] - 2026-06-10

### Fixed
- Generated-PRD reuse honesty (closes the four honest-behavior gaps in the
  v7.8.1 staleness-aware reuse): the reuse disclosure now names the date and
  the `--fresh-prd` lever; a hand-edited generated PRD is detected
  (`user_owned`) and used as-is with its own disclosure, never overwritten or
  re-baselined; the incremental-update path also discloses `--fresh-prd`;
  reuse runs make zero re-analysis provider calls (proven end-to-end by a
  stub suite: byte-identical PRD on run 2).
- `--fresh-prd` (the flag named in the runtime disclosure) is now documented
  in `loki start --help`, wiki/CLI-Reference.md, and
  wiki/Environment-Variables.md alongside its aliases (`--regen-prd`,
  `--regenerate-prd`, `--regen`, `LOKI_PRD_REGEN=1`).
- The interactive pre-run prompt now also mentions the hand-edited
  (use-as-is) outcome, matching actual behavior.

## [7.32.1] - 2026-06-10

### Fixed
- Release pipeline: the brew source asset is now built and attached at
  release CREATION. Releases in this repo are immutable, so the v7.32.0
  update-homebrew job failed with HTTP 422 trying to upload the asset after
  publish, leaving brew on the previous version. update-homebrew now
  downloads the published asset and hashes the exact bytes brew users will
  download (stronger integrity than hashing a locally rebuilt archive).
  npm, Docker, and the SDK channels published v7.32.0 normally; brew skips
  straight to v7.32.1.

## [7.32.0] - 2026-06-10

### Added
- CLI consolidation Phase B: `loki report kpis` is the canonical KPI command
  (old `loki kpis` kept as a working alias); `loki memory compound`,
  `loki analyze` (explain/onboard/code/context), and `loki modernize`
  (heal/migrate) nouns group their legacy commands under the alias contract:
  byte-identical stdout, exit parity, exactly one stderr deprecation pointer,
  suppressed under `--json`/`-q`/`--quiet` and positional machine formats
  (json/csv/timeline), zero side effects in clean directories.
- Homebrew now installs from a counted GitHub Release asset: the
  update-homebrew release job builds a `git archive` tarball, uploads it to
  the GitHub Release, and points the formula at it (sha256 of the same
  bytes), so brew installs appear in release download counts.
- `tests/test_dashboard_port_arg.py`: coverage for the v7.31 `--port`/`--host`
  argparse on direct `python -m dashboard.server` launches.

### Fixed
- Cost-honesty (task 568): on the stock session path the estimator and the
  dashboard now quote the model the runner actually dispatches (a `sonnet`
  session pin routes through the development tier to Opus; the quote said
  Sonnet and underquoted ~1.7x). `loki plan` output now names the model AND
  the lever that selected it. Demo cost quote corrected to the Opus truth.
- Tier-name session pins (`planning`/`development`/`fast`), documented in
  skills/model-selection.md, now resolve byte-faithfully across all three
  readers (run.sh dispatch, `loki plan` estimator, dashboard). run.sh folds
  miscased/padded pins (trim + lowercase). Session-pin parity matrix grown
  to 224 cells; dashboard endpoint tests 37/37.
- `loki report export json kpis` was hijacked by a flag-anywhere kpis scan;
  kpis routing now keys on the first non-flag token in all three layers
  (bash dispatch, bin/loki shim, Bun CLI) with byte-parity against main.
- `loki mcp` probe now resolves the server exactly like the launch exec
  (file-exec of mcp/server.py with PYTHONPATH from the user cwd), so probe
  and launch can no longer disagree under a decoy SDK; the runpy
  RuntimeWarning on launch is gone and MCP serverInfo reports the real
  loki-mode version.
- A backtick command substitution inside the `loki plan` estimator comment
  block executed a stray `claude --model` on every plan invocation,
  polluting stderr (plan suite 19/25). Fixed; `loki plan --json` now emits
