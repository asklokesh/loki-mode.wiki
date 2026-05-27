# Changelog

See [CHANGELOG.md](https://github.com/asklokesh/loki-mode/blob/main/CHANGELOG.md) for complete history.

---

# Changelog

All notable changes to Loki Mode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

(none)

## [7.7.15] - 2026-05-27

PATCH release. **Critical audit chain verification fix.** The wiki and
README claim "SHA-256 chain-hashed tamper-evident audit entries." The
write side correctly chained across rotated daily log files via
`_recover_last_hash`. The verify side always started from genesis
`"0"*64`, so any audit log beyond the first-ever silently failed
verification (false negative). Empirically reproduced on real
`~/.loki/dashboard/audit/audit-2026-05-04.jsonl` (595 entries; the
verifier returned `valid=False` while the chain was actually intact).

### Fixed

- **`dashboard/audit.py::verify_log_integrity`**: now accepts an
  optional `start_hash` parameter (defaults to genesis for backward
  compat); returns a new `last_hash` field for chain threading;
  fixed a pre-existing None-return bug on empty files.
- **New `dashboard/audit.py::verify_all_logs()`**: walks
  `AUDIT_DIR/audit-*.jsonl` in mtime order (NOT lexicographic --
  rotated files have name shape `audit-DATE.HHMMSS.jsonl` which sorts
  BEFORE `audit-DATE.jsonl` because `.1 < .j` in ASCII; the prior
  global glob would have broken chain ordering for any user who hit
  size-based rotation). Threads chain hash across files. Skips
  pre-integrity-era files (integrity hashing was enabled mid-history;
  pre-integrity logs have no `_integrity_hash` field). Returns
  aggregate dict with `valid`, `files_checked`, `files_skipped`,
  `entries_checked`, `first_tampered_file`, `first_tampered_line`,
  `genesis_file`.
- **`dashboard/api_v2.py::verify_audit_integrity` endpoint**: was
  also calling `verify_log_integrity` per-file without threading
  `start_hash`, so the `/audit/verify` HTTP endpoint gave callers a
  false sense of security. Now delegates aggregate verdict to
  `verify_all_logs()`; per-file breakdown still returned for operator
  visibility but uses mtime sort + threaded `start_hash`.
- **Pre-integrity skip**: `_file_has_integrity()` helper peeks line 1
  for `_integrity_hash`; files without it are silently skipped from
  the chain. Reported in response as `files_skipped` count for
  transparency.

### Added

- `tests/test-audit-chain-cross-file.sh` (5/5 PASS):
  - `verify_all_logs` on real production audit dir reports
    `valid=True, files_checked=23, files_skipped=2,
    entries_checked=8872, genesis=audit-2026-02-14.jsonl`
  - Synthetic 2-file chain validates across rotation
  - Tampering on line 2 detected at correct file + line
  - Single-file `verify_log_integrity` backward-compat (no
    `start_hash`) still works on the genesis-anchored first file
  - Rotated file with `audit-DATE.HHMMSS.jsonl` name sorts in mtime
    order (locks in the council-flagged regression)

### Verified

- Council: 2 Opus + 1 Sonnet unanimous APPROVE after 1 fix cycle.
  Opus 1 APPROVE first-pass with non-blocking notes. Opus 2 CONCERN
  on (a) dead code at function tail, (b) rotated file lexicographic
  sort -> both fixed, re-review APPROVE. Sonnet CONCERN on (a) same
  dead code, (b) api_v2.py endpoint not using new function -> both
  fixed, re-review APPROVE.
- Local-CI 23/23 PASS first attempt after fixes.

### NOT tested

- Concurrent writers during `verify_all_logs` walk (no file locking;
  best-effort snapshot; `verify_all_logs` may false-negative on a
  partial last line if log_event fires mid-read). Document as
  "verify when quiescent" assumption.
- Mid-stream pre-integrity boundary (file whose line 1 has no hash
  but later lines do, e.g. from operator toggling
  `LOKI_AUDIT_NO_INTEGRITY`). `_file_has_integrity` only peeks line 1
  so such a file would be wrongly skipped entirely. Realistic only
  with manual env-var flipping.
- Real npm-installed package end-to-end smoke (will run post-publish).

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
