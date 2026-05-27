# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.7.14] - 2026-05-27

PATCH release. **Critical LSP regression fix** that has been silently
broken since v7.7.0. `lsp_get_diagnostics` returned an empty array
unconditionally because `LSPClient` had no notification reader thread
and `request()`'s busy-read loop dropped every `publishDiagnostics`
notification. Surfaced by codebase audit (see `/Users/lokesh/git/loki-
plan/AUTONOMI-100M-STRATEGY.md` section 1.1 and `docs/plans/UT2-6-LSP-
DIAGNOSTIC-BROADCAST.md` section 3).

### Fixed

- **`mcp/lsp_proxy.py::LSPClient`**: spawned a dedicated notification
  reader thread (daemon) at the end of `start()` that owns
  `proc.stdout` and routes JSON-RPC responses to per-request `Queue`
  instances keyed by request id. `request()` now writes to stdin and
  parks on its Queue with timeout, instead of reading stdout directly
  (which dropped notifications). `textDocument/publishDiagnostics`
  notifications populate `self.pending_diagnostics: Dict[uri, list]`.
- **Reader thread lifecycle**: re-spawn after subprocess crash now
  cleanly stops + joins the old reader, closes stale stdout to unblock
  the read, drains any pending request waiters with an error sentinel,
  and clears `pending_diagnostics` + `_opened_uris` + `_initialized`.
  No thread leak.
- **Silent reader death drain**: on any reader exit path (stop signal,
  EOF, exception), the `finally` block drains all outstanding request
  waiters with `{'error': {'message': 'LSP reader thread exited: ...',
  'request_id': rid}}` so callers fail fast (was: hang full 5s timeout)
  and logs a warning with exit reason + drained count.
- **`lsp_get_diagnostics` consumer**: poll budget bumped from 250ms
  (5×50ms) to 1s (20×50ms) matching the docstring claim. Removed
  defensive `hasattr` fallback now that `pending_diagnostics` is
  guaranteed on the class.

### Added

- `tests/test-lsp-diagnostics-regression.sh`: 5/5 PASS including
  structural check, end-to-end fake-LSP publishDiagnostics flow via
  reader thread, request routing via per-id Queue, reader-death drain
  test (kills subprocess mid-request, asserts error returned <1.5s
  instead of hanging full 5s+), re-spawn thread-leak test (asserts
  old reader replaced by new on subprocess crash).

### Verified

- Council: 2 Opus + 1 Sonnet unanimous APPROVE. Opus 2 initial CONCERN
  on (a) re-spawn thread leak and (b) silent reader death → both
  remediated with reproducer tests → re-review APPROVE.
- Test 5/5 PASS locally; AST clean; bash -n clean.

### NOT tested

- Live pyright/typescript-language-server/gopls/rust-analyzer/jdtls
  end-to-end with real diagnostics (LSP binaries not all on local
  PATH; synthetic fake-LSP subprocess in test proves the wire protocol
  routing works correctly).
- Pyright cold-start (3-6s per upstream docs) vs the 1s poll budget in
  `lsp_get_diagnostics`. First call on cold pyright may return empty;
  re-calling after warm should return diagnostics. Not a regression
  (v7.7.0-v7.7.13 returned empty unconditionally regardless of warmth).

### Strategy context

Strategy doc at `/Users/lokesh/git/loki-plan/AUTONOMI-100M-STRATEGY.md`
identifies this as the credibility-tax fix that must ship before any
sales demo. Repo location is intentionally outside the repo to avoid
public commit; the fix itself is shipped here as a normal PATCH.

## [7.7.13] - 2026-05-27

PATCH release. Two user-reported P0 bugs on real-user smoke from npm
and Docker.

### Fixed

- **`loki start` (no PRD) crashes with `args[@]: unbound variable`**
  on bash 3.2 (macOS default). User repro on `~/git/anonima`:
  ```
  $ loki start
  Generate PRD from codebase and start? [Y/n] Y
  Starting Loki Mode...
  .../autonomy/loki: line 1551: args[@]: unbound variable
  ```
  Root cause: under bash 3.2 + `set -u`, `"${args[@]}"` on an empty
  array throws "unbound variable". The "no PRD" code path never
  populated `args`, so the exec at line 1551 (and the sandbox exec at
  line 1451, and the trigger server nohup at line 11302) fired the
  bug. Fixed by switching to the safe expansion pattern
  `${args[@]+"${args[@]}"}` which only expands when the array is
  defined-with-elements. Sites without potential-empty risk
  (run_args initialized non-empty, etc.) left unchanged.

- **`docker run --rm asklokesh/loki-mode start` exits without taking
  input.** User repro:
  ```
  $ docker run --rm asklokesh/loki-mode start
  Generate PRD from codebase and start? [Y/n] %
  ```
  Root cause: user did not pass `-it` so stdin is closed. The `read
  -r confirm` returned EOF with empty string; the cmd_start fell
  through to the same args[@] bug above. Now the cmd_start prompt
  detects `[ ! -t 0 ]` (non-TTY stdin) and auto-confirms with a
  clear warning that suggests `docker run -it` or
  `LOKI_AUTO_CONFIRM=true`.

### Added

- `tests/test-empty-args-no-prd.sh` (6/6 PASS): asserts the safe
  expansion pattern works on bash 3.2 semantics; asserts the old
  pattern correctly fails (proving the bug exists); greps for any
  remaining unsafe exec/nohup/eval array expansions in autonomy/loki;
  verifies the non-TTY auto-confirm branch + `-t 0` check are
  present; bash -n syntax validation.

### Verified

- End-to-end reproducer in /tmp/loki-bug-repro: both the user's TTY
  scenario AND Docker scenario (`< /dev/null` to simulate closed
  stdin) now get past the previously-crashing point and show the
  Loki ASCII banner instead of the args[@] error.
- 6/6 unit assertions on bash 3.2.
- Real-user repro path manually executed: `loki start` from a fresh
  directory with no PRD on bash 3.2 + `< /dev/null` (docker emul) =
  no crash, clear warning, auto-confirmed.

### NOT tested

- Live Docker pull + run of v7.7.13 image (Docker daemon not
  running on the local machine; relies on Release workflow
  publish-docker job to push the image, and on the user re-running
  `docker run --rm asklokesh/loki-mode:7.7.13 start` from their own
  Docker setup to confirm).
- `loki start <bad-prd-path>` and other error paths that may have
  similar empty-array exec paths (only the user-reported sites
  were audited).

## [7.7.12] - 2026-05-24

PATCH release. UT2-13 bash-vs-bun route parity fix surfaced by real-user
