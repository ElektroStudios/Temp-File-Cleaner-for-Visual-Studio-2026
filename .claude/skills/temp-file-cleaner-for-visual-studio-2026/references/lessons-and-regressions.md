# Lessons and regression ledger

## Provenance and applied changes
- Read all 13 main-history commit messages. `171d62ed45460c8a4ef924c78e408b74f6af938c` (fix: safeguard temporary file cleanup and add xUnit v3 tests) has the main refactor and validation body. Earlier `9b1289ea79bf2e0d1d325d39d6034d847d382005` added System.Resources.Extensions; it remains active. Earlier initial release `2657fd4d6e28a14b897e0a7371ad998242cf1762`. Use current source over stale changelog/commit descriptions.
- Supplied historical conversation (729 rendered lines) switches to this extension around lines 464–474; lines 510–728 are relevant. Ignore the XML Doc and Snippet Tool-specific tests, DTE, snippets, editor operations and VSCT. Retain only genuinely shared engineering lessons. The private chat link is local notes only, not a dependency or technical reference.

| Historical failure or decision | Required regression protection / actual status |
|---|---|
| Generic 8.3 matches could delete document.txt/accounts.csv | Negative fixtures for generic names and arbitrary DLLs; narrow top-level recognition. |
| `[A-z]` included punctuation | ASCII sets, exact lengths and explicit GUID formats. |
| Global compiler-DLL/startup recursive searches | Never inspect unrelated trees; preserve nested sentinels. |
| Unbounded force deletion and reparse traversal | Skip candidate/ancestors and keep storage roots; individual errors must not abort independent siblings. |
| QueryClose can be cancelled | Cleanup during disposal only after registration; test lifecycle boundary. |
| Unregistered or repeated instance cleanup | Persisted own lease, last live lease and gate held through deletion. |
| Corrupt lease data could authorize deletion | Validate complete file; uncertain process identity remains live; preserve state on probe failure. |
| Direct truncation of live lease file | Sibling temp + replace/move; test failed writes and residual files. |
| Unnecessary shell lookup and async UI capture | Cancellation-aware service init, explicit UI switch only for shell needs. |
| `WritesUtf8WithoutBom(Nothing)` passed on Mono but failed on Windows | Normalize null line before write. Current code writes empty line synchronously on worker; retain InlineData(Nothing). |
| Five irrelevant Unix skip warnings | Conditional WINDOWS_TESTS compilation, not warnings suppression or deleting platform coverage. |
| VSSDK banned SemaphoreSlim | Current worker-only SyncLock Object; do not reintroduce banned symbol or suppress diagnostic. |
| Roslyn AnalyzerPathResolver omitted after narrowing traversal | Whole recognized Roslyn tree now selected, no special AnalyzerAssemblyLoader-only deletion. Current tests do not fully cover this fix. |
| ServiceHub and VSLogs locked | Distinguish attempted deletion from no matching rule; sharing errors retained/reported, no force removal. |
| SettingsLogs reparse skipped | Preserve safe boundary; clarify ancestor in diagnostics rather than following link. |
| Obsolete InstalledProductRegistration and stale metadata | Removed; assembly/VSIX versions aligned and net48 prerequisite. |
| Baseline deliberately failing tests | Historical evidence only; do not import Baseline into solution or release. |

## Audit priorities (static candidates, not reproduced)
1. High: reparse/path identity TOCTOU and relative-root aliases, including dangling links; current ancestor checks are useful but not atomic. Preserve fail-closed safety. Avoid destructive traversal of real paths even when testing this risk.
2. High: lease mutex namespace vs shared per-user file across sessions, duplicate coordinators in one process, initialization/disposal synchronization. A registered lease does not prove all IDE processes are tracked. Verify behavior before revising coordination.
3. High: arbitrary matching names may belong to other producers; validate proposed scope and do not broaden cleanup to all temp files. Full Roslyn deletion is an explicit user requirement, not general ownership proof.
4. High: synchronous mutex wait on VS main thread and Dispose/report waiting for worker tasks. Bound resource use, preserve cancellation and mutual exclusion. Never weaken gate or use banned synchronization/suppression to make CI pass.
5. Medium: recursive traversal, repeated ancestor checks, snapshots and per-item log open/close; measure performance and use iterative safe traversal where justified. Active log exclusion is only textual path and current instance; review aliases/other instance logging.
6. Medium: File.Exists/Directory.Exists hide some errors, permissive decoding/blank leases, cleanup temp exception masking, filename timestamps and non-FIFO logger. Distinguish absent from inaccessible and missing from corrupt. Preserve original failures.
7. Coverage: missing dedicated Roslyn root regression, Windows link tests and actual AsyncPackage lifecycle tests. CompileCheck differs from production SDK and includes excluded NativeMethods; verify actual VSIX before claiming host compatibility. Existing changelog covers null normalization but does not explicitly mention later Roslyn whole-tree and banned-symbol corrections; document only when an actual documentation/release task is requested.

No issue above is a requirement to preserve a defect. Re-check actual latest implementation, obtain independent evidence, then fix with focused regressions within user scope. The historical Linux/Mono results do not certify Windows behavior, as the null-line failure demonstrates.
