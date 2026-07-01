# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.105.0] - 2026-07-01

### Faster convergence: the completion council evaluates the moment work is claimed done

Measured from real build telemetry (docs/SPEED-DIAGNOSIS-2026-07-01.md): a build could be
verifiably done at iteration 1 (code reviews non-blocking, tests green, checklist complete)
yet keep running needless "next improvement" iterations, because the completion council was
only allowed to evaluate every `COUNCIL_CHECK_INTERVAL` (default 5) iterations. One observed
build ran 14 iterations for a job finished in ~1, growing from 19 to 26 tests it never needed.

- **An explicit completion claim now triggers an immediate council evaluation** instead of
  deferring to the 5-iteration interval. When the agent invokes `loki_complete_task` (or the
  `COMPLETION_REQUESTED` fallback signal), `council_should_stop` evaluates on that iteration.
  This is a SPEED win that INCREASES trust alignment: the loop stops as soon as work is
  verified-done, rather than grinding past it.

- **No verification was weakened.** The fix changes only WHEN the council evaluates, never
  WHETHER it must approve. `COUNCIL_MIN_ITERATIONS` (a claim before the minimum still does not
  stop), the hard checklist gate, the verified-completion evidence gate, the aggregate vote,
  and the devil's-advocate re-review all run unchanged. A premature or unearned claim is still
  rejected and the loop continues -- never a forced green. The normal N-iteration cadence is
  unchanged when no claim is present.

- The claim signal is the STRUCTURED one (`loki_complete_task` / `.loki/signals/
  COMPLETION_REQUESTED`), not the fuzzy log-grep the circuit breaker uses, so it fires only on
  a real, intentional completion claim.

- Regression coverage: `tests/test-council-convergence-on-claim.sh` extracts the real
  `council_should_stop` and drives the full truth table (claim off-interval evaluates now;
  no-claim cadence preserved; claim before MIN_ITERATIONS does NOT stop; file-signalled claim
  path). Proven RED on the pre-fix code, GREEN on the fix.

Honest scope note: this fixes convergence CORRECTNESS (the loop stops at verified-done),
proven by unit test. End-to-end wall-clock before/after on a fixed spec is tracked separately
(benchmarks/speed-benchmark.sh) and depends on a surviving long-build run; the fat-iteration
cost (a couple of disproportionately long iterations) is a distinct, still-open investigation.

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
