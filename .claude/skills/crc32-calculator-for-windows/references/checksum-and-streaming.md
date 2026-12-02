# CRC-32, stream buffers and cancellation

## Algorithm contract

`devcase/UtilChecksum.vb` exposes `DevCase.Core.Security.DataIntegrity.Checksum.UtilChecksum.ComputeCRC32OfBytes(bytes)` and `ComputeCRC32OfFileAsync(filepath, progress, cancellationToken)`. Both return uppercase hexadecimal with exactly eight digits (`X8`). Use IEEE CRC-32 (CRC-32/ISO-HDLC), not CRC-32C, not a cryptographic integrity/authentication claim. `RtlComputeCrc32` in ntdll receives the previously returned CRC and the actual byte count, starting from 0UI. Do not complement the value between chunks or hash unused buffer bytes.

Published checks: ASCII `123456789` -> `CBF43926`; empty input -> `00000000`. The suite also checks leading-zero values (e.g. `0012D20A` for its specific fixture). Use `Helpers/ReferenceCrc32.vb` as an independent managed oracle (reflected polynomial 0xEDB88320); do not implement both production and expected result through the same call. A Python zlib comparison is an independent vector check, not execution of the Windows native API.

## File operation

- Current implementation obtains file size, selects buffer, opens a read-only asynchronous FileStream with FileShare.Read, loops on ReadAsync(buffer, 0, bufferSize, cancellationToken) using ConfigureAwait(False), updates native CRC with bytesRead, and disposes stream through Using. Preserve the ability to read files already shared for reading; reject conflicting writers. Do not write, rename or truncate the user's source file.
- A short read is not necessarily EOF. Continue until zero bytes are read. Check cancellation between chunks and pass the token into ReadAsync. Do not return or display a partial checksum as success. Ensure handles are released on error, cancellation and success.
- Use Long for file lengths, total bytes and offsets; maintain bounded buffers and correct arithmetic for multi-GB files. Do not allocate a file-sized byte array. Avoid per-chunk allocations or full file readbacks unless specifically justified.
- Preserve actual contract for progress: optional `Nothing` is supported; non-empty successful files report 0 first and 100 at completion, with nondecreasing values. Empty files currently report only initial zero (explicit test); do not impose a new 100 event without a deliberate change and coordinated tests/UI. Canceled operations must not synthesize success/100. Validate how rounding, file length changes and final cancellation affect callbacks before changing behavior.
- Existing API returns exceptions for invalid or inaccessible files. Preserve parameter names and exception semantics of tested paths; add explicit null validation for byte arrays if fixing that known gap. Do not silently return an all-zero CRC on invalid input. XML examples must include the required CancellationToken (or CancellationToken.None).

## Buffer policy (`UtilStream.GetOptimalFileStreamBufferSize`)

Thresholds are strict `>` comparisons, using powers of 1024 (despite MB/GB names). Current table:

| File size | Buffer |
| --- | --- |
| > 1 GiB | 1 MiB |
| > 500 MiB | 512 KiB |
| > 300 MiB | 256 KiB |
| > 200 MiB | 128 KiB |
| > 100 MiB | 64 KiB |
| > 50 MiB | 32 KiB |
| > 10 MiB | 16 KiB |
| > 1 MiB | 8 KiB |
| otherwise (including zero and negative helper inputs) | 4 KiB |

Do not change strict thresholds or enum numeric values incidentally. Tests cover exact boundary, boundary+1, Long.MinValue/MaxValue, monotonicity and positive power-of-two values. Any performance redesign requires measurement on representative sizes/storage and cancellation responsiveness, not just intuition.

## Regression cases

Use deterministic data (fixed seed); known vectors, empty array/file, leading zeros, 4095/4096/4097-byte inputs, multi-buffer files and short final chunk, Unicode paths, long paths, shared readers, locked writers, cancellation before and during processing, handle release and concurrent independent calculations. Use `RecordingProgress` instead of asynchronously scheduled UI Progress for deterministic callback assertions. Keep independent calculations free from shared mutable CRC state.
