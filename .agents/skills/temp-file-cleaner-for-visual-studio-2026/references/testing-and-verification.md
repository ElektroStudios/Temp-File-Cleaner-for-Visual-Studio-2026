# Tests and verification

- Preserve net48-only xUnit v3; modern SDK used for compilation is not the target framework. Use typed TheoryDataRow/InlineData, precise assertions, meaningful independent expected values, no duplicated production predicates masquerading as tests, no ignored analyzer warnings. Keep platform-specific cases conditionally compiled: Windows defines `WINDOWS_TESTS=-1`; Unix variant includes four libc symlink cases and one linked-local-root case, Windows variant includes one exclusive sharing test. Do not use SkipUnless to expose irrelevant Unix cases as five skipped/warning entries on Windows. Do not remove real Windows-only sharing coverage to obtain a green portable result.
- `CleanupRulesTests` exercises both categories with positive/negative names and ASCII boundaries; `CleanupRunnerTests` uses actual filesystem effects; `LeaseCoordinatorTests` exercises storage, corrupt/deleted registry, PID identity, gate exclusion and failure; `PlatformFileSystemTests` covers links or sharing; `TextWriterServiceTests` covers 100 concurrent complete lines, UTF-8 bytes (Unicode/empty/Nothing), missing-directory failure recovery, initialization cancellation and null path. `TestDirectory` owns GUID-named temporary fixtures. Source inventory: 18 Fact and 7 Theory attributes including mutually exclusive branches; actual discovered cases depend on platform and MemberData. Historical 223 total (222 passed, one skipped on Linux/Mono) predates conditional compilation; later reported 222 passed/zero skipped, not a new verification or Windows result.
- Tests link CleanupRules, CleanupRunner, TextWriterService, VsInstanceLeaseCoordinator from production; no VSSDK dependency. Actual AsyncPackage, service callback and VSIX manifest are not exercised by these linked tests. Do not pretend compilation of linked sources proves host behavior. Add focused contract checks or isolated lifecycle seams when requested, not fake tests for framework internals.
- Preserve fixture isolation even if a candidate path is redirected; avoid cleanup of real Temp/LocalAppData and production lease storage. `TestDirectory.Dispose` currently recursive-deletes only its own root; links must be detached first and fixture paths contained. Use no real IDE/foreign process termination; process tests may inspect current process and owned children. Assert negative sentinels outside eligible directories, verify file contents as well as existence and error reports. No assertion that only tests a copied implementation.
- Specific missing regression: historical final answer claimed Roslyn test added, current suite tests `Roslyn/AnalyzerAssemblyLoader` but not `AnalyzerPathResolver`, arbitrary descendants and complete Roslyn root removal. Add a dedicated fixture with both branches, unrelated sibling, non-CodeAnalysis files, and asserts for removal of whole tree and retention of outside sentinel. Add Roslyn to positive name matrix with case variants. Windows junction and ancestor-reparse tests are not currently present; Unix symlink tests are not proof for Windows. Add Windows owned fixtures without requiring global system changes or mandatory elevation; if unavailable report limitation.
- Other useful tests: deep trees and no recursive root deletion, active log within candidate tree, locked child/sibling outcomes, dangling/changed reparse identity, corrupt UTF-8 lease records, same PID duplicate coordinators, abandoned mutex, callback failure/registration after timeout, per-instance logging contract and service callback/lifecycle failure. Avoid timing-only flaky concurrency assertions; use signals/barriers and bounded waits, ensure worker cleanup.

## Reproducible verification
Read actual CI and installed SDK availability first. If explicitly static-only, do not execute these commands. On Windows with VS2026/VSSDK and .NET 10 SDK, from repository root in Developer PowerShell:

```powershell
$solution = 'Source/Temp File Cleaner VS2026.slnx'
$tests = 'Source/Temp File Cleaner VS2026.Tests/Temp File Cleaner VS2026.Tests.vbproj'
$check = 'Source/Temp File Cleaner VS2026.CompileCheck/Temp File Cleaner VS2026.CompileCheck.vbproj'
nuget restore $solution
if ($LASTEXITCODE -ne 0) { throw 'Restore failed.' }
msbuild $solution /p:Configuration=Release /warnaserror
if ($LASTEXITCODE -ne 0) { throw 'Solution build failed.' }
dotnet test $tests -c Release --logger trx --results-directory TestResults
if ($LASTEXITCODE -ne 0) { throw 'Tests failed.' }
dotnet build $check -c Release --warnaserror
if ($LASTEXITCODE -ne 0) { throw 'CompileCheck failed.' }
```

On Linux the existing workflow compiles both SDK-style net48 projects with `dotnet build ... --configuration Release --warnaserror`; it does not run them. If a compatible Mono runner exists, record actual command/runtime and results separately. Do not force unsupported framework migration, alter NuGet .targets or suppress NU/TFM warnings to enable execution. Actual VSIX packaging requires the appropriate VSSDK tools, and safe host integration requires explicit authorization and isolated roots. Check Debug as well when relevant.

Inspect TRX, not only exit code; report actual discovered/executed/passed/failed/skipped counts and any omitted or not-built branches, SDK/OS/configuration and warnings. For example, read `Get-ChildItem -LiteralPath 'TestResults' -Filter '*.trx' -Recurse` and parse XML ResultSummary/Counters. Do not claim zero tests equals successful coverage. Distinguish stale historical logs, portable source compilation, real solution build, VSIX inspection, and runtime verification. No build/test was executed in the skill creation session.
