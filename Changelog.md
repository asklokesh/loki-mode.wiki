# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.104.5] - 2026-07-01

### Fix: memory panel is correct and self-consistent on JSON-backed projects

Builds on the fix contributed in PR #178 by @iizotov (memory summary reporting 0
on a JSON-backed project) and closes the two gaps its review surfaced, plus the
same class of bug in the sibling endpoints.

- **`/api/memory/summary` no longer reports 0 on a JSON-backed project.** The
  SQLite fast path returned all-zero stats whenever the module imports even with
  no `.db` file, short-circuiting the JSON fallback. It now only trusts SQLite
  when it actually reports data, else falls through to the JSON counts (the core
  PR #178 fix). Episodes and skills are counted by recursing the dated
  subdirectories (`episodic/YYYY-MM-DD/*.json`, `skills/*/*.json`) instead of a
  flat glob that found nothing.

- **The summary count and the drill-in lists can no longer disagree.** PR #178
  fixed only `/api/memory/summary`; `/api/memory/episodes`, `/api/memory/skills`,
  the single-item lookups, and the JSON stats fallback still used a flat glob, so
  the panel showed a count of N but the list returned 0. All of them now go
  through two single-source-of-truth helpers, `_memory_episode_files()` and
  `_memory_skill_files()`, so the count and the list are always computed the same
  way. `.lock` files are ignored everywhere.

- **`latestDate` is the newest episode by recorded timestamp, not by filename.**
  The intra-day filename tiebreak is a hash, not a time, so a filename sort could
  report the wrong episode (observed hours off). The summary and the episodes
  list now select the newest by parsed `timestamp`, and an honest `null`/empty is
  preferred over a confidently-wrong value when no timestamp is readable.

- Verified against a real JSON-backed project (dated episodic subdirs, no `.db`):
  the summary count equals the episodes-list length and the reported latestDate
  matches the true maximum timestamp. Regression coverage:
  `tests/dashboard/test_memory_json_parity.py` (summary/episodes parity,
  summary/skills parity, timestamp-not-filename latestDate, `.lock` exclusion).

## [7.104.4] - 2026-07-01

### Fix: /api/tasks no longer 500s on a malformed dashboard-state.json

- **The task board never blanks out on a bad state file.** `dashboard-state.json`
  is user/agent-written and can be malformed or partially written. If its
  `tasks` value was not a dict, or a task group was not a list, or a group item
  was not a dict, `GET /api/tasks` raised an `AttributeError` (from
  `task_groups.get` / `task.get`) that the surrounding `(JSONDecodeError,
  KeyError)` handler did not catch, 500ing the request and blanking the whole
  board. The state-group reader now coerces defensively: a non-dict `tasks` is
  treated as empty, a non-list group is skipped, and a non-dict item is skipped,
  so a bad shape degrades to "skip that part" instead of a crash. The valid
  tasks still render. (The queue-file reader already had these guards; this
  closes the one remaining gap, found during the v7.104.3 task-list review.)

- Regression coverage: `tests/dashboard/test_tasks_malformed_state.py` (dict-not-
  list group, non-dict `tasks`, non-dict item), each proven to 500 on the old
  code and pass on the fix.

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
