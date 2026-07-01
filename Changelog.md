# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.104.3] - 2026-07-01

### Task list accuracy: honest, stable done column (no empty cards, no duplicates)

- **The dashboard "done" column now shows honest, populated iteration cards.**
  Previously, when an iteration finished, `track_iteration_complete()` (autonomy/run.sh)
  wrote a THIN completed marker (`{id, type, title: "Iteration N", status, exitCode,
  provider}`) with no description and no logs, and then deleted the RICH in-progress
  record - so completed iterations rendered as empty cards with only "Iteration N"
  and nothing inside. The completer now LIFTS the honest body (logs, `startedAt`) from
  the in-progress record before removing it, and writes an honest, iteration-scoped
  title ("Iteration N complete - <phase>" / "Iteration N failed (exit <code>)") plus a
  one-line description with the phase and duration. It deliberately does NOT reuse the
  borrowed PRD-story title from the in-progress record (that title is always the first
  pending story, so carrying it onto N done cards would have falsely implied that story
  was built N times - a fake-green the trust model forbids).

- **No more duplicate iteration cards.** The completer replaced a blind
  `data.append(...)` (which accumulated the same id across sub-runs - real data showed
  `iteration-1` five times) with an upsert-by-id, and now makes the completed/failed
  terminal state mutually exclusive per id (an id is removed from the other terminal
  file and from in-progress on completion).

- **`GET /api/tasks` deduplicates by id with a terminal-wins rule** (dashboard/server.py).
  The dashboard reads `dashboard-state.json` task groups first; against pre-fix or
  partially-written state the same id could appear in more than one column (observed:
  `iteration-13` in in-progress AND completed AND failed at once). The endpoint now
  keeps exactly one entry per id, preferring the terminal (done) record so a completed
  iteration no longer lingers in the in-progress/todo columns. Pending PRD-story ids and
  iteration ids never collide, so no task that is legitimately pending is dropped.

- Regression coverage: `tests/test-iteration-complete-accuracy.sh` (extracts and drives
  the real run.sh completer block - honest title, lifted logs, upsert, mutual exclusion)
  and `tests/dashboard/test_tasks_dedup.py` (terminal-wins dedup across columns).

## [7.104.2] - 2026-07-01

### Fix: native/Keychain Claude login no longer misread as "not logged in"

- **`loki start` no longer falsely blocks a genuinely logged-in user.** The auth
  preflight assumed the Claude Code OAuth login always lives in
  `~/.claude/.credentials.json`. That is false for the native Claude Code install
  (2.x on macOS), which stores the login in the macOS Keychain (service
  "Claude Code-credentials") and writes NO `.credentials.json`. A subscription
  user who was fully logged in was told "Claude Code is installed but not logged
  in -- the build would stall" and blocked from every build: the exact opposite
  of the zero-friction intent.

- **The preflight now asks the CLI's own local auth-status first.** A new
  `_loki_claude_login_state()` helper (autonomy/run.sh) prefers `claude auth
  status` (zero-network, ~0.2s, JSON `"loggedIn"`), which is authoritative for
  BOTH the file-based and the native/Keychain login, then falls back to the
  credentials file, then to a macOS Keychain existence check (existence only,
  never reading the secret, so it can never trigger a GUI keychain prompt that
  would hang a headless build). Critically it applies "inconclusive never
  false-fails" to auth: it hard-blocks ONLY on positive evidence of no login
  ("loggedout") or an expired token ("expired"); when the state cannot be proven
  ("unknown", e.g. an older CLI on a non-macOS box with no file) it fails OPEN
  and proceeds, so a real login is never blocked on uncertainty. `claude login`
  guidance and the `LOKI_SKIP_AUTH_PREFLIGHT=1` / `ANTHROPIC_API_KEY` opt-outs
  are unchanged.

- **A stale expired credentials file never overrides a live Keychain login.**
  The native install can leave a now-expired `~/.claude/.credentials.json` next
  to a valid Keychain login (it rotates the Keychain, not the file). The helper
  therefore checks the Keychain (a positive signal) BEFORE concluding "expired"
  from the file: a valid file -> logged in; else a Keychain entry -> logged in;
  only with neither is an expired file treated as genuinely expired. Genuine
  expiry (expired file, no Keychain) still returns "expired", so the 401-avoiding
  fast-fail is preserved.

- **`loki doctor` now affirmatively confirms the login, on BOTH the bash and Bun
  routes.** Both read `claude auth status`, so each shows "Claude CLI is logged in
  (subscription/OAuth login)" for a Keychain-backed login (previously the bash
  route fell through to a neutral "ANTHROPIC_API_KEY not set" line and the Bun
  route wrongly reported "login EXPIRED" for a Keychain login), warns on a genuine
  logged-out or expired state, and keeps the file-based expiry fallback for older
  CLIs. The bash<->Bun doctor output stays byte-identical (enforced by the
  bun-parity matrix).

- Regression coverage: `tests/test-claude-login-state.sh` extracts the real
  `_loki_claude_login_state()` helper from run.sh and drives every login state
  with fake `claude` AND `security` binaries on PATH (fully deterministic,
  independent of the machine's real login). The cases: auth-status logged in
  (no file); auth-status logged out; valid JSON with no explicit `loggedIn`
  boolean plus a valid file (must fall through to logged in, never a false hard
  block); valid file; expired file with no keychain (-> expired); expired file
  WITH a live keychain (-> logged in: the regression guard that a stale file
  never overrides a real Keychain login); keychain-only with no file; and the
  confident-logout path. Proves the exact user-reported scenario (logged in, no
  `.credentials.json`) no longer blocks.

## [7.104.1] - 2026-07-01

### Bun doctor checks Claude login (bash/Bun parity)

- **`loki doctor` (Bun route) now performs the Claude OAuth login check** that the
  bash route already had. Previously the Bun `doctor` only checked `ANTHROPIC_API_KEY`
  and never inspected the Claude login state, so on a machine with an expired Claude
  access token the two routes diverged (bash warned "login EXPIRED", Bun said nothing).
  The check is a zero-network read of `${CLAUDE_CONFIG_DIR:-~/.claude}/.credentials.json`
  comparing `claudeAiOauth.expiresAt` against now; it is byte-faithful with the bash
  output in every login state (expired -> WARN, absent/fresh -> the neutral line), so
  the two routes agree. Conservative by design (no refresh attempt, which needs a
  network call), matching run.sh's fail-fast build preflight. Proven parity across
  expired / absent / fresh credential fixtures.

## [7.104.0] - 2026-06-30

### Default execution model is now Claude Sonnet 5

- **Default execution model changed Opus -> Sonnet 5.** The planning and
  development tiers now default to `sonnet` (`providers/claude.sh`), which the
  Claude CLI resolves to the latest Sonnet (Claude Sonnet 5). Builds are cheaper
  (~40% less per token than Opus) and faster, at near-frontier intelligence. This
  affects every user's default `loki start`/`loki verify` run. Completion is still
  council-verified. To restore Opus execution: set
  `LOKI_CLAUDE_MODEL_DEVELOPMENT=opus` (and `_PLANNING=opus`), or pick Opus from
  the dashboard. We do NOT claim identical accuracy (no controlled study); the
  quality gates are unchanged, so if it passes it passes and if it does not Loki
  tells you why.
- **Opt-in strong advisor judge (`LOKI_ADVISOR_MODEL`).** The trust-gate code
  reviewers still run on the account default by default (unchanged behavior). Set
  `LOKI_ADVISOR_MODEL=opus` (or the dashboard "Advisor" toggle) to pin the
  reviewers to a stronger, consistent Opus judge. `haiku|sonnet|opus` are honored;
  `fable` is refused (its safety classifiers can end a review turn with a refusal
  and break the council gate). Mirrored on both the bash and Bun routes.
- **Dashboard model selection.** A start-time model selector (Haiku / Sonnet /
  Opus, default Sonnet 5) and a mid-run switcher (applies at the next iteration)
  are available in the dashboard. The mid-run hot-switch was already supported by
  the engine (`.loki/state/model-override`, read each iteration); this exposes it
  in the UI. An explicit Opus pick dispatches Opus on every iteration.
- **opus session-pin fix.** With the Sonnet default, a `LOKI_SESSION_MODEL=opus`
  pin previously routed through the (now-Sonnet) planning tier and silently
  dispatched Sonnet. It now dispatches Opus on every iteration (still clamped by
  `LOKI_MAX_TIER`, so an operator cost ceiling still binds). Fixed consistently in
  the runner, the `loki plan` estimator, and the dashboard, and locked by the
  session-pin parity matrix.
- **Model catalog + pricing corrections.** `providers/model_catalog.json` refreshed
