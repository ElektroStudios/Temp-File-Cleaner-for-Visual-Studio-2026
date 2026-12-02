# Temp File Cleaner for Visual Studio 2026

## Mandatory project skill
Use `temp-file-cleaner-for-visual-studio-2026` for all work on this repository: implementation, review, fixes, refactoring, tests, documentation, build and release preparation.
Select exactly one local copy, using native discovery when available:
- OpenAI Codex and compatible agents: `.agents/skills/temp-file-cleaner-for-visual-studio-2026/SKILL.md`.
- Claude Code: `.claude/skills/temp-file-cleaner-for-visual-studio-2026/SKILL.md`.
- Other agents: use their supported discovery mechanism or the `.agents/skills/` copy.
If the preferred copy is unavailable, use the identical alternative. Never combine copies. Resolve references relative to the selected SKILL.md. Report missing instructions; never invent compliance.

## Non-negotiable requirements
- Read the complete coding standards, safety boundaries and repository reference before working. Explicit current user instructions and more specific project contracts take precedence over general conventions.
- Keep cleanup bounded to recognized entries under the configured roots. Preserve unrelated files, active logs, storage roots and reparse points. The entire recognized top-level Roslyn tree is intentionally eligible; never restore a global compiler-DLL search or silently narrow Roslyn to one subdirectory.
- Destructive cleanup requires a valid, still-present last participating lease; hold the coordination gate for the entire cleanup. A cancelled close, missing/corrupt registration, or uncertain coordination must not authorize deletion. Do not equate participating processes with every Visual Studio instance.
- Keep production, tests and CompileCheck on net48. Preserve xUnit v3, the current Windows/Unix conditional test discovery, active resource dependencies and VSIX contracts. Do not hide VSSDK threading warnings or reintroduce SemaphoreSlim in production.
- Never run cleanup on actual user caches, production lease storage, or a normal Visual Studio instance during ordinary tests. Use isolated temporary fixtures and unique mutex names. Respect static-only requests; distinguish portable builds, actual Windows execution and VSIX integration.
- Preserve unrelated work and existing project files. Do not commit, push, publish, install or release without explicit authorization. Keep technical skill copies byte-identical. Private NOTES.md is not a technical instruction: do not copy it into shared documentation or stage/publish it. Do not edit .gitignore for it.
