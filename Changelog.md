# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.5.26] - 2026-05-22

PATCH release. Phase J of the v7.5.18 -> v7.5.27 arc. Extracts the
PRICING table from `loki-ts/src/runner/budget.ts` (where it was
hardcoded inline) into a standalone rolling pricing file at
`loki-ts/data/model-pricing.json`. Updating pricing now requires only
a JSON edit + release, no code change. Generic model aliases
(opus/sonnet/haiku) were already used throughout invocation in Phase B
(v7.5.19) -- this release ships the corresponding rolling pricing
table that closes the loop.

### Added

- **`loki-ts/data/model-pricing.json`** (new). Canonical pricing
  source of truth. USD per 1M tokens. Contains: opus (5/25), sonnet
  (3/15), haiku (1/5), gpt-5.3-codex (1.5/12). `$schema_version: 1`,
  `_updated` timestamp, `_source` provenance hint.

### Changed

- **`loki-ts/src/runner/budget.ts`** -- `PRICING` constant now loads
  from `data/model-pricing.json` at module init via a new internal
  `_loadPricing()` function. Hardcoded `_FALLBACK_PRICING` preserved
  for the case where the JSON file is missing (broken install, bundle
  stripped). Any required alias missing from the JSON -> fall back to
  the hardcoded table. `PRICING` shape and exported type unchanged so
  no downstream code breaks.
- **`loki-ts/tests/runner/budget.test.ts`** -- new Phase J test
  asserts: (1) all 4 expected aliases load from the JSON, (2) values
  are positive numbers, (3) sonnet output:input ratio matches the
  documented 5x. 43/43 PASS (was 42/42, +1 new).

### Note on Phase H deferral

Phase H (Memory tool + context editing + compaction) was deferred --
CLI v2.1.148 does NOT expose `--enable-memory-tool`,
`--enable-context-editing`, or `--compaction` flags. Loki's memory
tooling is already operational via Phase D MCP bundling:
`mcp/server.py` exposes `loki_memory_retrieve` (line 523),
`loki_memory_store_pattern` (line 588), and `loki_consolidate_memory`
(line 973) -- Claude can call these via the existing `--mcp-config`
bundle. When/if the CLI ships dedicated memory + context-editing
flags, add `claudeFlagSupported` gates in `claude_flags.ts` and
`claude.sh::_loki_build_claude_auto_flags` mirroring the Phase E
pattern. See `feedback_claude_code_embed_plan.md` (Phase H Resume
Path) for details.

### Verified locally before commit

- `bash scripts/local-ci.sh` -- 21/21 PASS.
- `cd loki-ts && bun test ./tests/runner/budget.test.ts` -- 43/43 PASS
  (was 42/42, +1 new Phase J test).
- `cd loki-ts && bun run typecheck` -- clean.
- Manual smoke: deleted `loki-ts/data/model-pricing.json`, re-ran
  budget tests -- still pass via `_FALLBACK_PRICING`. Restored.

### NOT tested (honest disclosures)

- Bash route still uses hardcoded pricing values in
  `autonomy/run.sh:7867-7892` Python block (per the existing inline
  comment in budget.ts). Bash + Bun pricing drift is impossible as
  long as both sides remain at the same values, but the dual source
  of truth invites future drift. Eliminating bash-side hardcoded
  pricing is follow-up work (Phase J would have done this with bash
  reading the same JSON, but the bash Python block would need a JSON
  parse step that adds complexity for unclear gain on the bash path
  that is being deprecated in favor of Bun).
- No bash/Bun pricing parity test. The dual-source-of-truth concern
  above means a parity test would catch drift, but the test would
  need to assert all 4 alias values match across both sides. Trivial
  follow-up.

### Migration

- No action required. PRICING values are unchanged. The only
  difference is that they now load from a JSON file instead of being
  hardcoded in TypeScript. Users / scripts that read `PRICING` from
  the public TypeScript export continue to work without modification.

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
