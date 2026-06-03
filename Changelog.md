# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.17.1] - 2026-06-03

### Fixed
- Proof-of-run (R1) now records the raw one-line brief from
  `loki start "<brief>"`. Previously the inline brief was dropped and the proof
  page showed "No brief recorded" with source "codebase-analysis", even though
  the user gave a clear one-liner. The brief is written to `.loki/state/brief.txt`
  at brief-mode dispatch and surfaced verbatim in the proof (source "brief"),
  which is a stronger, more honest shareable artifact than the synthesized PRD.
  The marker is cleared at the start of every run so a later PRD or
  codebase-analysis run can never inherit a stale brief label. The brief still
  flows through the R1 redaction chokepoint before any published artifact, so a
  secret typed into a brief is redacted in the shared proof and gist.
- `loki proof share` gist URL no longer includes gh progress chatter: the
  uploader captured `gh gist create` stdout and stderr together, folding the
  multi-line progress text into the gist URL, the "Shared:" line, the
  ready-to-post hook, and `LOKI_LAST_GIST_URL`. stdout (the permalink) and
  stderr (progress) are now captured separately and the clean URL is extracted.
- `loki wiki generate [path]` accepts the documented positional path argument.
  The help text and design doc advertised it but argparse only defined `--root`,
  so a positional path errored with "unrecognized arguments". The positional now
  takes precedence over `--root`; `--root` and bare-cwd invocations are
  unchanged.
- Benchmark Claude Code adapter default model changed from the stale
  `claude-sonnet-4` alias (HTTP 404 on current CLI) to the rolling `sonnet`
  alias. The adapter already parametrizes the model; this only fixes the default.

### Internal
- local-ci hardening so the v7.16.1-class bug (a built dashboard SPA whose inline
  JavaScript threw a SyntaxError while still serving HTTP 200 and passing every
  presence check) cannot ship again: a new node-gated gate parses every inline
  `<script>` block in `dashboard/static/index.html` (compile-only, never
  executed; ES-module blocks are skipped to avoid false positives) and fails the
  build on any syntax error. `tests/run-shellcheck.sh` now prunes
  `.claude/worktrees/` so transient agent worktrees do not pollute the lint set.
- This release is the close-out of a post-arc verification sweep: every shipped
  arc feature (proof-of-run, benchmark harness, cost dashboard, zero-config first
  run, auto-wiki + cited Q&A, 1-click rollback, open-core hooks, trust
  trajectory, team assets, marketplace) was re-tested the way a user uses it
  (fresh installs across npm/Docker/Homebrew, three-browser dashboard matrix,
  interactive Playwright click-through, a real free-backend end-to-end run, real
  gist/git-install/adapter checks, large-repo wiki). The four fixes above are the
  only product defects found; everything else verified clean.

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

