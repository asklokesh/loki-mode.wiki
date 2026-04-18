# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [6.77.0] - Claude Opus 4.7 + dynamic model catalog + magic extractor fixes

Two areas of progress this release: (1) Claude Opus 4.7 becomes the default
Opus-tier model with 1M context and adaptive thinking, and a single catalog
file replaces hardcoded dated model IDs across providers. (2) Magic Modules
extractors now work on arbitrary project layouts (not just loki-mode's) and
the memory bridge's happy path works end-to-end against the real memory API.

### Added
- **Dynamic model catalog** (`providers/model_catalog.json`, `providers/models.sh`):
  single source of truth for provider/tier -> model ID mapping. New releases
  update one JSON file; every provider, doc, and dashboard picks it up.
  Resolution order: `LOKI_<PROVIDER>_MODEL_<TIER>` env > `LOKI_<PROVIDER>_MODEL` >
  catalog `latest_<tier>` entry.
- **Opus 4.7 defaults** (`providers/claude.sh`): 1M context at standard pricing,
  xhigh default effort, adaptive thinking. Claude CLI aliases `opus`/`sonnet`/
  `haiku` always resolve to the latest model -- no dated suffixes in shell.
- **Regression tests** (`tests/test_magic_extractors.py`): 10 unit tests covering
  design token extraction on generic layouts, PRD compound-name rules, MCP
  tool registration/callability, and the memory bridge store-then-recall path.

### Fixed
- **Design token extractor** (`magic/core/design_tokens.py`): previously only
  scanned loki-mode-specific paths (`web-app/src/`, `dashboard-ui/`) and
  returned 0 colors / 0 spacing for any other project. Now uses generic
  `**/*.css`, `**/*.tsx`, etc. patterns with an exclusion list
  (node_modules, dist, build, caches, VCS).
- **PRD scanner compound names** (`magic/core/prd_scanner.py`): phrases like
  "dashboard includes navigation" produced noisy compound names like
  `DashboardIncludesNavigation`, and "navigation sidebar search bar" spanned
  two unrelated components into `NavigationSidebarSearchBar`. Stop-word list
  now covers verb forms (includes, contains, built, ...) and modifier
  scanning stops at another UI component keyword.
- **Memory bridge API mismatch** (`magic/core/memory_bridge.py`): previously
  called `MemoryEngine(project_dir=...)` and `store_episode(content=..., tags=...)`
  which do not exist. Now correctly uses `MemoryEngine(base_path=...)`,
  constructs `EpisodeTrace` / `SemanticPattern` dataclasses, and calls
  `retrieve_relevant(context=..., top_k=...)`.

### Changed
- `providers/cline.sh` and `providers/aider.sh` default model now resolves
  from the catalog instead of a hardcoded dated ID.
- `web-app/src/pages/SettingsPage.tsx` + `SystemSettingsPage.tsx`: default
  Claude model is `claude-opus-4-7`; undated model IDs throughout.
- `wiki/Providers.md`, `references/multi-provider.md`, `skills/production.md`,
  `benchmarks/submission-template/metadata.yaml`: updated to Opus 4.7 and
  Sonnet 4.6 references.

### Verification
- `python3 tests/test_magic_extractors.py` -- 10/10 PASS
- `bash -n providers/{claude,cline,aider,models}.sh autonomy/run.sh` -- all clean
- `bash -c 'source providers/models.sh; loki_latest_model claude planning'` -> `claude-opus-4-7`
- Design token extraction on loki-mode itself: 69 colors, 19 spacing, 3 radii,
  6 typography (previously 0/0 on any non-loki layout).

## [6.76.1] - Magic Modules embedded in RARV-C (autonomous, no CLI invocation needed)

Magic Modules is now woven into the autonomous orchestrator. Users do not run
`loki magic` commands explicitly. Agents generate, debate, and compound
components during normal RARV-C phases.

### Added
- **BOOTSTRAP hook** (`autonomy/run.sh`): design tokens auto-extracted from
  project at iteration 0; saved to `.loki/magic/tokens.json`.
- **REASON phase** (`magic/core/prd_scanner.py`): PRD scanner detects UI
  component mentions (42-keyword vocab + 7 intent markers) and pre-seeds
  stub specs at `.loki/magic/specs/<Name>.md`.
- **ACT phase** (`autonomy/run.sh build_prompt`): magic context block
  injected into agent prompts listing existing specs and the
  edit-spec-to-regenerate workflow.
- **VERIFY phase** Gate 12 (`autonomy/run.sh run_magic_debate_gate`): auto
  runs `magic update` + `magic debate` on most recently changed spec.
  Blocks iteration if any persona returns severity=block. Controllable
  via `LOKI_GATE_MAGIC_DEBATE=false`.
- **COMPOUND phase** (`magic/core/memory_bridge.py`): component generation
  events captured as episodes; tag clusters with >=80% debate pass rate
  become semantic patterns; refined tokens become procedural skills.
  Degrades gracefully when memory package unavailable.
- **Skill auto-load**: `skills/00-index.md` routes UI-component / design-
  token / Gate-12 tasks to `skills/magic-modules.md` automatically.
- **Reference doc**: `references/magic-rarv-integration.md` explains the
  autonomous flow phase by phase with an end-to-end example.
- **Integration tests** (`tests/test-magic-rarv.sh`): 8 tests covering PRD
  scanner, design token extraction, memory bridge degradation, end-to-end
  magic update from seeded spec.

### Fixed
- `update_components()` accepts arbitrary kwargs (registry_path etc.) for
  CLI-call compatibility.

## [6.76.0] - Magic Modules: spec-driven component generation with multi-persona debate

Inspired by [MagicModules](https://github.com/romannurik/MagicModules-Experiment)
(Roman Nurik, Google Labs) and [MoMoA](https://github.com/retomeier/MoMoA)
(Reto Meier, Google Labs). Combines spec-first generation (MagicModules) with
multi-persona debate (MoMoA) into a native Loki subsystem.

### Added
- **`loki magic` CLI**: New command family with 6 subcommands
  - `magic generate <name>` -- create React + Web Component from description, spec, or screenshot
  - `magic update` -- incremental regen via SHA256 freshness check
  - `magic list` / `registry stats|prune|show` -- browse component inventory
  - `magic debate <name>` -- run multi-persona quality review
  - `magic remove` -- deregister a component
- **Generation engine** (`magic/core/generator.py`): TypeScript React + Custom Element
  (LokiElement base class) + Vitest/Playwright tests. Claude Vision path for
  screenshot-to-spec. Deterministic template fallback when no provider available.
- **Spec + freshness** (`magic/core/spec.py`, `freshness.py`): markdown specs as
  source of truth; `LOKI-MAGIC-HASH` SHA256 header on generated files triggers
  regeneration when spec changes.
- **Design tokens** (`magic/core/design_tokens.py`): colors, spacing, typography,
  radii, shadows, motion defaults extracted from existing Loki UI; project-level
  overrides at `.loki/magic/tokens.json`; `to_prompt_context()` injects tokens
  into generation prompts.
- **Multi-persona debate** (`magic/core/debate.py`): 4 conflicting expert
  personas -- Creative Developer, Conservative Engineer, A11y Advocate,
  Performance Engineer. 3-round debate with parallel round-1/2 review and
  synthesis round 3. Severity ladder `info | suggestion | warning | block`;
  block severity escalates to HITL.
- **Registry** (`magic/core/registry.py`): atomic JSON registry with semver
  auto-bump, tag search, per-target filtering, deprecation lifecycle,
  corruption recovery.
- **Testing** (`magic/testing/test_generator.py`, `snapshot.py`): auto-generated
  Vitest + RTL tests (React), Playwright tests (Web Components), Storybook
  stories, HTML snapshot management.
- **MCP tools** (`mcp/magic_tools.py`): 7 MCP tools (`loki_magic_generate`,
  `loki_magic_list`, `loki_magic_get`, `loki_magic_update`, `loki_magic_debate`,
  `loki_magic_tokens_extract`, `loki_magic_stats`) registered via
  `register_magic_tools(mcp)` at MCP server startup.
- **Purple Lab UI**: new `/magic` page with generator form and component
  registry grid/list views (`web-app/src/pages/MagicPage.tsx`,
  `MagicGeneratorPanel.tsx`, `MagicComponentCard.tsx`).
- **Backend API**: `/api/magic/components`, `/api/magic/generate`,
  `/api/magic/components/{name}/spec`, `/api/magic/components/{name}/debate`,
  `DELETE /api/magic/components/{name}`.
- **Documentation**: `skills/magic-modules.md` (skill module with credits),
  `references/magic-modules-patterns.md` (10-section reference with examples
  and competitor comparison), `magic/tokens/README.md`, `magic/debate/personas/*.md`.
- **Integration tests**: `tests/test-magic.sh` -- 6-case end-to-end test suite.

### Fixed (carried forward from 6.75.x)
- AI Chat sidebar UX; ProjectWorkspace refactor; ShellCheck green.

