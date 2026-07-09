# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## v7.127.0

### Enhanced: the Loki Cockpit (5 enhancement loops)

Five enhancements to the v7.126.0 cockpit, all dependency-free and honest:

- E1 - flicker-free, event-driven `loki cockpit --follow`: enters the alternate
  screen buffer with cursor save/restore and INT/TERM/EXIT cleanup traps, and
  redraws only when the focused run's state files change (mtime-driven) instead
  of blind interval polling.
- E2 - richer rendered cockpit: the SVG now shows the RARV loop with the current
  step highlighted from phase, per-reviewer council votes (name + model tier +
  APPROVE/CONCERN/REJECT/pending), and the verify --explain gate rows
  (gate / status / runner / evidence). Canvas height auto-fits content so no
  section clips.
- E3 - keyboard interactivity in `--follow`: Tab / arrows cycle repo focus across
  the multi-repo fleet, e prints verify --explain for the focused run, s shows a
  steering hint, q / Ctrl-C quits and restores the terminal. Skipped on non-TTY.
- E4 - start-open plan preview + first-run delight: the handoff card shows a
  3-line "what Loki will do" preview derived from the detected tier + spec (honest
  "exploring the codebase" when there is no spec), with a warmer first-run touch
  that teaches `loki cockpit`.
- E5 - robustness + `loki doctor` cockpit report: graceful degradation for
  no-bun / no-resvg / tiny terminal / huge fleet (fleet capped with a "+N more"
  line), and a new doctor section reporting the detected inline-image protocol,
  truecolor, bun, @resvg, and exactly which render path `loki cockpit` will use.

Tests: test-cockpit-follow.sh (E1), cockpit.test.ts grew to 21 (E2 RARV +
height now fail-when-broken, mutation-verified), test-cockpit-keys.sh (E3),
test-start-handoff.sh grew to 33 (E4), test-cockpit-cmd.sh 16 (E5). Full bun
suite 1185/0. `loki watch` and non-interactive `loki start` unchanged.

## v7.126.0

### Added: the Loki Cockpit (rec #6) - stare-worthy start, `loki cockpit`, dashboard identity

A complete observability layer, built with zero new user-facing tooling (no chafa,
no headless Chrome, nothing to install):

- `loki start` now DETACHES to the background by default on an interactive TTY,
  after a stare-worthy handoff: a crafted truecolor Autonomi banner (the real
  purple squircle + white "A" + teal dot logo, "LOKI" wordmark) and a rich card
  (spec, path, tier, provider, budget + breaker, log, dashboard URL) with a
  choice - Both (default) / Dashboard / Watch (cockpit) / Detach / Stop - and an
  8s auto-Both. The choice is remembered per project. CI / --bg / --yes /
  non-interactive shells bypass it entirely and keep the exact prior foreground
  behavior. Both opens the dashboard AND points at the cockpit.
- `loki cockpit` (new command; `loki watch` is unchanged - it remains the PRD
  auto-rerun watcher) renders live multi-repo status as an inline terminal image
  on graphics-capable terminals (Kitty / iTerm2 / WezTerm / Ghostty), via a
  dependency-free pipeline: state -> self-contained SVG -> PNG (optional
  @resvg/resvg-js) -> pure-base64 Kitty/iTerm2 protocol, with capability
  detection. On any other terminal it falls back HONESTLY to a text summary plus
  the browser dashboard - it never claims an image rendered when it did not. The
  multi-repo fleet is read from the existing registry (~/.loki/dashboard/
  projects.json); per-run state from .loki/autonomy-state.json, .loki/verify/
  evidence.json, and .loki/council/*.json.
- The web dashboard is redesigned to the Autonomi identity (real logo, accent
  #553de9, teal #1FC5A8, Fraunces / Inter / JetBrains Mono, light-grey ground
  default with a dark toggle, multi-repo run switcher) so Both / Dashboard look
  identical to the cockpit.

The cockpit CLI ships as loki-ts/dist/cockpit.js (bundled) so it works on every
npm/Docker/brew install, not just from source. Tests: tests/test-start-handoff.sh
(27, incl. the truecolor banner + degradation), tests/test-cockpit-cmd.sh (8),
tests/test-dashboard-identity.sh (9), loki-ts/tests/cockpit.test.ts (14, encoder
byte-shape + capability matrix + honest fallback, all mutation-verified). No
existing command changed behavior.

## v7.125.0

### Added: unified per-run isolation dial `--isolation none|worktree|docker` (rec #4)

One canonical knob for how a run is isolated, replacing the fragmented flags with
a single clear dial (zeroshot's none/worktree/docker model, the Loki way):

- `--isolation none` (default) -- in-place, exactly today's behavior.
- `--isolation worktree` -- git-worktree isolation (same mechanism as `--parallel`).
- `--isolation docker` -- Docker sandbox (same mechanism as `--sandbox`).

Every existing flag keeps working as an alias (`--parallel` = worktree,
`--sandbox` = docker), so nothing breaks and there is no forced migration --
this is CLI consolidation, not replacement. Fail-closed on an unknown level
(errors with the valid set, exit 2) so a typo never silently downgrades to
weaker isolation than the operator asked for. Documented in both `loki --help`
and `loki start --help`. New test `tests/test-isolation-dial.sh` (7 cases incl.
a real-CLI fail-closed check). Bash-route only (`loki start`); no behavior change
to any other command.

## v7.124.0

### Added: complexity-proportional verification (rec #3)

The code-review battery now scales its specialist count to the detected task tier
(`detect_complexity()` -> simple | standard | complex), with a HARD FLOOR so
nothing shippable ever gets less scrutiny:

- Battery = 2 always-on mandatory reviewers (architecture-strategist +
  maintainer-mergeability) + N keyword specialists.
- simple / standard -> N=2 (total 4 reviewers) -- byte-identical to every prior
  release. A missing or forced-unknown tier also floors here.
- complex -> N=4 (total 6 reviewers) -- a deeper battery for hard tasks, ADDITIVE
  only, never dropping below the floor.

This is the zeroshot-style "scale verification to difficulty" lever done the
Loki way: only ADD validators for hard work, never subtract below the floor for
anything shippable -- a cost/speed win on simple tasks with no trust regression.
The no-keyword-match path also honors the tier count (padding the historical two
defaults with the next-ranked specialists, de-duplicated).

Wired on BOTH routes with parity: bash SPECIALIST_SELECT (autonomy/run.sh) and
the Bun `selectReviewers()` (loki-ts/src/runner/quality_gates.ts), each reading
DETECTED_COMPLEXITY. New tests: tests/test-complexity-proportional-review.sh
(8 cases, extracts the real selector) and 2 Bun cases in quality_gates.test.ts.
No change to the block/no-block verdict logic or to any other gate.

## v7.123.1

### Added: scope-honesty in completion-council evidence (rec #5)

When the completion council gathers evidence and no PRD checklist exists, the
"PRD Checklist Verification Results" section was passive ("No PRD checklist has
been created yet") -- a reviewer could read that silence as a pass. Now it is
scope-honest and distinguishes two cases:

- A spec/PRD IS present but yielded no derived acceptance criteria -> an explicit
  SCOPE-HONESTY note that "done" is UNVERIFIED-BY-CHECKLIST on this run, telling
  the council member to weight the OTHER evidence (tests, diff, build) and never
  read checklist-absence as a pass.
- No spec/PRD was provided (e.g. a one-line brief) -> "not applicable"; checklist
  absence is expected, not a gap.

Never fabricates coverage that does not exist. This completes the trust-legibility
arc with v7.122.0 `--explain` (what was verified) and v7.123.0 `--check-fresh`
(is it current): now the council is honest about what it could NOT assess. The
hard-gate block/no-block decision is unchanged; this only enriches the evidence
text reviewers read. New extraction-harness test `tests/test-council-scope-honesty.sh`
(3 cases: spec-present, spec-via-.loki, no-spec).

## v7.123.0

### Added: `loki verify --check-fresh` (evidence staleness, fail-closed)

