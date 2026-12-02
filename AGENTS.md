# CRC-32 Calculator for Windows

## Mandatory Project Skill

Use `crc32-calculator-for-windows` for all work on this repository: implementation, review, bug fixes, refactoring, tests, documentation, build and release preparation.

Select exactly one local copy, using the native skill mechanism where available:

- OpenAI Codex and compatible agents: `.agents/skills/crc32-calculator-for-windows/SKILL.md`.
- Claude Code: `.claude/skills/crc32-calculator-for-windows/SKILL.md`.
- Other agents: prefer their supported discovery mechanism; otherwise use the `.agents/skills/` copy.

If the preferred copy is unavailable, use the identical technical counterpart if available. Do not combine copies. Resolve references relative to the selected skill directory. If no copy is accessible, report that limitation rather than inventing instructions.

## Non-negotiable requirements

- Preserve IEEE CRC-32 correctness, exact byte counts, cancellation, file handle release and responsive UI. Never modify input files during checksum calculation.
- Keep .NET Framework 4.8 compatibility, the current project registration/dependencies and MSTest infrastructure. Preserve original light appearance, high contrast, native path handling and Win32 ABI safety.
- Use the actual supplied worktree/project files as authority; do not resurrect obsolete package or build configurations. Read relevant references and follow the skill's Definition of Done.
- Follow explicit user constraints, including static-only or explanation-only work. Preserve uncommitted changes. Never commit, push, publish or release without authorization.
- Report only actual static checks, builds and test results, including skips and blocked checks. Managed substitutes and compilation are not native Windows verification.
- Keep technical skill copies byte-identical whenever updating either one. The private `.claude/skills/crc32-calculator-for-windows/NOTES.md` is intentionally local only: never load it as technical guidance, copy it into the other skill, stage it or include it in public deliveries. Do not change `.gitignore` to enforce this.
