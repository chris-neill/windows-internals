# When the holder does not acknowledge

[Chapter 07 — File Objects, Volume Mounts, Caching, and Oplocks](../../07-file-objects-volume-mounts-caching-and-oplocks.md)

The Windows 11 x64 export for build 26200.8737 shows a local timeout path for eligible breaks. The preparation code records holder-side integrity information. When a break is in progress, the timer-start routine compares the current breaking thread’s integrity value with the recorded value and can arm the timer if the breaker’s is higher. The integrity helper consults a thread impersonation token first and falls back to the process primary token. Process integrity labels alone can therefore miss the context used for this comparison.[^oplock-timeout]

The default interval in the Windows 11 build 26200.8737 decompilation is **10,000 ms**. The override reader queries the `OplockLowPrivilegeAckTimeoutMs` DWORD under `HKLM\SYSTEM\CurrentControlSet\Control\FileSystem`. This interval bounds the wait for an eligible acknowledgment once the timer is armed. It is neither the delay before the holder receives its break notification nor a deadline for the competing open to finish. On expiry, the worker can invoke oplock cleanup for the holder and allow pending work to proceed without an acknowledgment FSCTL from that holder. A trace showing only a roughly ten-second gap cannot distinguish timeout cleanup from an explicit acknowledgment. Look for the worker or the holder’s acknowledgment, then follow the competing request to its final status.[^oplock-timeout]

[Oplock grants and breaks](oplocks.md)

[^oplock-timeout]: `ntoskrnl.26200.8737.c`: `g_OplockAckTimeoutMs` (line 42,329), `nt!FsRtlpOplockGetAckTimeoutOverride` (line 1,076,200), `nt!FsRtlpOplockGetThreadIntegrityLevel` (line 1,076,286), `nt!FsRtlpOplockTryPrepForAckTimeout` (line 1,076,814), `nt!FsRtlpOplockTryStartBreakAckTimeout` (line 1,076,896), and `nt!FsRtlpOplockAckTimeoutWorker` (line 793,463). These are implementation observations for the supplied kernel build.
