# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.17.0] - 2026-05-30

### Added
- Shareable team assets (R8 of the competitive arc): `loki assets export <bundle>`
  / `import <bundle>` / `inspect` - bundle a team's reusable assets (learnings,
  project memory, custom agents, PRD templates, council config, optionally the
  wiki) into a portable .tgz and restore them in another project or clone, so
  individual setup compounds into shared org value. Every bundled asset is run
  through the R1 redaction chokepoint before writing, so secrets, keys, tokens,
  and absolute home/repo paths are stripped (it is safe to share; note free-text
  PII like author names is not stripped). `--into-install` opts agents/templates
  into the global install location.
- Agent + template marketplace (R10): `loki agent install <source>` /
  `loki template install <source>` install community agents and PRD templates
  from a git repo, local path, or URL, validated and usable via `loki agent
  list/run` and `loki init --template`. Source-based today (a hosted central hub
  is future work, stated honestly).

### Security
- R8 import is path-contained: a malicious bundle whose member resolves (via an
  absolute or `..` sub-path, or a symlink) outside the restore root is SKIPPED,
  validated by realpath BEFORE any filesystem write (council round 1 found an
  arbitrary-file-write/RCE escape here; fixed + regression-tested).
- R10 install is data-only: manifests are validated structurally and NEVER
  eval/exec/imported; executable-looking fields (postinstall/scripts/hooks) are
  stripped and reported, path traversal and built-in shadowing are rejected, and
  git/url sources are fetched without shell injection.

### Notes
- Council: both 3-of-3 unanimous (R8 round 2 after the path-containment fix; R10
  round 1). No duplication (R8 reuses proof_redact + export machinery; R10 reuses
  the agents/templates registry). bash + Bun parity via the bash route.

## [7.16.1] - 2026-05-30

### Fixed
- Dashboard SPA root threw "Uncaught SyntaxError: Invalid or unexpected token"
  and failed to render its inline scripts. The standalone build
  (dashboard-ui/scripts/build-standalone.js) emits the SPA from a backtick
  template literal, which silently consumed single-backslash escapes in the
  hand-written inline JS: `\n` became a real newline (breaking string literals
  across lines) and regex escapes (`\*`, `\[`, `\s`, `\d`, `\/`) were stripped
  (corrupting the markdown renderer's patterns, e.g. `/\*\*..\*\*/` emitted as
  `/**..**/`). Escaped these to `\\n` / `\\*` etc. so they survive into the
  output. This was a PRE-EXISTING bug (present before v7.8.3), found by a
  real-user Playwright sweep of the dashboard. All inline scripts now parse with
  zero errors; the dashboard root and the cost / trust / proofs panels render
  clean (0 console/page errors), verified in a headless browser.

## [7.16.0] - 2026-05-30

### Added
- Visible trust trajectory (R4 of the competitive arc): a per-project view of
  whether the agent is earning autonomy over time, derived from real run history
  (council pass-rate, quality-gate pass-rate, iterations-to-completion, and a
  human-interventions axis). The story no competitor tells: you see Loki getting
  more (or less) trustworthy on YOUR repo.
- `loki trust` (`--json`): the across-runs trajectory with a per-axis direction
  (improving / regressing / stable, polarity-aware so "fewer iterations" reads
  as improving) and a one-line verdict. Distinct from `loki kpis` (single-run
  snapshot), which gains a see-also pointer.
- `/api/trust/trajectory` endpoint + a `/trust` dashboard panel with sparklines,
  plus a `trust_update` WebSocket push (mirrors the R3 cost pattern) so the panel
  updates live.

### Notes
- Honest data: derived only from `.loki/proofs/<run_id>/proof.json`; with fewer
  than two runs it says "not enough history yet" rather than inventing a trend,
  it shows a DECLINING trajectory when the data declines (not a feel-good
  always-up chart), and the human-interventions axis is explicitly marked
  unavailable until a per-run intervention counter exists (no fabricated number).
- Council: 3-of-3 unanimous (round 1). bash and Bun share one derivation (the
  bash command and dashboard call the same Python module; the Bun command mirrors
  it byte-for-byte). No duplication of kpis.
- NOT yet wired: the human-interventions axis (lights up automatically once a
  per-run intervention count lands in proof.json).

## [7.15.0] - 2026-05-30

### Added
- Open-core hooks (R9 of the competitive arc): the seams for hosted + enterprise
  + paid plans WITHOUT gating any existing free feature or faking a service.
  Loki stays fully functional open-source with zero hosted backend.
- `loki proof share --hosted <id>`: publishes the already-redacted proof artifact
  to an operator-supplied `LOKI_HOSTED_ENDPOINT` (both bash and Bun routes). With
  no endpoint set, it prints an honest "no official hosted backend yet; set
  LOKI_HOSTED_ENDPOINT or use a gist" message and exits non-zero. It never
  fabricates a URL and only reports the URL the operator endpoint returns.
- Tier seam (`LOKI_TIER`, default `oss`; `LOKI_LICENSE_KEY` optional): a no-op
  ALLOW for OSS, wired ONLY into the opt-in `--hosted` seam, never into any free
  command. License verification is a documented stub (no backend yet).
- docs/OPEN-CORE-BOUNDARY.md: the explicit free-forever vs hosted/paid boundary,
  with a binding commitment never to move an existing free feature behind a
  paywall.

### Security
- The `--hosted` publish guard fails CLOSED: it refuses unless the proof's
  redaction was confirmed applied (`redaction.applied == true`), on both routes.
  This prevents publishing an old/degraded proof whose HTML might carry secrets
  to the operator endpoint (council round 1 found the Bun route fail-OPENED on
  absent redaction metadata; fixed + regression-tested on both routes).

### Notes
- Council: 3-of-3 unanimous (round 2, after the fail-closed redaction fix).
- NOT shipped: a live Loki hosted backend / SaaS / license server (R9 ships the
  seams only); the proof.json public_url is printed, not written back.

## [7.14.0] - 2026-05-30

### Added
- 1-click rollback + checkpoint UX (R6 of the competitive arc): deterministic,
  obvious rollback so autonomous runs can be undone in one action. Enhances the
  existing checkpoint/rollback in place (no parallel system).
- `loki rollback latest` and `loki rollback to <id>` (plus `loki rollback list`):
  one-command restore of `.loki/` state, with a per-iteration "you can undo this"
  signal and an automatic pre-rollback snapshot so a rollback is itself
  undoable ("undo your undo"); the snapshot id is printed for the user.
- Dashboard rollback control: 1-click restore with a confirm, surfacing the
  pre-rollback snapshot id in a notice so dashboard users can undo the undo too.

### Fixed
- Rollback safety invariant: if the automatic pre-rollback snapshot fails,
  rollback now ABORTS by default (preserving current state) instead of silently
  proceeding to a destructive restore; pass `--force` to roll back without a
  safety snapshot. Proven by tests that assert state is preserved on snapshot
  failure.

### Notes
- The `.loki/` state restore is atomic (tmp + rename). Working-tree code restore
  is opt-in (`--code` / the surfaced `git stash apply refs/loki/cp/<id>`): a
  divergent apply aborts or shows conflict markers (exit 1), never a silent
  half-apply, so uncommitted work is protected.
- Council: 3-of-3 unanimous (round 2, after fixing the snapshot-failure safety
  invariant and surfacing the undo handle in the dashboard).
- NOT tested in this release: rollback across a force-pushed/rewritten git
  history; restoring newly-added (untracked) files (tracked-files scope is
  documented in the CLI output).

## [7.13.0] - 2026-05-30
