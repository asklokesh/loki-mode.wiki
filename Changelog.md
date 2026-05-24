# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.7.10] - 2026-05-24

PATCH release. F-3 USAGE.md port hallucination fix (defect in v7.7.3 intelligent regen).

### Fixed

- `_intelligent_usage_regen` in `autonomy/run.sh` now includes the actual
  entrypoint file content (server.js / app.py / main.go / etc.) in the haiku
  prompt, not just `package.json` manifests. Resolves a defect where regen
  wrote `curl http://localhost:3000` for projects whose `server.js` bound a
  different port (e.g. `3001`). Detection cascade: `package.json#main` ->
  `package.json#scripts.start|dev` referenced files -> convention names
  (server.js, server.ts, index.js, app.js, main.py, app.py, server.py,
  manage.py, main.go, src/main.rs, src/index.ts, dist/server.js, etc.).
  Captures first 80 lines of up to 3 unique existing candidates.
- Prompt also instructs the model: read port bindings from the entrypoint
  (server.listen / app.listen / app.run / http.ListenAndServe / uvicorn.run),
  do NOT infer port from script names or convention.

### Added

- Secret scrubber on entrypoint capture: lines containing any of API_KEY,
  SECRET, PASSWORD, TOKEN, PRIVATE_KEY, CREDENTIAL, BEARER (case-insensitive)
  have their value after `:` or `=` replaced with `[REDACTED]` before the
  prompt ships to the haiku endpoint. Literal high-entropy token shapes
  (stripe `sk-`, github `ghp_`/`ghs_`, slack `xox`, GCP `AIza`, AWS `AKIA`)
  also redacted inline. Port-binding lines (no keyword) pass through.
- `LOKI_INTELLIGENT_USAGE_INCLUDE_SOURCE=0` opt-out: when set, the prompt
  emits a placeholder instead of any entrypoint source content. For users
  who want the regen but distrust the scrubber for their codebase.
- `tests/test-f3-port-detection.sh` -- 6 fixtures producing 13 assertions:
  Express port 3001, Flask port 5050, Go port 8080, package.json scripts
  fallback, hardcoded-secrets scrubbing (API_KEY/stripe-token/password
  redacted but port preserved), and env-var opt-out producing placeholder.
  Offline (does not call claude), runs in local-ci.

### Verified

- F-3 unit test 13/13 PASS on local fixtures including secret-scrub +
  opt-out paths.

### NOT tested

- End-to-end real `loki start` session against EC2Renter (requires user cost
  authorization ~$5-10). The unit test exercises the detection logic offline;
  full provider validation deferred.
- Behavior when entrypoint file uses dynamic port (e.g. `Number(process.env.PORT)`
  with no literal default). Heuristic: model will still see `process.env.PORT`
  in the source and should write that into Verify section. NOT tested.

### Cleanup

```
lsof -ti:57374 | xargs kill -9 2>/dev/null || true
rm -rf /tmp/loki-* /tmp/test-* /tmp/package /tmp/*.tgz 2>/dev/null || true
```

## [7.7.9] - 2026-05-24

PATCH release. v7.7.0 LSP acceptance criterion #4 (Java coverage).

### Added

- `jdtls` added to `mcp/lsp_proxy.py` LANG_MAP for Java `.java` files
- `autonomy/lib/mcp-config.sh` detection list now includes `jdtls`
  (so the lsp-proxy MCP entry is auto-registered when JDT.LS is on PATH)
- `autonomy/loki cmd_doctor` + `loki-ts/src/commands/doctor.ts` LSP
  detection both now check for `jdtls`

### LSP language coverage (v7.7.9)

| Language | Server | Detection on PATH | Status |
|---|---|---|---|
| TypeScript / JavaScript | typescript-language-server | yes | covered |
| Python | pyright-langserver (preferred) / pylsp (fallback) | yes | covered |
| Go | gopls | yes | covered |
| Rust | rust-analyzer | yes | covered |
| Java | jdtls (NEW) | yes | covered |

Closes v7.7.0 LSP acceptance criterion #4 "Python, TypeScript, Go, Rust,
and Java all work out of the box with no per-language config".

### Verified

- bash -n autonomy/loki + autonomy/lib/mcp-config.sh clean
- python3 -c "import ast; ast.parse(open('mcp/lsp_proxy.py').read())" clean
- bun run typecheck + build clean
- 23/23 local-ci PASS

### NOT tested in this release

- jdtls actually running end-to-end (no Java project fixture in this env)
- Java + lsp_check_exists / workspace_symbols / get_diagnostics calls
  against a real .java file (deferred to first user with a JDT.LS install)

## [7.7.8] - 2026-05-24

PATCH release. v7.7.0 LSP acceptance criterion #5: system prompt now
instructs agents WHEN to call the LSP grounding tools.

### Added

- `LSP_GROUNDING_INSTRUCTION` in both bash (`autonomy/run.sh:9405`) and
  TS (`loki-ts/src/runner/build_prompt.ts:222`) prompt templates. The
  instruction tells agents: (1) before writing any reference to a symbol
  not already read, call `lsp_check_exists`; (2) after editing a file,
  call `lsp_get_diagnostics`; (3) for name-based definition lookup, call
  `lsp_find_definition_by_name`. Skip silently when LSP server absent.
- Injected in all 6 prompt-stitch sites (4 legacy `echo` modes + 2
  static-first paths -- degraded + full). Cache-stable: lives in the
  cache prefix so first-call cost is paid once.

### Verified

- Bash + TS prompt outputs both contain the LSP_GROUNDING line
- 60/60 build_prompt parity fixtures regenerated and pass (bash + TS
  byte-identical)
- 23/23 local-ci PASS
- The instruction text references the exact MCP tool names registered
  by mcp/lsp_proxy.py so agents can invoke them without guessing

### NOT tested in this release

- Whether real agents actually call `lsp_check_exists` in practice
  (the instruction is in the prompt; behavior change requires running
  real sessions with the lsp-proxy MCP server active + a fabricated-
  symbol test case)
- The 30% retry-reduction benchmark from v7.7.0 acceptance #2 is still
  pending (UT2-5)

## [7.7.7] - 2026-05-24

PATCH release. Real-user end-to-end validation surfaced 3 bugs in the
B-3 memory-enrichment chain that synthetic tests had missed. All fixed.

### Fixed

- **B-3a v2 (non-git projects)**: v7.6.4 capture-on-completion only
  worked when target_dir was a git repo. Real-user test on
