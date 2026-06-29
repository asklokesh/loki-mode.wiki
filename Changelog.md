# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.93.0] - 2026-06-29

### Dashboard fixes: sidebar rebalance, honest App Runner status, stable version

- **Sidebar rebalance**: the left sidebar is now clean navigation that breathes;
  the System Status panel + session controls move into a new COLLAPSIBLE right
  sidebar (remembered state; a 48px rail with a live connection dot when
  collapsed; a11y + responsive). This also fixes a real reachability bug where
  the tall status panel starved the left nav to ~88px, leaving only 2 of 16 tabs
  clickable - all 16 are now reachable.
- **App Runner honest status**: a skill/CLI-built app (no app-runner.json) was
  always reported "stopped" even while serving. The dashboard now probes the
  recorded port (real TCP connect, off the event loop) and reports running with
  the real URL ONLY when it genuinely answers - never fabricated; excludes the
  dashboard's own port and compose-owned detections; honest "stopped" when the
  port is not serving.
- **Stable version display**: the System Status version flipped between a stale
  per-project value (baked into a project's state file by whatever engine last
  built it) and the live version. All status paths now read the single live
  engine version, so it no longer flips.

## [7.92.0] - 2026-06-27

### Zero-friction adoption: fail-open preflight, honest failure diagnosis, CLI polish

First-run and error-diagnosis improvements so a new user gets unblocked fast and a
failed build explains itself, with every check fail-open and honest.

Added (first-run preflight, advisory):
- `validate_api_keys` now does a fast preflight before a build: git presence (a
  genuine hard requirement - the build inits a repo - so a missing git blocks with
  a copy-paste fix), plus ADVISORY node-version and provider-reachability checks
  that WARN and continue (never block a working user; the real call is the test).
  Opt out of the network probe with `LOKI_SKIP_NET_PREFLIGHT=1`.

Added (failure diagnosis):
- On any failed/empty iteration or a mid-run crash, the engine writes a classified
  `.loki/state/LAST_ERROR.json` ({iteration, error_class, brief, timestamp}),
  cleared at the start of every fresh run. `loki why` now surfaces it (text +
  `--json`) only when the current run actually failed - never beside a success.
- On any failed build exit, a one-line "run loki why" hint + a `.loki/NEXT_STEPS.txt`.
- Rate-limit waits now log the human wait/reset time (not a silent backoff) and
  write a best-effort `.loki/signals/RATE_LIMITED` record (forward-laid).

Added / changed (CLI + doctor):
- npm global-bin PATH guidance after a provider CLI install that isn't on PATH.
- Consistent first-run onboarding between bare `loki` and `loki help`; deprecated
  `run` demoted out of main help into `loki run --help`.
- Bash route now has the update-available nudge (parity with the Bun route),
  surfaced via `loki doctor`; friendlier unknown-command pointer + grouped
  "more commands" footer.
- `loki doctor` Python check reworded honestly: Python 3.12 is recommended for
  memory vector search; core memory and the rest of Loki work without it (WARN,
  not a hard fail).

## [7.91.1] - 2026-06-27

### Fix: green the CI shell suite (caveman moat-audit false positive)

The v7.91.0 fail-fast auth preflight added an error-message line that prints
`claude login` as a fix hint. The caveman moat-audit (`test-caveman-flags.sh`)
does a tree-wide scan for unsuppressed `claude` subcalls and matched that literal
string, failing the CI "Shell tests" job. Whitelisted `claude login` in the audit
(it is a user-instruction string, not a spawned subcall - same class as the
already-whitelisted `claude auth status` / `command -v claude`). No runtime
behavior change; all other v7.91.0 features intact.

## [7.91.0] - 2026-06-26

### Zero-friction adoption: per-build workspace + fail-fast auth + honest phase state

- **Per-build workspace param + workspace-scoped endpoints**: optional path-guarded
  `workspace` param on `/api/control/start` and workspace-scoped `/api/status`,
  `/api/cost`, `/api/proofs`, `/api/proofs/:id` (validated against the workspace-root
  allowlist, traversal-safe, deny-by-default), so a host can run and correlate a
  per-build proof by exact run_id. Proven: `proof.run_id == trust-run-id`.
- **Fail-fast auth preflight**: an expired Claude login used to pass the key-presence
  check and then 401 on the first call, leaving the build stalled at BOOTSTRAP with
  no clear cause. `validate_api_keys` now does a zero-network, zero-token local
  expiry check and stops immediately with a `claude login` fix. Fail-open on any
  unknown schema; opt out with `LOKI_SKIP_AUTH_PREFLIGHT=1`.
- **`loki doctor` expired-login warning**: mirrors the preflight so a user catches an
  expired login BEFORE starting a build.
- **Honest phase state**: `currentPhase` now advances BOOTSTRAP -> BUILDING ->
  COMPLETED (with a COMPLETED marker file), so the dashboard and reconciliation gate
  see real progress instead of a stuck "Planning".

## [7.90.2] - 2026-06-20

### Cleanup: remove dead keyboard-shortcut and theme-toggle markup

Follow-up to v7.90.1. The keyboard-shortcut help overlay markup + CSS and the
theme-toggle CSS rule were left behind when those features were removed; they were
never shown and never referenced. Deleted them so the dashboard carries no dead
shortcut/theme code. No user-visible change.

## [7.90.1] - 2026-06-20

### Dashboard polish: a calmer, more readable live view

Fixes from watching the live dashboard during a real build, all aimed at a
cleaner experience for whoever is watching:

- Markdown is now rendered as a formatted preview, not raw text. The Spec panel
  (your generated spec), the wiki sections, the How-to-Run / USAGE view, task
  descriptions, and handoff/escalation notes now show headings, lists, bold, and
  code blocks instead of literal #, **, and ``` markers. The renderer escapes its
  input first, so a spec or wiki body can never inject script.
- The model picker no longer slams shut. A background refresh used to re-render
  the dropdown out from under you mid-selection; it now stays open while you
  choose.
- Keyboard shortcuts are removed. Typing in any text box used to trigger
  app actions (switching tabs, toggling the theme); the dashboard no longer binds
  app-level hotkeys, so typing only types.
- Dark mode is removed; the dashboard is light-only. The previous dark palette
  looked worse and an OS dark preference no longer flips it.
- The dashboard no longer lingers after you stop your last run. When you press
  Stop and no other run is active, a dashboard that was auto-started with a run
  shuts itself down; a dashboard you started yourself with `loki dashboard` stays
  up and shows a clear "no active runs" note. It never tears down a dashboard that
  other running projects still need.

## [7.90.0] - 2026-06-20

### Proven PR: every PR Loki opens carries its own re-verifiable proof

When Loki opens a pull request, the PR body now includes an Evidence Receipt
summary so a reviewer does not have to take the agent on faith. The block shows
the honest verdict (VERIFIED / VERIFIED WITH GAPS / NOT VERIFIED), the key facts
(diff hash, tests, secure-gate result, cost), and a "verify this yourself" line:
`loki proof verify <id>` against the recorded base SHA. The receipt is rendered
by a single shared helper so every PR path Loki uses carries it consistently.

- Honest by construction: a green/VERIFIED claim appears only when the receipt's
  own headline is VERIFIED. The renderer never recomputes a verdict and never
  puts raw local state into a public PR body (it reads the redacted receipt).
- On by default when Loki opens or advises a PR; opt out with LOKI_PROVEN_PR=0.
  If a PR is already open, Loki leaves its body untouched and just logs a hint.
- Optional advisory status check (`loki: verified-completion`) maps the headline
