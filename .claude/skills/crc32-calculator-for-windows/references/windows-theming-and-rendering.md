# Windows app theme, WinForms snapshots and rendering

## Current theme policy

`WindowsThemeHelper.IsDarkThemeEnabled` reads HKCU `Software/Microsoft/Windows/CurrentVersion/Themes/Personalize`, value `AppsUseLightTheme`. DWORD 0 means dark; missing value means light; unexpected type currently throws InvalidOperationException in the pure helper. High contrast takes precedence and returns light/system appearance. Do not write the registry or force a user theme. Retain the original light design, including system colors, rather than approximating it with a new palette.

`Form1.OnHandleCreated` calls MyBase then ApplyWindowsTheme. `WndProc` calls MyBase then checks WM_SETTINGCHANGE (`&H1A`), with lParam Unicode `ImmersiveColorSet` or wParam SPI_SETHIGHCONTRAST (`&H43`). Ignore unrelated notifications. DWM title bar dark attribute 20 is tried first, then 19 for older Windows; value is 32-bit 0/1. Apply only after handle creation, handle errors gracefully and restore title bar on light switch. Current RedrawTitleBar uses two WM_NCACTIVATE sends to refresh Windows 10; do not replace with unrelated handle recreation. Revalidate high contrast, handle recreation and registry-read failure at UI boundary if modifying this area.

## ThemeApplier contract

- Use `DarkThemeColors` shared palette; do not scatter arbitrary color literals through Form1 or controls. Preserve text contrast for enabled/disabled/read-only/hover/pressed states. Keep current light theme untouched on the first light application. System-owned MessageBox, OpenFileDialog and native TextBox context menus are outside the current custom theming contract; do not promise they are dark.
- Traverse control and ToolStrip/dropdown hierarchies iteratively (Stack), not recursion. SuspendLayout/ResumeLayout in Finally. Do not theme hosted ToolStrip controls as ordinary controls: their effective ambient colors may change without explicit assignment.
- `ConditionalWeakTable` snapshots preserve both property value and `PropertyDescriptor.ShouldSerializeValue` state; restore explicit values via SetValue and inherited/default properties via ResetValue. Capture once before first dark application, never overwrite original snapshot on repeated dark calls. Restore in dependency-aware order, remove snapshot after restoration. Keep read-only TextBox native system background in light. Test custom renderers if new ones are introduced: saving RenderMode alone may not restore a custom renderer identity.
- ToolStrip items without explicit ForeColor inherit their placed parent's color. Late items may not yet be placed before layout; do not stamp every item with a dark color. For explicit item colors preserve original snapshot and restore correctly. Use the existing dynamic status button path as a regression case.
- Preserve DarkToolStripRenderer's dark background, no bright upper border, hover/pressed states and normal light renderer when restored. ToolTip owner drawing uses a single hooked handler (tracked in weak table); unhook on restoration, preserve owner draw and colors, dispose only owned drawing resources.
- `TextToolStripProgressBar` is a ToolStripProgressBar with an owner-drawn hosted bar. Preserve `CustomText`, `UseDarkTheme` default False, proper invalidation, progress range, fill width, centered text and dark border, system visual-style fallback in light. GDI resources created per draw must be disposed; borrowed graphics and static brushes must not. Guard zero-sized or degenerate ranges and DPI/resize. Do not turn the progress bar into a blocking control.

## Historical test pitfalls (verified in current source)

`ThemeApplierTests.ApplyTheme_ItemAddedAfterDarkTheme_InheritsColorsAndIsRestored` adds a ToolStripButton after applying dark, calls StatusStrip.PerformLayout, asserts Placement.Main, checks inherited dark text, restores light and verifies no explicit ForeColor plus matching parent color. Do not assert color before placement. If the fixture is too narrow, enlarge it and verify placement rather than weakening the assertion.

`ApplyTheme_Dark_DoesNotModifyControlsHostedByToolStripItems` checks explicitness of hosted BackColor/ForeColor before and after. Ambient values can legitimately change when StatusStrip changes color. Do not compare inherited effective values as evidence of explicit assignment. Preserve precondition and final assertions; a real failure requires diagnosis, not automatic test weakening.

## Verification

Use STA for controls and UI-affine components, real layout/handles where needed, stable bitmap dimensions and representative interior pixels rather than fragile glyph raster comparisons. Preserve existing tests for exact restoration, multiple light/dark cycles, high contrast, message decoding, tooltips and progress rendering. Real Windows manual checklist: startup in both modes, switch while computing and after cancellation, high contrast, dynamic button placement, text readability, 100/125/150% DPI, resize and handle recreation. Do not claim DWM or actual rendering verified on Linux or by build only.
