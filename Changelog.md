# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.7.3] - 2026-05-24

PATCH release. F-3 intelligent USAGE.md regeneration. The static prompt
template that was shipped in v7.6.0 ensures the in-loop agent writes
SOMETHING; this hook re-runs a cheap model call with the FINAL project
state to refine that output (or write it if missing).

### Added

- `_intelligent_usage_regen()` in `autonomy/run.sh`. Triggered right after
  COMPLETION PROMISE FULFILLED (before memory consolidation). Captures
  the final project file tree (max 30 files, 3 levels deep), the
  manifest contents (`package.json`, `requirements.txt`, `pyproject.toml`,
  `Cargo.toml`, `go.mod`, `composer.json`, `Gemfile`), and the last 10
  git commits, then calls Claude haiku with a focused prompt asking for
  a tailored USAGE.md with REAL command names (not generic placeholders).
  Cost: ~$0.01-0.05 per session. Best-effort: any failure (no provider,
  network, parse) returns silently without disrupting completion.
- Default-on per the "no user flag" mandate. Set `LOKI_INTELLIGENT_USAGE=0`
  to disable.

### Why this matters

The static template gets agents to write something; the regen captures
the ACTUAL stack -- e.g., if `package.json` has `"scripts": {"dev": "vite"}`,
the regenerated USAGE.md says `npm run dev` (not generic `npm start`).
This is the "model decides" pattern applied to the documentation surface.

### Verified

- `bash -n autonomy/run.sh` clean
- 23/23 local-ci PASS
- Function definition + dispatch hook syntactically correct
- Guard logic for missing `claude` binary verified (returns silently)

### NOT tested in this release

- End-to-end with a real loki start session followed by intelligent regen
  (would cost ~$1.50 + ~$0.05 in real provider calls; deferred to next
  user-test cycle)
- Sanity check on response shape (Markdown opening with `#`) tested
  with synthetic input but not against real haiku output

## [7.7.2] - 2026-05-24

PATCH release. B-5 fix: provider precedence is now documented and surfaced
in `loki status --json` so users can verify why a value was chosen.

### Added

- `loki status --json` and `loki status --json` (Bun route) both include
  a new `provider_source` field with values `"saved"`, `"env"`, or
  `"default"` indicating where the active provider came from.
- `loki provider <unknown>` help text now includes a "Precedence" section
  listing the 4-level resolution order: CLI flag > saved > env > default.
- `wiki/Providers.md` gains a "Provider precedence (v7.7.2)" section
  with the same table + a note that `loki status` shows the SAVED value,
  not env.

### Verified

- env-only -> `provider: codex, provider_source: env`
- saved + env -> `provider: cline, provider_source: saved` (saved wins)
- neither -> `provider: claude, provider_source: default`
- bash + Bun `loki status --json` byte-identical after the parity fix
- 23/23 local-ci PASS

### NOT tested in this release

- `loki start --provider NAME` (CLI flag) override case for
  `provider_source: "cli"` -- the CLI flag short-circuits the loki start
  flow before status emission, so this source value is currently
  unreachable from `loki status`. Documented but not surfaced. Will be
  wired in v7.7.3 when CLI flag context propagates to status.

## [7.7.1] - 2026-05-24

PATCH release. F-1 follow-up: USAGE.md surfaced in Dashboard UI.

### Added

- `GET /api/usage` endpoint on Dashboard server: returns the project's
  USAGE.md as JSON `{exists, content, path, size, mtime, truncated}`.
  Path-traversal hardened (resolves to PROJECT_ROOT/USAGE.md verbatim,
  no user-controlled path component). 256 KiB read cap; truncates with
  flag if larger.
- "How to Run (USAGE.md)" panel in Dashboard Insights section. Renders
  the markdown as preformatted text inside a styled panel, with file
  size + path + mtime metadata. Polls every 15s so a fresh USAGE.md
  appears within seconds of session completion.
- When USAGE.md is absent, panel shows clear placeholder text:
  "USAGE.md not generated yet. Loki writes it at the end of each session."

### Verified

- `curl /api/usage` returns `exists: false` when no USAGE.md exists
- `curl /api/usage` returns full content when USAGE.md present
- Dashboard rebuilt; "How to Run (USAGE.md)" + "usage-doc-panel" present
  3 times in static HTML (script + container + meta)
- 23/23 local-ci PASS

### NOT tested in this release

- Markdown rendering (panel shows preformatted text, not HTML-rendered
  markdown). Adding a markdown renderer would require shipping the
  `marked` library; preformatted is sufficient for v7.7.1.
- Purple Lab `/lab/api/usage` not added; Lab gets it via dashboard mount
  in v7.6.0+, so `<iframe>` to /lab/ inherits the surface implicitly
  but a dedicated tab in the Lab React UI is queued for v7.7.2.

## [7.7.0] - 2026-05-24

MINOR release. Intelligent LSP grounding for agents -- auto-spawned per
detected workspace language, exposed transparently as MCP tools. No env
var, no flag, no per-language config. Inspired by OpenCode's LSP design
(studied end-to-end before implementing).

### Added

**4 new agent-facing LSP tools** in `mcp/lsp_proxy.py`, exposed via the
auto-generated `.loki/mcp-config.json` (wired in v7.5.22 Phase D +
v7.5.24 Phase G; the new tools inherit that wiring):

- `lsp_check_exists(symbol, kind?, language?)`: cheap workspace symbol
  search returning `{exists, matches, samples, language, elapsed_ms}`.
  The single most useful grounding primitive -- agents should call this
  before writing any reference to a symbol they haven't already read.
  Optional `kind` filter (function, class, method, etc.).
- `lsp_get_diagnostics(file)`: returns LSP errors/warnings for a file
  (drains the LSP push-diagnostics buffer for that file with a short
  wait). Output: `{diagnostics, count_errors, count_warnings, language,
  elapsed_ms}`.
- `lsp_workspace_symbols(query, limit?, language?)`: fuzzy workspace
  symbol search. Use when an agent knows the concept but not the
  exact name. Returns up to N matches with kind, container, location.
- `lsp_find_definition_by_name(symbol, language?)`: name-based definition
  lookup (vs the existing position-based `lsp_go_to_definition`).
  Convenience wrapper: workspace_symbol -> first location.

