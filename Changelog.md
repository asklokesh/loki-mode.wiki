# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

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
  zero stderr bytes (25/25).
- Homebrew formula license corrected from MIT to BUSL-1.1 (honesty fix) and
  description updated.

### Changed
- `loki compound` help title reads the canonical `loki memory compound`
  (the alias keeps working with a pointer).
- scripts/local-ci.sh MCP handshake check launches the server in the shipped
  launcher form (file-exec + PYTHONPATH from a non-repo cwd) instead of
  `-m mcp.server` from the repo root.

## [7.31.0] - 2026-06-10

### Added
- Mid-flight model switching: change the model a live run uses from the
  dashboard (GET/POST /api/session/model + a model select in session
  controls). The switch applies at the next iteration boundary (each
  iteration spawns a fresh provider invocation) and to the current run only:
  a leftover override is cleared at fresh-run start. Server and runner share
  one normalization rule; invalid values are ignored with a warning.
- Claude Fable as a premium tier at its published $10/$50 per MTok (exactly
  2x Opus 4.8), in the model catalog, all pricing tables, and the Bun
  mirrors. LOKI_SESSION_MODEL=fable genuinely runs fable;
  LOKI_FABLE_ARCHITECT=1 routes only the first (architecture) iteration to
  fable and the estimate discloses it. Routing scope is evidence-based per
  Anthropic's model documentation; security review deliberately stays on
  Opus (fable refuses cyber content, and a refusal would break the council).
