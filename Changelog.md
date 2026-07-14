# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## v7.129.3

### Fixed: code_review gate on oversized / tracked-but-gitignored diffs

A client hit the code_review quality gate returning NO_OUTPUT from all reviewers.
Root cause: a directory (916 files / 11MB) was git-TRACKED before being added to
`.gitignore`. Git keeps tracking files committed before the ignore rule, so the
gate's throwaway-index `git add -A` staged the dir and it bloated every reviewer
prompt past the model's limit, forcing empty output. The gate correctly BLOCKED
(all-NO_OUTPUT is treated as INCONCLUSIVE, never a fake PASS), but the block was
opaque -- no size, no cause. Three fixes (all in `run_code_review`):

- **Filter tracked-but-gitignored paths from the review diff.** The gate now
  computes the tracked files the target repo's `.gitignore` would ignore
  (`git ls-files | git check-ignore --no-index --stdin`), reduces them to
  top-level prefixes, and excludes each from the review diff -- even though they
  are tracked. Byte-identical diff when nothing is tracked-but-ignored. Capped by
  `LOKI_REVIEW_GITIGNORE_MAX_EXCLUDES` (default 200); opt out
  `LOKI_REVIEW_GITIGNORE_FILTER=0`.
- **Fail loud on an oversized diff.** When the review diff exceeds
  `LOKI_REVIEW_MAX_DIFF_BYTES` (default 400000), the gate emits an explicit warning
  naming the size, limit, biggest contributing dirs, and remedy, plus a
  `code_review_diff_oversized` event. The all-NO_OUTPUT INCONCLUSIVE block now
  references the oversize cause + fix, so a block is self-explanatory.
- **Log per-reviewer prompt/diff size.** Each reviewer's prompt byte size is
  logged and recorded to a per-review `sizes.tsv`, so a post-mortem is a one-line
  read instead of repo archaeology.

Immediate unblock on older versions: `git rm -r --cached <stale-tracked-dir>`.

## v7.129.2

### Fixed: parallel multi-issue follow-ups (detached --pr reliability)

Follow-up fixes found while validating v7.129.1 end to end.

- **Nested-agent guard now propagates to detached runs.** The v7.129.1 guard
  (auxiliary testing/docs sub-streams OFF when nested in another agent session)
  never fired for `--detach`: the detached inner script inherits only a curated
  `LOKI_*` env, so `CLAUDECODE` was invisible to it. It is now forwarded as
  `LOKI_NESTED_AGENT`, so the sub-streams stay off when nested even after the fork.
- **Post-completion auto-documentation is now time-bounded.** `loki docs generate`
  runs after completion and before the detached `--pr` push/PR step and spawned a
  provider call with no timeout; a hang there silently blocked the PR from ever
  being created (verified work committed locally but never pushed). It is now
  wrapped in a timeout (`LOKI_DOCS_TIMEOUT`, default 300s); docs are non-gating,
  so on timeout the run warns and proceeds to push the PR.

## v7.129.1

### Fixed: reliable parallel work across multiple GitHub issues

Addresses a client report of running several issues concurrently from one checkout.

- **Merge-queue log spam:** `check_merge_queue` re-logged unconsumed
  `MERGE_REQUESTED` signals on every orchestrator pass when auto-merge was off
  (`--pr` without `--ship`), producing a long "Merge requested: testing/docs"
  loop that looked stuck while real work completed. It now logs once per feature
  and preserves the signal (the PR is left for a human to merge).
- **Nested-agent fan-out:** the fixed `testing`/`docs` worktree sub-streams each
  spawn a further nested `claude` session; when Loki runs inside another agent
  session (Claude Code sets `CLAUDECODE`, or the Loki Mode skill) those collide
  on the shared checkout. They now default OFF when nested (opt back in with
  `LOKI_PARALLEL_TESTING`/`LOKI_PARALLEL_DOCS=true`). Non-nested behavior unchanged.
- **Shared-checkout concurrency guard:** running several `loki start` in one
  checkout with a shared `.loki/` collided on non-namespaced worktrees/branches
  (issue-mode namespaces pids per session, so the old lock never tripped for
  different issues). `loki start` now fails fast with the safe per-issue command
  when a live sibling shares the default `.loki/`; runs that isolate their own
  `LOKI_DIR` are exempt. Escape hatch: `LOKI_ALLOW_SHARED_CHECKOUT=1`.

Docs: `skills/github-integration.md` documents the reliable N-issues-at-once
pattern (isolated git worktree + `LOKI_DIR` per issue) and in-session skill usage.

## v7.129.0

### Added: structured `--json-schema` output across the review + completion trust paths

Adopted Claude Code's native `--json-schema` structured output (verified against CLI
v2.1.207) for the verdict paths that previously parsed the model's free text or
prose-wrapped JSON. Each reviewer now emits schema-forced JSON that an adapter
re-materializes into the exact legacy text the downstream consumers already parse, so
every gate decision, mergeability score, and existing test stays byte-identical. This
removes a class of fragility where a markdown-wrapped or malformed verdict could be
mis-read.

- **Code-review verdict** (`autonomy/run.sh` `_dispatch_reviewer`, TS
  `loki-ts/src/runner/quality_gates.ts` `claudeReviewer`): both routes emit
  `--json-schema` and re-materialize `VERDICT: X\nFINDINGS: ...`. New
  `loki-ts/data/code-review-schema.json`, `autonomy/lib/cr-rematerialize.py`.
- **Council-v2 reviewer** (`autonomy/council-v2.sh`): structured verdict with the
  sed-carve retained as the fail-closed fallback. New
  `loki-ts/data/council-v2-schema.json`.
- **Done-recognition gate** (`autonomy/lib/done-recognition.sh`): structured verdict so
  the requirements array is always valid JSON. New
  `loki-ts/data/done-recognition-schema.json`.

All adoptions are claude-provider-only (codex/cline/aider keep their text calls),
flag-gated on `loki_claude_flag_supported "--json-schema"` (old CLIs fall through to the
prior text path), and opt-out with `LOKI_REVIEW_JSON_SCHEMA=off`. Every failure mode
(rc!=0, empty, malformed JSON, missing/invalid verdict, wrong stop_reason) falls closed
to the pre-existing safe direction (blocking / REJECT / inconclusive), never a default
PASS. A cross-field guard forces a FAIL verdict whenever any finding is Critical/High,
so a self-contradictory PASS+Critical can never be waved through non-blocking.

Note: `--json-schema` takes the schema as INLINE content, not a file path (a path is
rejected by the CLI).

### Fixed: council structured dispatch was silently non-functional

The council voter dispatch passed a file PATH to `claude --json-schema` on both routes,
which the CLI rejects (`Unrecognized token '/'`), so every structured council dispatch
failed and fell back to the heuristic text path. Now passes the schema content inline on
both routes, with a regression guard that asserts content-not-path.

### Fixed: `node --test` detection on Node 20+/26

Node 20+ made the human "spec" reporter the default for `node --test` (Node 26 emits it
even under output capture), whose `i pass N` / check-mark lines the tests-gate count
parser and zero-tests detector do not match (they expect TAP `# pass N` / `ok N -`).
Both copies of the config-less fallback (`autonomy/run.sh`, `autonomy/verify.sh`) now
force `--test-reporter=tap` for a deterministic, version-independent format. TAP has been
a stable built-in reporter since Node 18; no behavior change on older Node.

### Fixed: verify tests-gate false BLOCKED when `timeout` is absent, and unittest zero-discovery

The `loki verify` tests gate wrapped every test-runner invocation in a bare `timeout`,
which exits 127 ("command not found") on a system without GNU `timeout`/`gtimeout` (bare
macOS), and that was misread as a test failure -> spurious BLOCKED verdict. It now
resolves a `timeout`/`gtimeout` prefix once and degrades to running without a wall-clock
cap when neither is present. Separately, `python3 -m unittest` on a pytest-style suite of
bare `def test_*` functions discovers zero `TestCase` tests and exits 5; that is now
routed through the zero-tests guard as inconclusive (applicable-but-ran-no-tests) rather
than fail.

### Fixed: PRD-reuse mis-flagged by Loki's own session artifacts

`compute_codebase_signature` counted `HANDOFF.md` / `USAGE.md` (written and committed to
the repo root by the session-end completion path) as a codebase change, so a subsequent
PRD-reuse check saw a spurious "codebase changed" and flipped reuse to update, suppressing
the reuse disclosure. Those self-generated artifacts are now excluded from the signature.

## v7.128.2
