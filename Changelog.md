# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.113.0] - 2026-07-02

### Wave-4 bug-hunt fixes (4 real, reproduced, RED/GREEN-tested)

- **Healing friction gate: two HIGH fail-open bugs closed** (trust-adjacent).
  The friction safety gate in `hook_pre_healing_modify` (`autonomy/hooks/migration-hooks.sh`)
  decides whether an autonomous healing edit may remove catalogued friction.
  Two independent fail-open holes let a removal through that should have been
  blocked: (A) type-coercion -- `safe_to_remove` was read with Python truthiness,
  so the JSON string `"false"` (truthy) wrongly cleared the block; (B)
  blacklist-only -- the gate blocked only the two labels `business_rule`/`unknown`,
  so any LLM-invented classification with `safe_to_remove:false` slipped past.
  Fix: strict-boolean whitelist -- `safe = (friction.get('safe_to_remove') is True)`
  then block unless explicitly cleared, regardless of classification label. Only
  a real JSON boolean `true` clears; strings, ints, null, and missing keys all
  block. Not over-blocking: the healing protocol's prescribed clearance path
  (`safe_to_remove:true`) is preserved, and heal-mode-off / non-matching frictions
  stay byte-identical no-ops. RED/GREEN test: `tests/test-healing-friction-gate.sh`
  (8/8; old gate allowed cases A and B, proven by reconstruction).
- **Dashboard task-detail modal no longer crashes on a non-array field.** In
  `loki-task-board.js` `_renderTaskDetailModal`, `acceptance_criteria` and
  `context_files` used `|| []` with no type guard, so a string value (truthy)
  reached `.map()` and threw "not a function", blanking the modal. Fix:
  `Array.isArray(...)` guards, matching the existing `notes`/`logs` pattern.
  Test: `dashboard-ui/tests/loki-task-board-modal-guard.node.test.mjs` (6/6;
  3/6 fail against pre-fix).
- **Memory retrieval no longer returns the same record twice.**
  `memory/retrieval.py` `_progressive_retrieve` emitted the same memory id in both
  the Layer-2 summary and Layer-3 detail passes. Fix: dedup by id, preferring the
  fuller record; records without an id are preserved. Test:
  `tests/test-memory-retrieval-wave6-bugs.py` (8/8).
- **Dashboard WebSocket leak on project switch fixed** (+ disconnect no longer
  defeated by async onclose). `loki-overview.js` / `loki-api-client.js`: adopting
  a new client on project switch left the old socket open; `disconnect()` fired
  `onclose` asynchronously which then re-opened via `_scheduleReconnect`. Fix:
  close the old client before adopting the new one; add an `_intentionalClose`
  flag so a deliberate disconnect is not reconnected. Test:
  `dashboard-ui/tests/loki-ws-leak-reconnect.node.test.mjs` (3/3).

All four independently reproduced and RED/GREEN-verified; council 3-of-3 APPROVE
(2 Opus + 1 Sonnet, reviewers ran the tests). No behavior change to any shipping
`loki` command; no trust core / evidence gate touched.

## [7.112.0] - 2026-07-02

### HLW-5: shareable "Verified by Loki" Evidence Receipt badge (now honest)

- **`loki proof share <id>` now actually prints the badge** it was documented
  to print in v7.100.0 (the CHANGELOG described it, but only the gist URL ever
  printed -- the badge was never implemented). After publishing, the share path
  now also prints a copy-paste markdown badge linked to the shared gist/hosted
  URL. New `loki proof badge <id>` subcommand prints the same badge without
  publishing (for pasting into a README/PR/post).
- **DISPLAY-ONLY, anti-fake-green.** The badge's color and text derive ONLY from
  the receipt's `honesty.headline`, read from the SAME redacted `proof.json` the
  share path uses: `VERIFIED` -> green "Verified by Loki", `VERIFIED WITH GAPS`
  -> amber "Verified with gaps", `NOT VERIFIED` -> red "Not verified". An absent,
  empty, or unrecognized headline prints an honest "no badge" note -- never a
  fabricated green. Green is reachable ONLY from the exact string `VERIFIED`.
  This is additive and does not touch the trust core or any evidence gate.
- Implemented on the Bun route (`loki-ts/src/commands/proof.ts`), the live route
  when bun is installed. The `LOKI_LEGACY_BASH=1` bash route ALSO prints a
  "Verified by Loki" share badge (autonomy/loki), so both routes carry the badge
  on `loki proof share`. Both render a VERIFIED headline GREEN; the routes differ
  only on the VERIFIED-WITH-GAPS color (bash orange, Bun yellow) and on message
  style (bash: lowercase message + shields static-v1 URL; Bun: "Verified by Loki"
  + shields badge-path, trimmed). What is Bun-only is the standalone
  `loki proof badge <id>` subcommand and the image-only rendering. The badge uses
  a shields.io static-badge image URL (external image host; no infra, no new
  dependency). RED/GREEN test: `loki-ts/tests/commands/proof_badge.test.ts`.

## [7.111.0] - 2026-07-02

### Trust-core fixes (bug-hunt wave 3) + honesty relabel of the proof non-forgeability claim

Wave-3 adversarial bug-hunt found two HIGH trust-core bugs and a CRITICAL honesty defect.
Each fix ships with a RED/GREEN regression test.

- FIX (HIGH, anti-sycophancy backstop was a silent no-op): in completion-council.sh the
  Devil's-Advocate veto on a unanimous COMPLETE was captured as multi-line stdout (log lines
  are echoed to stdout), so the exact-string compare `[ "$da_result" = "OVERRIDE_CONTINUE" ]`
  NEVER matched. A DA that found a real blocking issue was ignored and the council approved
  anyway. Now compares the LAST line (tail -n1), so the veto forces CONTINUE. Proven: OLD
  stops despite a real veto, NEW continues (tests/test-da-veto.sh 9/0).
- FIX (HIGH, Bun-route completion parity): the Bun runner's checkCompletionPromise ignored
  the .loki/signals/COMPLETION_REQUESTED fallback that the prompt tells the model to use. For
  degraded providers (Codex/Aider) that lack the MCP completion tool, that fallback is the ONLY
  completion signal, so completion-by-claim was fully broken on the Bun route for them; all
  providers wasted iterations. Now honored + consumed (both signals), matching bash.
- HONESTY (CRITICAL relabel, NOT a forgery fix): the proof rail claimed in shipped code that
  a green Evidence Receipt is "impossible to forge" / "a forger cannot turn green" /
  "non-forgeable". That is FALSE on the unsigned local path: a forger who rewrites the facts,
  flips the headline, and recomputes the hash passes proof-verify.py. All such claims are
  removed (dashboard/server.py, proof-verify.py, proof-generator.py, autonomy/loki, proof.ts,
  proof-pr.sh) and replaced with an accurate statement: the integrity hash proves
  bytes-unedited-since-hashing and the git diff is re-derived, but on the UNSIGNED path the
  generator is trusted; neutral non-forgeability requires the signed record (founder-gated).
  DEFENSE-IN-DEPTH added (honestly labeled): proof-verify.py now re-derives the headline from
  the recorded facts and reports headline_consistent + generator_trusted; an INCONSISTENT
  forgery (headline says VERIFIED but facts say not_run) is caught and ok=false. A CONSISTENT
  forger is NOT blocked (documented; needs the signed record). tests/test-proof-forgery-defense.sh 7/0.
- FIX (MED security): GitHub fine-grained PATs (github_pat_...) leaked into proof.json diffs;
  the redactor now masks them (tests/test-proof-pat-redaction.py).
- FIX (LOW): stale claude-opus-4-7 runtime fallbacks -> claude-opus-4-8 (providers/cline.sh,
  aider.sh); app-runner compose port-range parse now returns the first (published) port, not
  the last; docker-compose.yml healthcheck start-period -> start_period (was rejected by Compose).

## [7.110.0] - 2026-07-01

### Bug-hunt wave 2: dashboard 500-hardening, MCP lsp-proxy HTTP fix, provider flag fixes

An adversarial bug-hunt across dashboard, MCP, memory, CLI, and providers found reproduced
bugs; each fix ships with a regression test that fails on old code and passes on the fix.
The memory subsystem was audited and found sound (no reproducible bug).

- FIX (HIGH, dashboard resilience): GET /api/status, /api/tasks, and /api/budget returned
  HTTP 500 (uncaught AttributeError) when their backing JSON files (.loki/dashboard-state.json,
  .loki/metrics/budget.json) held a non-dict top level (a list/string/number from a partial or
  external write). One malformed/partial write blanked the whole dashboard. The most-polled
  endpoint (/api/status) crashed at a .get() on a non-dict. All affected readers now coerce a
  non-dict/non-list to an empty shape and degrade to a valid 200 payload. NOTE: this completes
  a class the v7.104.4 /api/tasks fix only partially closed (it guarded the "tasks" value but
  not a non-dict top-level state); that earlier "never 500s" claim was only partially accurate.
- FIX (MCP lsp-proxy HTTP transport crash): loki's lsp-proxy `--transport http` called
  FastMCP.run(transport='http', port=...) which raises TypeError/ValueError (no port kwarg, no
  'http' literal) - the same latent crash fixed for the main MCP server in v7.107.0, present in
  the sibling file. Now runs via the supported streamable-http path bound to 127.0.0.1.
- FIX (MED, provider web search): the codex `--search` flag was placed as an exec-subcommand
  flag, but codex 0.141.0 exposes it as a top-level flag, so LOKI_CODEX_WEB_SEARCH did not
  actually enable web search. Corrected the placement (verified against codex --help).
- FIX (LOW, stale model id): removed a hardcoded `claude-opus-4-7` fallback that does not exist
  in the model catalog; uses the current opus id.

Tests: tests/test-dashboard-json-guards.sh, tests/test-lsp-proxy-http.sh, tests/test-provider-flags.sh
(all new, RED/GREEN); existing test-verify (17) and test-provider-loader green.

Deferred (honest): a hardening of the v7.109.0 runtime-gate boot-log port scrape was designed
this cycle but a council review found the "probe-first" variant introduced a false-green on a
contended default port (a foreign listener on the guessed port could green a broken app). That
