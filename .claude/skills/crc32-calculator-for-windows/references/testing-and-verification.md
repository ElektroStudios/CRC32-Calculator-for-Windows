# Tests, verification and environment limitations

## Existing suite

Use `Source/CRC-32 Calculator.Tests/CRC-32 Calculator.Tests.vbproj` (net48, MSTest; versions in project file are authoritative). `InternalsVisibleTo` gives access to Friend helpers. Keep MSTest attributes, explicit types, XML docs, test naming Method_Scenario_ExpectedResult, Arrange/Act/Assert and existing namespaces. Do not replace the test framework or target solely for convenience.

| Test files | Responsibilities |
| --- | --- |
| UtilChecksumBytesTests, UtilChecksumFileTests, NativeMethodsTests | known/reference vectors, native chaining/length, streaming, cancellation, progress, file sharing/long paths, native formatting |
| BufferSizesTests, UtilStreamTests | enum values and threshold boundaries |
| FileInfoHelperTests, PathHelperTests | localized size, attribute order, Win32 path forms and actual files |
| ThemeApplierTests, WindowsThemeHelperTests, TextToolStripProgressBarTests | theme detection, restoration, native title-bar calls, layout and bitmap rendering |
| AppGlobalsTests, ResourcesTests | application identity, embedded icons and resources |

`Helpers/ReferenceCrc32.vb` is independent; `Helpers/RecordingProgress.vb` records callbacks synchronously; `Helpers/TempDirectory.vb` creates isolated fixtures. Use these rather than new parallel test infrastructure. No real user files, registry changes, clipboard changes, external network or installation. Do not touch real raw devices, symlink targets outside the fixture, or Explorer settings. Dispose test controls and streams. Keep temp cleanup bounded to owned directories; restore file attributes when needed. Use a fixed random seed and deterministic cancellation trigger instead of timing-sensitive sleeps. UI/native tests require Windows; use STA methods or a bounded dedicated STA thread if required by the actual test runner. Avoid changing the apartment model of unrelated tests.

## Full verification on Windows

Use Visual Studio 2026 or compatible MSBuild with .NET Framework 4.8 targeting pack and an SDK that supports `.slnx`. Check actual installed versions; do not assume paths. From repository root in Developer PowerShell (or resolve MSBuild via PATH / vswhere if available):

```powershell
$solution = 'Source\CRC-32 Calculator.slnx'
$tests = 'Source\CRC-32 Calculator.Tests\CRC-32 Calculator.Tests.vbproj'
& msbuild $solution /restore /p:Configuration=Release /p:GenerateResourceUsePreserializedResources=false /maxcpucount
if ($LASTEXITCODE -ne 0) { throw 'Release build failed.' }
$results = Join-Path ([IO.Path]::GetTempPath()) ('crc32-tests-' + [Guid]::NewGuid().ToString('N'))
[IO.Directory]::CreateDirectory($results) | Out-Null
& dotnet test $tests -c Release --no-build --logger 'trx;LogFileName=crc32.trx' --results-directory $results
$testExitCode = $LASTEXITCODE
$trx = Join-Path $results 'crc32.trx'
if (-not (Test-Path -LiteralPath $trx -PathType Leaf)) { throw 'No TRX results produced.' }
[xml]$report = Get-Content -LiteralPath $trx -Raw
$counters = $report.SelectSingleNode("//*[local-name()='ResultSummary']/*[local-name()='Counters']")
if ($null -eq $counters) { throw 'Missing TRX counters.' }
$fields = 'total','executed','passed','failed','error','timeout','aborted','inconclusive','notExecuted','notRunnable','disconnected','passedButRunAborted','inProgress','pending'
foreach ($field in $fields) { Write-Output ("{0}: {1}" -f $field, $counters.GetAttribute($field)) }
if ($testExitCode -ne 0 -or [int]$counters.GetAttribute('total') -le 0 -or [int]$counters.GetAttribute('passed') -ne [int]$counters.GetAttribute('total') -or [int]$counters.GetAttribute('executed') -ne [int]$counters.GetAttribute('total')) { throw 'Test run did not pass every discovered case. Inspect TRX and runner output.' }
```

This is an example of a strict full-run gate, not a supplied or tested automation script. Adapt only to the actual runner and project settings; preserve full logs and exit codes. A missing/invalid TRX, zero tests or skipped/inconclusive tests is not a full pass. Explicitly report each category (including Windows-only blocked tests), the configuration, target and actual runner count. Do not use `--no-build` on stale binaries; build again after changes. Build Debug too when changing conditional compilation or designer behavior. Verify both process bitnesses if interop changes require it and the host supports it. Manual Windows checks remain separate.

## Linux or restricted environment

- Detect tools and permissions first (`dotnet --info`, MSBuild, reference packs, OS, network). Do not assume a fixed SDK path or that tools can be installed. No installs/downloads or build/run if the user restricts work to static edits. Do not reproduce an old sandbox's install script automatically.
- Reference-assembly compilation of net48 may be possible in an isolated scratch copy using available compatible SDK and Microsoft.NETFramework.ReferenceAssemblies.net48; classic project restore/resources may require Windows MSBuild. Never change committed project files or add temporary HintPath/Directory.Build.targets/packages to make a sandbox build pass. Record exact temporary changes, commands and limitations; never ship scratch workarounds.
- Current CI deliberately uses MSBuild and `GenerateResourceUsePreserializedResources=false` after removing System.Resources.Extensions. Do not blindly use the historical `true` flag. Prefer the actual supported Windows toolchain; any scratch adaptation is a different verification configuration, not proof of the real project.
- A separately authorized temporary managed harness may exercise portable logic using the independent CRC reference or a managed substitute. It cannot verify RtlComputeCrc32, WinForms, DWM, StrFormatByteSizeEx, Windows path/locking semantics or actual net48 runtime. Do not count substituted tests as production/native tests. Distinguish tests compiled vs executed vs simulated vs unrun. Do not claim historic 202/236 cases are the current runtime count.
- Report all actual warnings, errors and skipped checks; don't suppress warnings, remove assertions or change production behavior to manufacture a green build. If the task is static-only, verify source paths, registration, API compatibility and contracts statically and state no build/tests run.
