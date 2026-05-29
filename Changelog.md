# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.7.34] - 2026-05-29

PATCH release. Stop now actually stops the autonomous AGENT, not just the
orchestrator. This is the real fix for the recurring "dashboard says STOPPED
but the terminal keeps running and editing files" report.

### Fixed

- **The autonomous agent kept running after Stop.** `loki start` runs an
  orchestrator (`/tmp/loki-run-*.sh`) that spawns the provider agent
  (`claude`/`codex`/`aider`) as a child. Stop signaled only the orchestrator
  pid; when the orchestrator died (especially on SIGKILL, which skips its
  cleanup trap) the agent CHILD reparented to init (PPID 1) and kept iterating.
  v7.7.33's cwd reaper only matched `loki-run-*.sh`, never the agent, so the
  agent survived. Root-caused on a live session (agent PID alive, PPID=1,
  cwd=project, still editing).
- **Fix: process-group teardown.** A NON-interactive runner (script, CI, or
  background `loki start`) is now launched as a session / process-group leader
  (via `setsid`, or perl/python `setsid` on macOS which has no `setsid` binary),
  so the orchestrator, the agent, and all monitors share ONE dedicated process
  group whose pgid is recorded at `.loki/loki.pgid`. All three stop paths
  (`loki stop`, `POST /api/control/stop`, `POST /api/running-projects/stop`)
  signal the whole group (`kill -- -PGID` / `os.killpg`): SIGTERM, wait, then
  SIGKILL, so the agent dies atomically with the orchestrator, no orphan window,
  even if it ignores SIGTERM. Verified end-to-end: a SIGTERM-ignoring agent
  child sharing the group is reaped by Stop.
- **Interactive `loki start` keeps Ctrl+C.** Creating a new session detaches the
  controlling terminal, which would break the terminal Ctrl+C pause/exit UX. So
  an INTERACTIVE foreground `loki start` is NOT group-launched (it keeps its
  tty); for that case stop relies on the agent sweep below rather than a group
  kill (a group kill on a shared shell group could kill the user's shell). Use
  `LOKI_FORCE_NEW_SESSION=1` to force group mode, `LOKI_NO_NEW_SESSION=1` to
  disable it.
- **Backstop for already-orphaned agents.** The dashboard reaper now also
  matches the agent by a stable `[LOKI-AUTONOMY-AGENT]` sentinel (the first
  line of the agent's appended system prompt) combined with the cwd scope, so
  agents orphaned by a pre-v7.7.34 session are cleaned up too. An interactive
  provider session never carries the sentinel, so it is never touched.

### Safety / scope

- Strict per-project isolation preserved: the pgid is per-project and the
  sentinel sweep is cwd-scoped, so stopping one project never touches another
  folder's run or the user's interactive sessions.
- Suicide + collateral guards: a group kill refuses an empty/0/1/own-group
  pgid, and if a protected pid (the dashboard or app-runner registered under
  `.loki/pids`) shares the target group, it falls back to per-pid kills that
  spare the protected pids rather than blasting the whole group.

## [7.7.33] - 2026-05-29

PATCH release. Makes the dashboard Stop button actually stop the session.

### Fixed

- **Dashboard Stop reported "stopped" while the orchestrator kept running.**
  `/api/control/stop` (and the per-project `/api/running-projects/stop`) only
  sent SIGTERM to the pid in `loki.pid`. When that pid was stale (a crashed or
  restarted session can leave an orphaned `loki-run-*.sh` reparented to init
  under a NEW pid), the kill was a no-op, yet the endpoint hit its
  "process already gone" path and reported success, so the dashboard showed
  STOPPED while the terminal kept iterating. Both stop endpoints now also reap
  the actual orchestrator process(es) whose working directory IS the target
  project's directory (the orchestrator temp-script name carries no project
  identity, but its CWD reliably does), and report stopped only after verifying
  no orchestrator for that project survives. A zombie/defunct process counts as
  gone. Reproduced and verified against a live session with a stale `loki.pid`.
- The orchestrator sweep is strictly scoped by CWD to the targeted project, so
  stopping one project never reaps another folder's runner (same discipline as
  the v7.7.30 folder-scoped `loki stop`). Linux reads `/proc/<pid>/cwd`;
  macOS/BSD falls back to `lsof`.

## [7.7.32] - 2026-05-29

PATCH release. Fixes the dashboard task-detail modal showing only the title
(no description, acceptance criteria, or logs).

### Fixed

- **The task-detail modal rendered only the title and a type tag.** When the
  dashboard served tasks from `dashboard-state.json` (the source for a live
  `loki start` session), `/api/tasks` read the task description from
  `payload.description` and dropped every enrichment field. But `run.sh` writes
  `description`, `acceptance_criteria`, `notes`, `logs`, `provider`, and
  `startedAt` at the TOP LEVEL of the task object, so the description came back
  empty and the modal had nothing to show. The richer queue-file path was also
  skipped because the stripped entry claimed the task id first. `/api/tasks`
  now reads enrichment from the top level (with a `payload.*` fallback for
  legacy entries) and passes through `acceptance_criteria`, `notes`, `logs`,
  `provider`, `startedAt`, and friends. The modal already renders these
  sections; it was being starved of data. Verified against a live session: the
  iteration task's modal now shows its description, 4 acceptance criteria, and
  logs.

## [7.7.31] - 2026-05-29

PATCH release. Makes the dashboard Stop button (and `loki stop`) take effect
within ~1s instead of up to 60s, stops a dead session from showing as
"running" in the switcher, and fixes the autonomous agent refusing to do work
because it read the user's global CLAUDE.md.

### Fixed

- **Dashboard Stop button (and `loki stop`) did not stop execution
  promptly.** The inter-iteration countdown slept in 10s chunks (60s for long
  waits) and never checked the STOP file, and bash deferred the Stop endpoint's
  SIGTERM until the current sleep chunk finished. So a Stop issued during the
  wait did nothing for up to 60s, and the app the runner had started kept
  logging the whole time. The countdown now ticks every 1s and checks the
  STOP/PAUSE signal on every tick, so Stop and SIGTERM take effect within ~1s.
  Reproduced and verified.
- **A dead session showed as "running" in the multi-project switcher.**
  `/api/running-projects` fell back to `session.json` status when a recorded
  pid was dead, so a hard-killed or crashed session whose `session.json` still
  said "running" stayed green and the Stop button targeted a dead pid. A
  recorded-but-dead pid is now authoritative; the `session.json` fallback only
  applies to legacy sessions that never recorded a pid.
- **The autonomous agent refused to work and exited in ~30s.** When `loki
  start` spawned the Claude provider, the agent read the user's global
  `~/.claude/CLAUDE.md` (rules like "always ask for clarification", "never
  commit without permission"), judged it to conflict with Loki's "never ask,
  never stop" prompt (which was only a user-message instruction, lower
  precedence), called AskUserQuestion, and exited having done nothing. Loki now
  passes `--append-system-prompt` with an authorization + precedence override
  so the loki_system instructions win for the authorized autonomous session.
  An appended system prompt outranks CLAUDE.md memory (verified empirically:
  with a conflicting CLAUDE.md, the agent refused without the flag and proceeded
  with it). Default-on; opt out with `LOKI_AUTONOMY_OVERRIDE=off`. Loki never
  edits the user's CLAUDE.md. Applied on both the bash and Bun routes (override
  text kept byte-identical between `providers/claude.sh` and
  `loki-ts/src/providers/claude_flags.ts`). The override is deliberately
  narrow: it does not relax any safety rule, it keeps git checkpoints local
  only (never push/force-push) and staged by explicit path (never `git add
  -A`), and it leaves destructive or irreversible actions (deleting data,
  dropping databases, publishing, rotating secrets, touching production) out of
  scope. Note: with the override on, `loki start` will make local atomic git
  checkpoints in the target repo as it works (this is Loki's existing RALPH
  checkpoint behavior, now unblocked); it never pushes. Council voter agents do
  NOT receive the override, so reviewers keep their ability to raise CONCERN or
