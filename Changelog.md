# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.36.0] - 2026-06-13

### Added
- `loki review --ultra` (issue #168): an explicit, opt-in, on-demand cloud
  multi-agent code review that wraps the upstream `claude ultrareview`
  subcommand. Paid cloud operation, billed by Anthropic, separate from local
  model spend. Strictly opt-in: the disclosure prints every time, an interactive
  TTY prompts with default NO, and a non-interactive shell without `--yes` (or
  `LOKI_ULTRAREVIEW=1`) refuses with exit 2 and makes zero cloud calls. Findings
  are advisory and do not block the completion gate. Capability-gated: if the
  installed claude lacks `ultrareview` it prints an honest upgrade note and
  exits. No dollar amount is shown (no price API exists); the disclosure states
  the cost class only.
- `loki plan` now states the trust moat (issue #166): a short, honest block
  ("Why this estimate is trustworthy") naming verified completion (the
  completion council blocks "done" without a real diff and green tests) and cost
  honesty (the quoted model is the model the run dispatches and the dashboard
  reports). Mirrored as a structured `moat` field in `loki plan --json`.
- `--allowedTools` positive allowlist for reviewer/adversarial/council subcalls
  (issue #167), opt-in via `LOKI_REVIEW_ALLOWLIST=1`, default OFF and
  byte-identical default argv on both routes. Complements the v7.33.0
  `--disallowedTools` denylist with a least-privilege read/inspect allowlist
  (Read, Grep, Glob, read-only git and shell). Deny-precedence verified against
  the live CLI and the Claude Code permissions docs, so allowlist and denylist
  ship together. Gated on CLI support.

### Fixed
- Non-git codebase signature hardening (issue #171): trees over the content
  budget (or file-count cap `LOKI_PRD_SIG_CONTENT_MAXFILES`, default 20000) now
  use a sampled head+tail content hash (`files-sampled:`) instead of the old
  content-blind `files-shallow:` listing, so most same-size edits on large
  non-git trees are detected and a stale generated PRD is no longer silently
  reused. Batched (xargs -0 -n 64) to avoid per-file fork cost. A stored
  pre-upgrade `files-shallow:` signature with a matching listing + count still
  decides reuse on the first post-upgrade run. Git projects unaffected. Residual
  honest gap (a same-size edit confined to the middle of a file larger than 8KB)
  documented in the signature docblock.
- Nightly parity-drift workflow (issue #173) now normalizes environment-only
  lines (disk space GB, the runtime-route block, the LOKI_LEGACY_BASH warning,
  dashboard pid, summary counts) before diffing the bash and Bun `doctor` output,
  matching the normalization already in scripts/local-ci.sh. This stops
  env-only false positives while still surfacing real route-logic divergence.

## [7.35.0] - 2026-06-12

### Added
- Dashboard: running-project chips in the sidebar are now clickable. Clicking
  a chip name focuses that project (the same path as the project dropdown),
  so switching apps is one click. The Stop button keeps its own handler;
  clicking the name never triggers Stop. The active project's chip is
  emphasized and is a no-op (already focused). Project names remain
  textContent-only (no HTML injection).

### Fixed
- Dashboard: switching projects (or refreshing) no longer resets the view to
  Overview. The active nav section is now URL-encoded as `#section=<id>` and
  restored on load (hash -> localStorage -> overview), so a project switch
  (which reloads the page) and a browser refresh both land on the SAME tab.
  Added a `hashchange` listener for back/forward + shared links; stale or
  invalid hashes fall back safely and can never blank the page.

## [7.34.1] - 2026-06-11

### Fixed
- `loki api start --help` (and `-h`) now short-circuit to the help text
  instead of being swallowed by the `--host`/`--port` parse loop and starting
  the dashboard server. `loki api --help` already worked; this covers the
  flag-after-subcommand case.
- README GitHub-stars badge: added `cacheSeconds=86400` so shields.io serves a
  cached count instead of leaking its rate-limit error ("UNABLE TO SELECT NEXT
  GITHUB TOKEN FROM POOL") into the badge when its shared GitHub token pool is
  exhausted.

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
