# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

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
change was dropped rather than shipped; the v7.109.0 scrape-first behavior remains, and the
correct scrape-with-strict-bind-anchor redesign is tracked as a follow-up.

## [7.109.0] - 2026-07-01

### Bug-hunt-and-fix wave 1: 5 reproduced bugs fixed (false-RED elimination + rate-limit correctness)

An adversarial bug-hunt across the completion council, verify gates, and RARV loop found
5 real, reproduced bugs. All were verified with a concrete repro before fixing, and each
fix ships with a regression test. Measurable adoption/UX impact (these were friction, not
safety holes - none was a false-VERIFIED / fake-green; the trust core was confirmed sound):

- FIX (HIGH, runtime gate false-RED on CLIs/libraries): the runtime boot gate's HTTP-signal
  source scan matched a `.listen(`/`createServer(` in a test/example/dist file, so a plain
  CLI or library that ships a `start` script plus an integration test that spins an ephemeral
  server was wrongly detected as a bootable HTTP app, booted, timed out, and got a false
  boot-failure that dropped the verdict from VERIFIED. Now excludes test/tests/__tests__/
  examples/dist/build/spec and requires a stronger signal. Impact: any project with an
  integration test no longer false-blocks.
- FIX (HIGH, runtime gate false-RED on Vite/SvelteKit): detection recognized vite/sveltekit/
  nuxt but the port default-map sent the probe to 3000 while those dev servers bind 5173 and
  ignore PORT, so the gate reported a boot failure while the server was actually up. Now the
  gate scrapes the actually-bound URL/port from the boot log and probes that. Impact: modern
  frontend projects on non-3000 ports no longer false-block.
- FIX (MEDIUM, runtime gate port leak): teardown reclaimed only the detected port, so a
  daemonized server that bound a different port left an orphan holding the port. Now kills the
  process group and reclaims the actually-bound port. Impact: no leaked servers/ports.
- FIX (MEDIUM, phantom completion claim): check_task_completion_signal consumed only the
  active completion-signal file, orphaning the coexisting fallback (COMPLETION_REQUESTED),
  which then read as a phantom claim on later iterations and forced a full completion-council
  evaluation every iteration instead of at the interval. Now consumes both. Impact: no phantom
  claims; council evaluation returns to the intended cadence (cost/time saving).
- FIX (MEDIUM, rate-limit reset discarded): parse_claude_reset_time computed seconds with bare
  arithmetic on zero-padded clock values, so 08/09 (invalid octal) crashed the calculation and
  silently discarded the real Claude rate-limit reset wait during roughly 14% of clock windows,
  falling back to a too-short generic backoff that retried against a still-limited API. Now
  forces base-10. Impact: correct reset waits, fewer wasted rate-limited retries.

## [7.108.0] - 2026-07-01

### Accuracy: two additive verification gates (runtime boot smoke + annotate-before-act ledger)

Two independent, fail-open additions to the verification layer. Both are strictly
additive: on the common path (no app to boot, no expectation ledger present) verify
output is byte-identical to before, so neither can regress an existing run.

Runtime boot smoke gate (loki verify) -- "it actually runs":
- A new runtime gate detects an app's start command, boots it bounded by a timeout,
  probes a health/root path, records the HTTP status + a reproducible runtime.json
  artifact (and a playwright screenshot when available), and tears the app down.
- 5xx (server error) or no-answer for a detected app -> High finding -> NOT VERIFIED.
  A detected app that cannot be booted safely (no timeout binary) -> inconclusive ->
  CONCERNS (never an unbounded boot / hang; mirrors the v7.106.0 liveness discipline).
- FALSE-POSITIVE GUARD: a project is only treated as a bootable HTTP app when there is
  a POSITIVE HTTP signal -- a web-framework/server dependency, or a listen()/
  createServer()/serve() call in source. A plain CLI or library that ships a
  conventional "start"/"dev" script (e.g. "start":"node cli.js", "dev":"tsc --watch")
  is NOT booted and emits no gate row, so it never gets a false-RED block.
- Opt-out: LOKI_RUNTIME_GATE=0. Boot timeout / health path configurable
  (LOKI_RUNTIME_BOOT_TIMEOUT, LOKI_RUNTIME_HEALTH_PATH).
- KNOWN LIMITATION (honest): the probe trusts whatever answers on the resolved port,
  so on a local machine with a pre-existing server on that port a failed boot could
  read as green. Clean in CI; a follow-up will confirm the boot PID owns the listener.
- Coverage: tests/test-runtime-gate.sh (14 cases): boot-pass, boot-fail->BLOCKED,
  library byte-identity, default-port PORT-export, Node-CLI false-RED discriminator,
  and real-server-still-detected.

Annotate-before-act expectation ledger (loki verify):
- A tamper-evident ledger of EXPECTED observable outcomes can be sealed before
  verification (.loki/expectations/<iter>.json), canonicalized + sha256-hashed the
  SAME way proof-generator.py hashes proof.json. At verify time each expectation is
