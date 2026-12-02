# Repository map and engineering standards

## Baseline and authority

Repository: https://github.com/ElektroStudios/CRC32-Calculator-for-Windows

Reference snapshot: `main`, `f73dde505cbe52d0670f0213c3a38337ee4a455d` (2026-11-10), application 1.0.2.0. This is historical orientation, not a pinned requirement for later tasks. Inspect the actual provided checkout/ZIP first. A local file or project supplied by the maintainer takes precedence over a stale remote snapshot. If they differ, preserve local changes and report the divergence; never overwrite or automatically reset/pull/merge.

## Real paths (relative to repository root)

- `Source/CRC-32 Calculator.slnx`: solution containing two projects.
- `Source/CRC-32 Calculator/CRC-32 Calculator.vbproj`: classic VB WinExe, .NET Framework 4.8, AnyCPU, Prefer32Bit false; empty RootNamespace, startup `My.MyApplication`. Explicit Compile/EmbeddedResource/None entries. Both Debug and Release use `bin/AnyCPU/` subdirectories.
- `Source/CRC-32 Calculator.Tests/CRC-32 Calculator.Tests.vbproj`: SDK-style net48, AnyCPU, Prefer32Bit false, assembly name `CRC-32 Calculator.Tests`, direct project reference, MSTest.TestAdapter and MSTest.TestFramework 4.5.2, Microsoft.NET.Test.Sdk 18.11.0 at the reference snapshot. It uses SDK default source inclusion. Do not replace MSTest with xUnit.
- Under the application project: `Form1.vb`, `Form1.Designer.vb`, `Form1.resx`, `AppGlobals.vb`, `App.config`, `app.manifest`, `My Project/AssemblyInfo.vb`, `Resource1.resx`, `Resource1.Designer.vb` and `Resources/`.
- `devcase/`: `UtilChecksum.vb`, `UtilStream.vb`, `BufferSizes.vb`, `NativeMethods_NtDll.vb`, `NativeMethods_ShlwApi.vb`, `NativeMethods_DwmApi.vb`, `NativeMethods_User32.vb`, `Win32LibNames.vb`, `DwmWindowAttribute.vb`, `StrFormatByteSizeFlags.vb`.
- `helpers/`: `FileInfoHelper.vb`, `PathHelper.vb`.
- `theming/`: `DarkThemeColors.vb`, `DarkToolStripRenderer.vb`, `ThemeApplier.vb`, `WindowsThemeHelper.vb`.
- `user controls/TextToolStripProgressBar.vb`: custom status-strip progress item. Preserve the actual lower-case directory spelling and embedded spaces.
- Root documentation/CI: `README.md`, `Docs/CHANGELOG.md`, `Images/`, `.github/workflows/build.yml`, `appveyor.yml`, `# Inno Setup source-code.zip`, `.gitattributes`, `.gitignore`.

## Project and compatibility rules

- The current classic project has no third-party PackageReference or packages.config entries; references include System, System.Core, System.Drawing, System.Numerics, System.ValueTuple and System.Windows.Forms. Earlier packages.config migration and later removal of System.Resources.Extensions are deliberate. Never resurrect legacy HintPath/Import/EnsureNuGetPackageBuildImports or add a package just to make a foreign toolchain work.
- Add new production VB files exactly once to the existing classic project's Compile list, preserving SubType/DependentUpon/resource metadata. New test files use SDK default globbing. Verify case and path existence; do not treat conditional or wildcard MSBuild items as if they were evaluated by a simple XML parser.
- Preserve assembly name, InternalsVisibleTo("CRC-32 Calculator.Tests"), application manifest (asInvoker, Windows compatibility, dpiAware and longPathAware), resource names and designer compatibility. Do not change project type, platform or namespace without a task-specific reason.
- net48 is the production API boundary. Do not introduce Span/Memory APIs, modern ThrowIf helpers, modern FileStream overloads or other APIs unavailable in net48. Use compile-time-compatible alternatives rather than adding packages to emulate unrelated modern APIs.

## Coding style

- Source, comments, XML docs, tests, UI, error messages, changelog and commit text in English; communicate with maintainer in Spanish. Preserve existing terminology and resource keys.
- Use Option Strict On, Option Explicit On, Option Infer Off per authored VB file, explicit local and lambda parameter types, Microsoft-style XML documentation on all new/changed members including tests and private helpers, and existing #Region organization. Existing project-level Option Strict Off / Option Infer On are not permission to write loose code or silently change the entire project. Preserve generated files and existing attributes/suppressions unless the task specifically requires changes.
- Preserve UTF-8 BOM + CRLF for VB source (all 40 VB files in reference archive use it). Preserve each existing file's encoding and newline conventions; avoid formatting-only churn. Prefer explicit StringComparison, typed loops in hot paths and iterative traversal; avoid recursion and unnecessary allocations. Keep public behavior and parameter names stable.
- Validate actual public/helper boundaries with Argument* exceptions as appropriate. Do not add redundant validation or change intentional pass-through contracts (notably PathHelper and optional progress). Respect existing error propagation. Use ConfigureAwait(False) for non-UI async code, retain UI context or explicitly marshal when updating WinForms.
- Preserve resource ownership, IDisposable/Using, native return checks and reproducible behavior. Do not dispose shared resource images, borrowed Graphics or system brushes/pens. No broad warning suppression to hide real problems. Keep designer and resx edits tightly scoped, preserve control identities and test actual designer loading if changed.
