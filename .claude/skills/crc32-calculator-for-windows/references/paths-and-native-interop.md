# Windows paths, file metadata and ABI safety

## PathHelper

`helpers/PathHelper.vb` implements only `GetExtendedPath` in this repository; do not invent `GetStandardPath` from the historical conversation. It preserves null, empty, whitespace, relative paths, drive-relative `C:file.txt`, root-relative `\folder\x`, existing `\\?\` extended paths and `\\.\` device paths. It recognizes fully qualified drive paths with an ASCII drive letter or UNC-style paths; normalizes with Path.GetFullPath before adding an extended prefix. For malformed paths whose normalization throws ArgumentException, NotSupportedException, PathTooLongException or SecurityException, it returns the original so later I/O can report the actual problem.

- Extended Win32 paths bypass ordinary normalization. Do not prepend `\\?\` to raw paths with `/`, `.`/`..`, repeated separators or drive/root-relative forms. For ordinary UNC paths the conversion is `\\server\share\...` -> `\\?\UNC\server\share\...`, not an extended prefix followed by an unconverted UNC root. Already extended/device paths are literal; do not replace their separators or strip arbitrary namespace prefixes.
- Use fully-qualified checks, not Path.IsPathRooted alone. Ensure equivalent ordinary paths resolve to the same actual file; preserve displayed user path and use extended form for I/O. Do not introduce a global change to current directory. Do not treat arbitrary device paths as safe ordinary input: eligibility checks must not cause raw-device reads or privileged access during tests.
- Keep longPathAware manifest and framework settings. Test Unicode, mixed separators, relative forms, existing extended paths, malformed roots and >260-character actual file paths on Windows. Do not simulate Windows path semantics by calling Linux Path.GetFullPath.

## FileInfoHelper

`BuildFileInfoString` returns `Size: {localized size} | Attributes: {space-separated flags}`. It formats FileInfo.Length via StrFormatByteSizeEx with Truncate, and renders ATTRIB-style positions A S H R O I X (Archive, System, Hidden, ReadOnly, Offline, NotContentIndexed, NoScrubData); missing flags are `-`, unmapped flags ignored. Preserve positions even with combined flags. Do not hardcode localized size units, decimal separators or spelling in tests: use an independent direct native formatting call as the current suite does.

## P/Invoke rules

- Match Windows SDK/authoritative native declarations for every changed signature, including native widths, calling convention, charset, SetLastError semantics, HRESULT vs Win32 error, BOOL size, pointer-sized handles and ownership. Verify x86 and x64 (AnyCPU is not a guarantee of ABI correctness).
- `RtlComputeCrc32`: seed and result UInteger, byte buffer, byte count; ensure length is within supplied array. `StrFormatByteSizeEx`: ULong input, flags, Unicode StringBuilder, count of characters, Integer HRESULT. `DwmSetWindowAttribute`: HWND IntPtr, attribute enum, reference to 32-bit attribute value and size in bytes; inspect actual signature. `SendMessage`: pointer-sized HWND/WPARAM/LPARAM/LRESULT. Do not use Integer for pointer values.
- The current file-size helper allocates `New StringBuilder(32)` and passes `CUInt(sizeTextBuffer.Capacity)`. MaxCapacity is not allocated capacity; never tell native code a larger buffer than was actually marshaled. Respect API's count/terminator semantics. Propagate native failures appropriately (current helper uses Marshal.ThrowExceptionForHR when nonzero); do not interpret HRESULT as GetLastWin32Error.
- Keep native operations testable via real Windows tests. Managed substitutes, cross-platform builds and syntax checks cannot validate marshalling, DWM, native CRC or Windows file sharing. Do not change public native declarations merely to silence an analyzer without checking ABI.
