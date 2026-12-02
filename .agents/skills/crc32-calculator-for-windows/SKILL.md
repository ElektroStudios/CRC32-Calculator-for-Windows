---
name: crc32-calculator-for-windows
description: Develop, review, fix, refactor, test, document or release CRC-32 Calculator for Windows (VB.NET, .NET Framework 4.8, WinForms). Covers native CRC-32, asynchronous file I/O, cancellation, progress, extended-length paths, Win32 interop, light/dark theming and MSTest. Use for revisar, corregir, optimizar, crear tests, modo oscuro, rutas largas or cambios de esta aplicación.
---

# CRC-32 Calculator for Windows

Preserve the utility's small, single-file workflow and correctness. A checksum must represent the exact bytes read, never a partial or canceled result. Keep the UI responsive and restore its original light appearance exactly. Use the actual supplied source, not historical versions of files.

## Required workflow

1. Read [repository and standards](references/repository-and-standards.md). Inspect the current worktree/archive, project files and relevant tests; identify user changes and intended scope. Treat explicit user constraints (including static-only or explanation-only) as authoritative.
2. Before editing, read the relevant references below in full. Read [lessons and regressions](references/lessons-and-regressions.md) for every source or project change. Read testing and delivery guidance before verification or delivery.
3. Trace the affected call chain, including UI events, cancellation, native buffers, resources and test contracts. Reproduce the problem with isolated fixtures where feasible; separate evidence from hypotheses. Prefer focused changes and shared helpers over parallel implementations.
4. Add or strengthen regression tests using the existing MSTest project. Never silently weaken a valid test, change the CRC algorithm, undo the project migration or introduce a new UI design merely to make tests pass.
5. Verify only with available, authorized tools. Windows runtime tests are distinct from reference-assembly compilation or managed substitutes. Report real counts, failures, skips, warnings and blockers.
6. Deliver only the requested files/patch or apply edits to the authorized worktree. Give an English commit title/body after code changes. Do not commit, push or release without explicit authorization.

## Reference map

| Reference | Read when |
| --- | --- |
| [repository-and-standards.md](references/repository-and-standards.md) | Every task; paths, frameworks, project registration, style. |
| [checksum-and-streaming.md](references/checksum-and-streaming.md) | CRC algorithm, native calls, buffer selection, file I/O, progress, cancellation. |
| [paths-and-native-interop.md](references/paths-and-native-interop.md) | File paths, metadata, native signatures, buffer ownership and formatting. |
| [workflow-and-ui.md](references/workflow-and-ui.md) | Form events, commands, drag/drop, concurrency, error handling and lifecycle. |
| [windows-theming-and-rendering.md](references/windows-theming-and-rendering.md) | DWM, system theme, property snapshots, ToolStrip, progress bar and tooltips. |
| [testing-and-verification.md](references/testing-and-verification.md) | Regression tests, Windows verification, CI and limited non-Windows checks. |
| [lessons-and-regressions.md](references/lessons-and-regressions.md) | Historical bugs, project migration, known risks and test pitfalls. |
| [delivery-and-release.md](references/delivery-and-release.md) | Changed-file ZIPs, versioning, documentation, release and Git. |

## Definition of Done

- [ ] Scope and real baseline established; no unrelated changes or legacy package configuration reintroduced.
- [ ] CRC-32/ISO-HDLC output, byte counts, buffer boundaries, cancellation and file handle release preserved for affected paths.
- [ ] UI state is consistent on success, failure, cancellation, repeated input and closure; no stale callbacks or cross-thread access introduced.
- [ ] Existing light/dark/high-contrast behavior, native signatures, extended paths and resource ownership preserved.
- [ ] Regression tests cover the changed contract, with an independent oracle where appropriate; actual verification limitations stated.
- [ ] Project registrations, versions, changelog, documentation and delivery reviewed as applicable; no unauthorized Git actions.
