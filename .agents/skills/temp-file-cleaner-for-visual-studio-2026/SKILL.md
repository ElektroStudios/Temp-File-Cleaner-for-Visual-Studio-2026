---
name: temp-file-cleaner-for-visual-studio-2026
description: Maintain and audit the VB.NET net48 Visual Studio 2026 extension that cleans recognized temporary files on last-participating-package disposal. Use for cleanup rules, filesystem containment, lease coordination, logging, AsyncPackage lifecycle, xUnit v3, VSSDK build, VSIX and release changes.
---

# Temp File Cleaner for Visual Studio 2026

## Required reading
Read these complete references first, not just this index:
- [Coding standards](references/coding-standards.md): owner's full general engineering conventions.
- [Repository and standards](references/repository-and-standards.md): actual projects, dependencies, and baseline.
- [Safe cleanup boundaries](references/safe-cleanup-boundaries.md): mandatory safety contract for every task.
Then read every reference relevant to the requested change (all for a broad audit):
- [Cleanup rules and traversal](references/cleanup-rules-and-traversal.md)
- [Lease coordination](references/lease-coordination.md)
- [Package lifecycle and logging](references/package-lifecycle-and-logging.md)
- [Testing and verification](references/testing-and-verification.md)
- [Lessons and regressions](references/lessons-and-regressions.md)
- [Delivery and release](references/delivery-and-release.md)

## Workflow
1. Inspect the current tree, project compile lists, tests, CI and user changes; the recorded baseline is evidence, not a reason to overwrite later changes.
2. Identify affected behavior, ownership, failure modes and safety boundaries. For review, find concrete defects proactively and prioritize unintended deletion and concurrency before cosmetic issues.
3. Add focused regression cases with independently derived expectations and actual filesystem effects in owned fixtures. Fix root causes only within scope; preserve accepted behavior and document changes. No real cache cleanup as a smoke test.
4. Check net48 compatibility, VSSDK threading and actual dependencies. Validate at the strongest available level without inventing results. Report blocked checks, platform differences and remaining risks.
5. Follow the requested delivery scope; default to changed files with exact relative paths for implementation tasks. Do not bump version for skill-only or test-only changes unless requested. Update changelog for actual behavior fixes as authorized.
