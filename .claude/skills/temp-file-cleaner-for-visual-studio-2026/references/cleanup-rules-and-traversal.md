# Cleanup rules and traversal

## Exact recognition at the baseline
`CleanupRules.IsDirectory` / `IsFile` are pure predicates on names, return False for Nothing/empty, use ordinal case-insensitive prefixes/names with explicit ASCII character sets. Do not interpret these as general path validators or ownership proof.

| Directory family | Accepted form |
|---|---|
| Exact names | NuGetScratch, Roslyn, servicehub, SymbolCache, TFSTemp, VBCSCompiler, VisualStudioSourceGeneratedDocuments, VS, VSFeedbackIntelliCodeLogs, VSGitHubCopilotLogs, VSLogs, VsTempFiles, WPF |
| pkg- | Six ASCII alphanumeric characters after prefix |
| MSBuildTemp | 32 ASCII hex characters after prefix |
| vs.mcj | Ten ASCII decimal digits after prefix |
| Report. | Guid.TryParseExact format D on suffix |
| VS. | Guid.TryParseExact format B on suffix |

| File family | Accepted form |
|---|---|
| Cleaner logs | AutoTempFileCleaner_VS2022_ or AutoTempFileCleaner_VS2026_, exactly 18 ASCII digits, .log |
| Download logs | dd_ prefix and .log suffix (no other validation) |
| Diagnostic sessions | Report + eight digits + hyphen + four digits + .diagsession (not calendar validation) |
| Temporary files | dev or TFR + at least three hex characters + .tmp |
| Startup files | startup + ten ASCII digits, arbitrary remaining suffix permitted by current implementation |

- Reject generic 8.3 names, arbitrary GUID filenames, .vsix packages and arbitrary Microsoft.CodeAnalysis*.dll names at root; no `[A-z]` (punctuation), no broad wildcard or regex accepting non-ASCII digits. Preserve existing exact accepted families unless an authorized behavior fix changes one. Tests must include exact length, punctuation, suffix and category negatives. Guid.TryParseExact runtime behavior is the actual baseline; do not overstate strictness beyond it.
- `CleanupRunner.New` resolves temp/local/log to full paths and requires reporter. `Run` scans top-level temp once, visits only selected entries, additionally targets `Temp/VisualStudio/copilot-vs` and `LocalAppData/Microsoft/VisualStudio/SettingsLogs`. These are recognized subtrees, not permission to delete their parent directories. The entire top-level `Temp/Roslyn` subtree is now eligible, irrespective of descendants' names/extensions, including AnalyzerPathResolver, AnalyzerAssemblyLoader, cache, shadow and non-Roslyn-named DLLs. No special-case AnalyzerAssemblyLoader is required in Run.
- `VisitRoot` currently snapshots GetFileSystemInfos; `DeleteEntry` visits children individually then calls Directory.Delete(recursive:=False). Preserve active log by ordinal-ignore-case full path, call IsSafePath for ancestors, report `SKIPPED REPARSE POINT:`, `SUCCESS:`, `ERROR:`, `ACCESS DENIED:` as appropriate. Missing paths are no-ops. Unrelated root directories are not searched. For changes, prefer bounded iterative postorder traversal rather than current recursion; do not substitute Directory.Delete(True). Do not pump STA messages while holding a destructive coordination gate.
- Candidate defects: path check/existence/enumeration/deletion are separate operations (TOCTOU), existing-only checks may miss dangling links, alternate aliases, inaccessible paths or reparse substitutions. Explicit root containment and Windows identity checks deserve independent tests. Directory.Exists/File.Exists suppress some errors and may hide a failure as missing. Very deep trees can overflow recursion; per-node ancestor probing and full directory snapshots cost time/memory. Reporting failures can interrupt traversal; keep diagnostic failures separate from deletion outcomes.
- Broad exact names like WPF/VS and dd_*.log or startup+digits can collide with another producer. Do not label such matches verified VS ownership. Narrow only with evidence and user approval, not by silently dropping accepted Roslyn coverage.
