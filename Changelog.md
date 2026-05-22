# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.5.25] - 2026-05-22

PATCH release. Phase I of the v7.5.18 -> v7.5.27 arc. OpenRouter /
Ollama / any Anthropic-compatible endpoint routing via the existing
`ANTHROPIC_BASE_URL` env var convention. Loki already does NOT
intercept or strip this env var (Claude Code reads it natively); this
release adds the one missing piece: a `LOKI_MODEL_OVERRIDE` env that
lets the user specify the alt-provider's model name (e.g.
`anthropic/claude-3.5-sonnet` for OpenRouter, `qwen2.5-coder:32b` for
Ollama). Both bash and Bun routes honor the override; doctor warns
when an alt endpoint is set without an override.

### Added

- **`providers/claude.sh::resolve_model_for_tier`** -- after the
  existing tier resolution + LOKI_MAX_TIER ceiling, `LOKI_MODEL_OVERRIDE`
  wins ONLY when `ANTHROPIC_BASE_URL` is also set. This means
  Anthropic-native invocations (no BASE_URL) keep using
  opus/sonnet/haiku aliases unchanged, while alt-provider runs route to
  the user's chosen model.
- **`loki-ts/src/runner/providers.ts::claudeProvider`** -- mirror
  override in the Bun route. Same gate: BASE_URL AND OVERRIDE both set.
- **`loki-ts/src/commands/doctor.ts`** -- new "ANTHROPIC_BASE_URL"
  check in the API keys section. PASS when set; WARN when set without
  `LOKI_MODEL_OVERRIDE` (aliases may not resolve on alt-provider);
  PASS-with-detail when both set.
- **`tests/test-anthropic-base-url.sh`** (new, 9 assertions). Covers:
  no-override defaults preserved across 3 tiers, BASE_URL alone does
  not override (no risk of accidentally rerouting Anthropic-native),
  OVERRIDE alone (no BASE_URL) is ignored, both-set wins across 3
  tiers, Ollama-style local endpoint accepted.

### Verified locally before commit

- `bash scripts/local-ci.sh` -- 21/21 PASS.
- `bash tests/test-anthropic-base-url.sh` -- 9/9 PASS.
- `bash tests/test-claude-flags.sh` -- 29/29 PASS (no regression).
- `bash tests/test-voter-agents-json.sh` -- 17/17 PASS (no regression).
- `bash tests/test-mcp-config.sh` -- 16/16 PASS (no regression).
- `cd loki-ts && bun test ./tests/commands/doctor.test.ts` -- 34/34 PASS.
- `cd loki-ts && bun test ./tests/runner/providers.test.ts` -- 34/34 PASS
  (30 existing + 4 new Phase I Bun-route override-branch tests added
  per Opus #2 reviewer CONCERN). Covers: override wins when both env
  set, override alone (no BASE_URL) ignored, BASE_URL alone keeps
  alias, Ollama local endpoint.
- `cd loki-ts && bun run typecheck` clean.

### NOT tested (honest disclosures)

- Live OpenRouter invocation. Routing primitive (ANTHROPIC_BASE_URL +
  LOKI_MODEL_OVERRIDE) is unit-tested on BOTH bash and Bun routes;
  we have not yet run `claude --dangerously-skip-permissions --model
  <openrouter-id> -p ...` with ANTHROPIC_BASE_URL pointing at
  OpenRouter and observed a successful response. Deferred to first
  user-driven session.
- Live Ollama invocation (same as above; OpenRouter and Ollama share
  the same code path).
- Not tested against LiteLLM proxy.
- Not tested with custom auth headers (some alt-providers require
  additional `Authorization` header beyond `ANTHROPIC_API_KEY`).
- Not tested across every OpenRouter model (we test the routing
  primitive, not each downstream model's behavior).
- No bash/Bun cross-route parity test (e.g. assert both routes emit
  the same `--model <value>` for an identical env). Both routes are
  individually tested with the same env semantics, but a true parity
  test (like `tests/test-parity-mcp-config.sh`) is not in this
  release. The override gate logic is small (2 env vars, AND-gated)
  so drift risk is low; explicit parity test deferred to a follow-up.
- Doctor's new ANTHROPIC_BASE_URL section has no dedicated unit
  test in `tests/commands/doctor.test.ts`. The existing 34-test
  doctor suite still passes (no regression), but the new conditional
  branches (no env, env only, env + override) are only exercised by
  the manual smoke verification above. Adding 3 unit tests is
  trivial follow-up work.

### Migration

- No action required for users on Anthropic-native Claude. Behavior
  unchanged when `ANTHROPIC_BASE_URL` is unset.
- To route to OpenRouter:
  ```bash
  export ANTHROPIC_BASE_URL=https://openrouter.ai/api/v1
  export ANTHROPIC_API_KEY=<your-openrouter-key>
  export LOKI_MODEL_OVERRIDE=anthropic/claude-sonnet-4.5
  loki start ./prd.md
  ```
- To route to local Ollama (v0.14+):
  ```bash
  export ANTHROPIC_BASE_URL=http://localhost:11434/v1
  export ANTHROPIC_API_KEY=ollama
  export LOKI_MODEL_OVERRIDE=qwen2.5-coder:32b
  loki start ./prd.md
  ```
- `loki doctor` will report the configured endpoint + warn if
  `LOKI_MODEL_OVERRIDE` is missing.

## [7.5.24] - 2026-05-22

PATCH release. Phase G of the v7.5.18 -> v7.5.27 arc. LSP-backed MCP
proxy + subdirectory-scoped CLAUDE.md walker. When any supported
language server is on PATH (typescript-language-server, pylsp, gopls,
rust-analyzer), Loki auto-registers an `lsp-proxy` MCP server that
exposes `lsp_find_references`, `lsp_go_to_definition`, and
`lsp_symbol_at_position` tools. Subdir walker extends Phase F's
parent/member CLAUDE.md walker with ancestor-walk (root-to-leaf) up to
the nearest `.git/` directory. No new CLI subcommands. No new opt-in
env vars.

### Added

- **`mcp/lsp_proxy.py`** (new, 713 lines, stdlib-only). MCP server
  proxying LSP requests to language-specific binaries. Stdlib-only
  (no new pip deps): `json`, `subprocess`, `shutil`, `threading`,
  `os`, `pathlib`. LSP wire protocol implemented with proper
  Content-Length framing (per LSP spec, not line-delimited).
  - 3 MCP tools: `lsp_find_references`, `lsp_go_to_definition`,
    `lsp_symbol_at_position`.
  - 4 supported languages: TS/TSX/JS/JSX (typescript-language-server),
    Python (pylsp), Go (gopls), Rust (rust-analyzer).
  - Lazy spawn on first matching tool call, kept alive per session,
    3-stage shutdown (shutdown -> exit -> SIGTERM after 2s grace ->
    SIGKILL).
  - PIDs recorded at `.loki/lsp/pids.json` so `loki doctor` can reap
    stragglers.
  - `_NoopFastMCP` fallback so the module imports cleanly in test
    environments where the FastMCP SDK is absent; production launch
    surfaces the error explicitly.
- **`mcp/tests/test_lsp_proxy.py`** (new, 377 lines, 19 tests). 5
  test suites: LangMap+Detection, WireFraming, ToolDispatch,
  Cleanup, LSPClientShutdown. Uses fake LSP subprocesses for
  request/response framing verification.
- **`tests/test-lsp-proxy.sh`** (new, ~180 LOC, 9 assertions).
  Verifies LSP detection in the bash MCP-config helper, idempotent
  bundle rewrite, single `lsp-proxy` entry even when multiple LSPs
  detected.
- **`autonomy/lib/project-graph.sh`** extended with subdir walker
  (lines 503-660). New `_lpg_find_git_root` helper (ascends at most
  8 levels, stops at `$HOME` or first ancestor with `.git/`).
  `load_app_graph_context` now emits subdir layers root-to-leaf with
