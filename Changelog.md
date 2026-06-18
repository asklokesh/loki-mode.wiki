# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.73.0] - 2026-06-18

### Feature-branch by default + advisory PR (enterprise-ready git flow)

`loki start` now works out of a feature branch by default. It branches off the
branch you ran it from (no longer hardcoded to main), commits the work at session
end, and PRINTS the exact `git push` + `gh pr create` commands for YOU to open the
pull request. This is the enterprise path: for teams whose existing CI/CD pipeline
deploys on push/merge, "git commit + open a PR" IS the deploy, and Loki now leaves
you on a committed branch ready to PR.

- Branch is created off the run-from branch and persisted as the PR base (fixes the
  prior hardcoded `main`). Detached HEAD and non-git directories no-op honestly.
- Session-end commit is gated to Loki-minted `loki/session-*` branches only; a
  branch you named yourself is never auto-committed.
- Resume reuses the existing agent branch instead of minting a new one.
- Secret-safe staging: `.loki/` runtime state is self-ignored, and every staged
  file is scanned (filename heuristic + content patterns, including URI-embedded
  credentials like `postgres://user:pass@host` and `redis://:pass@host`). If a
  possible secret is detected the commit ABORTS, leaving your work uncommitted with
  an honest message naming the file -- it never commits a possible secret.
- PR is advisory by default (Loki prints, you run it). `LOKI_AUTO_PR=1` restores
  auto-push + auto-PR for anyone who wants it (now with the correct `--base`).
- `LOKI_BRANCH_PROTECTION=false` remains a full opt-out (prior behavior preserved).

### `loki deploy`: advisory, print-only deploy guidance (CI/CD-aware)

New `loki deploy` detects your project type and your installed cloud CLI, and
PRINTS the exact deploy command for you to run. It NEVER deploys, NEVER runs a
cloud CLI (not even `--version`), and NEVER runs `git push` -- Loki does not access
your cloud account. When a CI/CD pipeline config is detected (GitHub Actions,
GitLab CI, Jenkins, CircleCI, Azure Pipelines, Bitbucket), the primary advice is
the git push + pull-request path, because your pipeline deploys on merge; cloud-CLI
options (vercel/netlify/fly/wrangler) are shown as secondary. Best-effort clipboard
copy of the idiomatic command.

## [7.72.0] - 2026-06-18

### Public preview link: share the app Loki built

`loki preview --public` creates a PUBLIC URL for the app Loki built and is
running locally, by wrapping YOUR OWN tunnel client (cloudflared or ngrok), so
you can send a teammate or client a link to the live build. Loki never proxies
the traffic and never bundles or downloads a tunnel binary -- your tunnel
account is what egresses, by your explicit choice, preserving the
"your keys, nothing leaves your network" model.

```
loki preview --public                 # auto-detect cloudflared, then ngrok
loki preview --public --provider ngrok
loki preview --public --yes           # skip the consent prompt (warning still shown)
```

- Consent-gated, default-OFF: it always prints a clear warning (the app may have
  no auth; anyone with the URL can reach it; it stays up until you stop it), and
  on an interactive terminal asks `[y/N]` (default no). Non-interactive use
  requires `--yes`; without it on a non-TTY, it refuses rather than silently
  exposing anything.
- Preconditions: the app must be running (state.json present, status running) and
  its local port must actually respond -- a dead port is never tunneled.
- Provider allowlist (cloudflared|ngrok only), honest install hint when neither
  is present (never a fake success), and a foreground lifecycle with Ctrl+C +
  trap teardown so a failed or finished attempt never leaves an orphaned public
  tunnel. Host-header rewrite is on by default (fixes the common dev-server
  "Invalid Host header"); disable with --no-host-rewrite.
- Architect-planned (docs/PREVIEW-LINK-PLAN.md), reviewed by a 3-reviewer council
  to unanimous approve (consent-unbypassable, no-orphan-tunnel, and no-injection
  all independently verified). bash-only; no dist behavior change.

## [7.71.0] - 2026-06-18

### Live in-terminal build HUD

`loki start ./prd.md` now shows a live per-iteration status line in an interactive
terminal, so the build is no longer silent between the start banner and the end
summary. Each iteration prints one clean line:

```
[HUD] REASON | iter 3/1000 | $0.42 | +180/-24 (4 files) | took 37s | elapsed 2m11s
```

- Fields: RARV phase, iteration N/max, cumulative cost (the same total the
  dashboard shows), files changed (+/-) since the run started, this iteration's
  duration, and total elapsed. ETA is shown only when an explicit small
  LOKI_MAX_ITERATIONS is set. Any field whose data is unavailable (non-Claude
  provider with no cost, non-git dir) is omitted rather than faked.
- TTY-gated and opt-out: the HUD renders only on an interactive foreground TTY
  and never in CI, pipes, or `--bg`. Off-TTY output is byte-identical to before
  (verified). Set LOKI_HUD=0 to disable.
- It is an append-only line at each iteration boundary (not a repainting status
  bar), so it does not fight the agent's streamed output, and it is never written
  to the logs or dashboard. Reviewed by a 3-reviewer council to unanimous approve.

## [7.70.0] - 2026-06-18

### Deep bug-hunt sweep (wave-11): cross-route trust guards + fail-closed healing gate + 6 more

A 12-agent file-sharded verify-then-fix hunt covering the deferred cross-file
follow-ups from wave-10 plus fresh surfaces. Every finding reproduced before
fixing; STALE findings refuted with evidence (the rarv/autonomous/state Bun
runner was hunted and found parity-correct, no changes). Council 3/3; local-ci
84/84 (now including a dist-freshness gate); bun 1093, python 1337.

Trust surfaces:
- Override stub-judge artifact check (BOTH routes): the deterministic override
  judge (used when the LLM judge panel is unavailable) approved an override
  purely on a trusted proofType, never checking evidence.artifacts. So
  counter-evidence with a trusted proofType but empty/whitespace-only/forged
  artifacts lifted a BLOCK with zero real verification. Both the Bun
  quality_gates.ts path and the live `loki internal phase1-hooks override` path
  (internal_phase1.ts) now require at least one non-empty artifact before a
  trusted proofType yields APPROVE_OVERRIDE; empty -> the BLOCK stays.
- Healing friction gate (bash): hook_pre_healing_modify, whose job is to BLOCK
  removal of unclassified business-rule friction, failed OPEN on a corrupt or
  empty friction-map.json (the python check ended with `|| echo "OK"`). It now
  fails closed (BLOCK) on a parse error, matching every sibling gate in the file.

Provider cost ceiling:
- LOKI_MAX_TIER is now honored case-insensitively for the Codex provider on both
  routes (providers/codex.sh resolve_model_for_tier and providers.ts
  applyCodexMaxTier). Previously a mixed-case or whitespace value ("Haiku",
  " haiku ") capped Claude but fell through to the default on Codex, silently
  bypassing the cost ceiling. Normalization mirrors the Claude precedent exactly.

PRD reuse:
- Persisting a user PRD that contains non-ASCII characters (smart quotes,
  accents, CJK, emoji) no longer corrupts it: the persist did a lossy latin1
  round-trip (`toString("binary")` then utf8 write), which also made the next
  same-spec run misclassify the PRD as hand-edited. Now a byte-exact rename.

Memory:
- Progressive-disclosure Layer-3 gate now uses the keyword-boosted effective
  score (not the un-boosted stored relevance), so the topics most relevant to
  the query are actually loaded into full detail (sibling of the WT9 fix); plus
  a dead local removed.

Honesty:
- The Aider provider now discloses its no-parallel limitation in its degraded
  reasons; a misleading Claude max-tier comment was corrected (behavior
