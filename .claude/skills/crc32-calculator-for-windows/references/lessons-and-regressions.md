# Lessons, historical regressions and open audit candidates

Read current code first. Historical assistant assertions are not runtime evidence. Snapshot history comes from the maintainer's original design transcript, current changelog and Git commit messages; later source wins when they conflict.

## Confirmed historical changes to preserve

| Evidence | Regression / decision |
| --- | --- |
| `4c7e09a` (v1.0.1) and changelog | Progress overlay, CLI/drop-to-EXE, cancel button, same-path re-evaluation and async workflow blocking. Do not remove any of these in refactors. |
| `5bdbd3e` | Added net48 MSTest and migrated packages.config. Historical stale .vbproj delivery overwrote the owner's migration and resurrected broken HintPaths, imports and phantom packages.config. Base project edits on the actual supplied file; add only needed entries. |
| `e87bbf5` | Fixed native file-size buffer mismatch: `StringBuilder(16, 32)` with MaxCapacity did not mean 32 allocated characters. Current capacity 32 and actual Capacity passed. Keep tests correct too. |
| v1.0.2 changelog | Normalize fully qualified standard paths before extended prefix; preserve partial relative paths and existing literal extended/device forms. |
| `fca297a` | Dark theme follows Windows app theme, high contrast uses original design, DWM 20/19 fallback, live setting change, explicit/ambient property snapshots, dark status strip/progress/tooltip; typed loop was proposed for FileInfoHelper. |
| `ea6efe9` | Removed System.Resources.Extensions; switched CI to full MSBuild with preserialized resources disabled. Do not bring it back by copying old verification instructions. |
| `36d66b2` and `f73dde5` | Later Sonar adjustments and actual test fixes. Preserve actual assertions in current `ThemeApplierTests` for late item layout and inherited colors. |

## Important discrepancies in the historical transcript

- The present `FileInfoHelper.GetFileAttributeList` still uses LINQ Select with an implicitly typed lambda despite the earlier typed-loop change described in the conversation/commit. The user had a compiler error about Select and the project had also been overwritten by stale packages.config references. Do not assert causality or that the loop fix is currently present. If touching this code, prefer a typed loop with the same ordering, capacity and flag semantics and verify against the actual project. Do not make unrelated style churn.
- Current empty-file progress contract is initial zero only, not a final 100 report. Current tests specify this. Do not replace the contract based on broad historical claims.
- Transcript examples for GetStandardPath and net10/Linux harness are not production features. Current application and tests both target net48. Do not make old sandbox instructions mandatory or treat managed substitutions as native execution.
- Historical totals (202/236 cases) and successful build/test claims are not a current run. Recount actual discovered and executed tests.

## Static audit candidates, not proven runtime failures

These findings are not authorization to change unrelated code. Re-check the actual branch and reproduce before fixing. Record impact and add focused tests.

1. `UtilChecksum.ComputeCRC32OfBytes` dereferences bytes.Length without explicit null validation; a null input can yield NullReferenceException instead of a parameter-specific ArgumentNullException. Its async XML examples also omit the required CancellationToken. Correct these if the relevant API is being reviewed.
2. `Form1.TextBoxFile_TextChanged`: on `ProcessFileAsync` returning False, no explicit transition away from WorkInProgress is visible; Finally restores some controls and clears CTS, but status tag/text may still say Cancel. DragEnter/DragDrop gate on that tag. Also consider cancellation arriving after successful result but before the success branch. Reproduce failed/late-cancel/retry behavior on Windows before changing state handling.
3. `ProgressHandler` is a shared Progress(Of Double) and `lastWrittenPercentageInteger` is initialized once, while visual progress resets on new input. Queued posts have no operation identity; inspect repeated runs, stale notifications and final-state ordering. Do not assume a timing race is proven without execution.
4. `ProcessFileAsync` defers its error UI with BeginInvoke; the form has no explicit FormClosing cancellation policy in the snapshot. Investigate updates after close/disposal and old callbacks after a new operation. DragDrop uses Single after casting FileDrop, with fewer checks than DragEnter. Test actual input transitions rather than assuming event ordering.
5. `WindowsThemeHelper.IsDarkTheme` deliberately throws for unexpected registry types; `OnHandleCreated` reads system settings directly. Examine actual OS access/failure behavior at the form boundary if robustness is requested; preserve tested pure-helper contract. Examine restoration of custom ToolStrip renderer identity and controls changed dynamically while dark; current snapshot stores RenderMode rather than custom renderer object. Do not claim a bug in the default form without reproduction.

Do not turn this list into an unconditional refactor backlog. In a review report rank by actual user impact and evidence, identify specific file/method and distinguish confirmed faults from hypotheses. Never change a valid expected value solely because a test fails.
