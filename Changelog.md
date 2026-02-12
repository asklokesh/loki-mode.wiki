# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [5.33.0] - 2026-02-11

### Fixed - Critical (5)
- run.sh: PAUSE file deleted before handle_pause() checks it (#4)
- run.sh: LOKI_HUMAN_INPUT never cleared after use, repeats every iteration (#5)
- memory/engine.py: Naive vs timezone-aware datetime crashes consolidation (#1)
- memory/engine.py+storage.py: Episode filename format mismatch breaks consolidation (#2)
- mcp/server.py: Local mcp/ package shadows pip SDK via importlib.util bypass (#3)

### Fixed - High (13)
- dashboard/server.py: time_range parameter ignored in _read_events() (#6)
- dashboard/server.py: Default 0.0.0.0 bind with CORS * exposes control endpoints (#7)
- dashboard/server.py: No agent_id sanitization in signal file writes (#8)
- dashboard/control.py: Default port 8420 changed to 57374 (#58)
- dashboard-ui: Memory browser Close/Consolidate/Refresh buttons non-functional (#9)
- dashboard-ui: Invalid nested CSS from getBaseStyles() inside :host {} (#10)
- vscode-extension: Dashboard auto-start polls wrong port 9898 vs 57374 (#11)
- vscode-extension: Wrong field mapping for /status API response (#12)
- mcp/server.py: id(kwargs) timing key never matches, memory leak (#13)
- run.sh: Queue format mismatch between GitHub import and init (#14)
- autonomy/loki: loki api start never creates logs directory (#15)
- completion-council.sh: State records verdict before anti-sycophancy override (#16)
- run.sh: Force-review approval skips COMPLETED marker and report (#17)

### Fixed - Medium (22)
- memory/retrieval.py: Namespace-unaware direct path access bypasses storage (#19)
- memory/vector_index.py: In-place normalization corrupts stored embeddings (#20)
- dashboard/server.py: get_episode() missing dir existence check (#21)
- dashboard/server.py: get_skill() missing dir existence check (#22)
- dashboard/server.py: Inconsistent LOKI_DIR resolution (#23)
- dashboard-ui: detach() creates new function, event listener never removed (#24)
- dashboard-ui: .toUpperCase() on potentially non-string value (#25)
- dashboard-ui: stopPolling() kills shared singleton polling (#26)
- dashboard-ui: Council polls every 3s ignoring tab visibility (#27)
- dashboard-ui: Agent JSON in onclick breaks with special chars (#28)
- dashboard-ui: Full DOM rebuild every 3s disrupts interaction (#29)
- autonomy/loki: Wrong Gemini package name @anthropic-ai -> @google (#30)
- autonomy/loki: Codex help shows legacy flag instead of --full-auto (#31)
- autonomy/loki: Gemini help shows --yolo instead of --approval-mode=yolo (#32)
- autonomy/loki: shift 2 crash on missing option value (#33)
- autonomy/loki: Single quotes in user input break inline Python (#34)
- autonomy/loki: --project filter dropped in recursive show all (#35)
- autonomy/loki: Unescaped user input in notification JSON (#36)
- hooks/validate-bash.sh: $ anchors bypass dangerous patterns (#37)
- hooks/track-metrics.sh: TOOL_NAME raw in JSON without escaping (#38)
- events/emit.sh: Failed shift 3 re-processes args as payload (#39)
- docker-compose.yml: Named volume shadows bind-mounted .loki/ (#41)

### Fixed - Low (9)
- memory/storage.py: Lock files never cleaned up, prevent dir removal (#42)
- dashboard/server.py: evidence_file.read_text() unprotected by try/except (#43)
- dashboard/server.py: kill_agent() returns HTTP 200 on failure (#44)
- dashboard-ui: 5 components missing customElements.get() guard (#45)
- mcp/server.py: Version hardcoded to 5.25.0 (#46)
- mcp/server.py: Integer division makes durations always 0 (#47)
- run.sh: Non-atomic writes to dashboard-state.json (#48)
- run.sh: PRD paths with special chars break JSON (#49)
- hooks/validate-bash.sh: Trailing newline in logged JSON (#51)
- events/emit.sh: Key names not JSON-escaped (#52)
- hooks/quality-gate.sh: TODOS count becomes "0\n0" (#53)
- completion-council.sh: COUNCIL_SIZE>3 assigns empty role (#54)

### Added
- completion-council.sh: council_evaluate_member() function for test/convergence/error checks
- completion-council.sh: council_aggregate_votes() function with 2/3 majority logic
- completion-council.sh: council_devils_advocate_review() with 5 skeptical checks
- completion-council.sh: council_evaluate() orchestration entry point
- Dockerfile: Missing COPY for providers/, memory/, events/ (#18)
- Dockerfile.sandbox: Missing COPY for memory/, events/ (#55)
- package.json: learning/ added to npm files whitelist (#56)
- .npmignore: Exclude __pycache__, test files, .loki/ (#57)

### Changed
- SKILL.md: Removed unimplemented feature claims, added Planned Features section
- SKILL.md: Honest capability documentation matching actual code

## [5.32.2] - 2026-02-09

### Changed
- action.yml: Provider-agnostic CLI installation (supports claude, codex, gemini)
- action.yml: Provider-aware credential verification (ANTHROPIC_API_KEY, OPENAI_API_KEY, GOOGLE_API_KEY)
- action.yml: Support Claude Max OAuth token authentication (CLAUDE_CODE_OAUTH_TOKEN)
- action.yml: New `install_cli` input replaces `install_claude` (backward compatible)

## [5.32.1] - 2026-02-10

### Fixed
- action.yml: Add ANTHROPIC_API_KEY verification step with clear error message
- action.yml: Fail fast when API key is missing instead of silent failure at runtime

## [5.32.0] - 2026-02-10

### Added
- `loki doctor` command for system prerequisite checks (#22)
- `--json` flag for `loki status` machine-readable output (#20)
- Dark/light theme toggle for dashboard (#17)
- Keyboard shortcuts for dashboard navigation (#18)
- Stylized eye favicon for dashboard (#19)
- JSDoc documentation for all dashboard-ui web components (#14)
- Environment variables reference page in wiki (#15)
- Mermaid architecture diagram in README (#16)
- REST API with JWT authentication PRD template (#23)
- 97 unit tests for memory/token_economics.py (#24)
- 14 shell script tests for loki CLI commands (#25)

### Fixed
- Auto-confirm precedence: LOKI_AUTO_CONFIRM now takes priority over CI env var
- Word-splitting safety in action.yml using bash arrays
- Variable scope leak in memory clear command

## [5.31.0] - 2026-02-09

### Added
- Shell completion support for bash and zsh (community contribution by @jpreyesm03)
- 28 commands with 15 subcommand groups in completions
- `loki completions [bash|zsh]` subcommand to output completion scripts
- Shell completions documentation in INSTALLATION.md
- Claude Code CLI auto-installation in GitHub Action (install_claude input)
- `--yes/-y` flag for skip-confirmation in loki start
- `LOKI_PRD_FILE` environment variable support as fallback for PRD path
- `LOKI_AUTO_CONFIRM` and `CI` environment variable auto-confirm in CI environments
- `prd_file`, `auto_confirm`, `budget` (alias), `install_claude` inputs to GitHub Action
- Comprehensive Action inputs documentation table in README

### Changed
- GitHub Action budget handling improved with proper --budget flag construction
- GitHub Action example workflow with clearer prerequisites documentation

## [5.30.0] - 2026-02-09

### Added
- Knowledge Compounding system (COMPOUND phase) - structured solution files with YAML frontmatter at `~/.loki/solutions/{category}/`
- Deepen-Plan phase - 4 parallel research agents (repo-analyzer, dependency-researcher, edge-case-finder, security-threat-modeler) enhance architecture plans before coding
- CLI: `loki compound` with 6 subcommands (list, show, search, run, stats, help)
- Skill module: `skills/compound-learning.md` for knowledge compounding and deep planning
- `compound_session_to_solutions()` function in run.sh for automated learning extraction
- `load_solutions_context()` function in run.sh for solution retrieval during REASON phase

### Changed
- RARV cycle extended to RARV+C (Compound) - extract structured solutions after VERIFY passes
- Phase transitions: ARCHITECTURE -> DEEPEN_PLAN -> INFRASTRUCTURE for standard/complex tiers
- Blind review system enhanced with 5 Specialist Review Agents (security-sentinel, performance-oracle, architecture-strategist, test-coverage-auditor, dependency-analyst) - 3-slot selection from specialist pool
- Review agent selection: architecture-strategist always included + top 2 by trigger keyword match
