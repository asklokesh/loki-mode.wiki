# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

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
  compared to reality: a contradicted expectation -> High finding (BLOCKED); a
  dropped/unexecuted one -> Medium finding (CONCERNS); an unevaluable one ->
  inconclusive -> CONCERNS (never a false VERIFIED). The ledger hash is embedded in
  evidence.json so an edited-after-the-fact expectation is detectable.
- SCOPE (honest, PARTIAL): this ships the WRITE library/CLI + the verify-time
  READ/COMPARE + tamper-hash embedding, with a full test suite. The run-loop wiring
  that auto-writes predictions before each act, and deriving "observed" from real
  execution (the strong reality-anchor that would make tamper-evidence adversary-proof
  rather than casual-edit-proof), are tracked follow-ups. Opt-out:
  LOKI_EXPECTATION_LEDGER=0. Absent ledger -> byte-identical to before.
- Coverage: tests/test-expectation-ledger.sh (15 cases): met/contradicted/dropped/
  unevaluable, tamper detection, canonical parity with proof-generator, absent-ledger
  byte-identity, and opt-out.

## [7.107.0] - 2026-07-01

### Hardening + latent crash fix: loki mcp --transport http (loopback bind + optional bearer auth)

The HTTP transport path for `loki mcp --transport http` was fixed and hardened.

- FIX (latent crash): the previous `mcp.run(transport='http', port=...)` call could never
  work: FastMCP's run() has no 'http' transport literal (only stdio/sse/streamable-http) and
  takes no port keyword, so the http branch raised TypeError/ValueError. The command now runs
  via a supported path (streamable_http_app served by uvicorn), so `loki mcp --transport http`
  actually starts.
- HARDENING (explicit loopback bind): the server binds 127.0.0.1 explicitly (never an implicit
  default, never 0.0.0.0), so a future SDK default change cannot silently widen the bind.
- HARDENING (optional bearer auth): when LOKI_MCP_AUTH_TOKEN is set, every HTTP request must
  carry a matching `Authorization: Bearer <token>` or it is rejected 401 (constant-time compare
  via hmac.compare_digest, with WWW-Authenticate: Bearer). When the env var is unset or empty,
  NO auth middleware is installed, so the request path is the plain unauthenticated behavior.
- The default stdio transport path is untouched.
- Coverage: tests/mcp/test_http_auth.py (6 tests) + tests/test-mcp-http-auth.sh (boots a real
  server, verifies the 127.0.0.1 bind via lsof and the full no-bearer/wrong-bearer/correct-bearer/
  token-unset 401/200 matrix, including a real MCP initialize handshake that proves the middleware
  does not break the Streamable-HTTP lifespan/session manager).

## [7.106.0] - 2026-07-01

### Accuracy: reverse-classical test provenance (a green test suite must actually prove the change)

The strongest completion signal is "tests pass" -- but a test written to pass proves nothing.
Adopting the FrontierCode insight (grade like a tech lead, not a CI): a NEW test only counts as
affirmative evidence if it FAILS on the pre-change base and PASSES on HEAD. Tests that pass on
both are tautological.

- In council_evidence_gate, when a green test suite is an affirmative candidate (it ran and
  passed) and the run has a resolvable base (_LOKI_RUN_START_SHA), loki now runs the run's
  NEW/CHANGED test files against the base in an ISOLATED git worktree (never touching the live
  tree). If the full suite passes on the OLD code too, the new tests added no failing signal =
  tautological, and the test signal is DOWNGRADED from affirmative to inconclusive.
- SAFETY (the invariant, verified end-to-end): this can only DOWNGRADE unearned affirmative to
  inconclusive. It NEVER fabricates a "confirmed" (a base-suite failure is not attributed to the
  new test -> treated as unknown/no-op, never a false-positive), and inconclusive is pass-through
  so it NEVER blocks. A legitimate refactor whose regression test passes on base too, with a
  non-empty diff, still completes (proven by driving the real gate). No-op on greenfield (no base
  or no test files) and when LOKI_TEST_PROVENANCE=0.
- LIVENESS: the base run is always bounded (timeout 300s). If no timeout binary is on PATH
  (stock macOS without coreutils), the base suite is NOT run unbounded -- provenance skips and
  returns unknown (a safe no-op), so a hanging base suite can never stall the completion-time
  evidence gate. This can never cause false-green or false-block.
- SCOPE (honest): the base worktree is a bare checkout with no dependency install, so in practice
  the check fires for in-repo test runners (e.g. pytest against repo sources); ecosystems that
  need an install step on base map to unknown -> safe no-op. Coverage grows as the base-materialize
  step gains optional dep provisioning.
- Records the provenance verdict to .loki/state/test-provenance.json + a trust event.
- Adversarial regression coverage: tests/test-test-provenance-gate.sh covers a genuine fix
  (fails-on-base), a tautological test (downgraded), a broken-import base failure (harmless
  unknown, not a fabricated confirmed), a refactor that must still complete (real gate pass-
  through), the no-timeout-binary liveness path (base run skipped), and the greenfield/opt-out
  no-ops.
