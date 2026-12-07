# When the holder does not acknowledge

[Chapter 07 — File Objects, Volume Mounts, Caching, and Oplocks](../../07-file-objects-volume-mounts-caching-and-oplocks.md)

The Windows 11 x64 export for build 26200.8737 shows a local timeout path for eligible breaks. The preparation code records holder-side integrity information. When a break is in progress, the timer-start routine compares the current breaking thread’s integrity value with the recorded value and can arm the timer if the breaker’s is higher. The integrity helper consults a thread impersonation token first and falls back to the process primary token. Process integrity labels alone can therefore miss the context used for this comparison.[^oplock-timeout]

**Pseudocode** · `nt!FsRtlpOplockTryStartBreakAckTimeout`, `ntoskrnl.26200.8737.c`, lines 1,076,904–1,076,919

```text
if FsRtlpOplockIsSubjectToTimeout(oplock) and timeout_context exists:
    if integrity lookup succeeds for the current thread:
        if thread_integrity > timeout_context.saved_integrity and timer is unarmed:
            due_time = -10000 * g_OplockAckTimeoutMs   // relative, in 100 ns units
            mark timer armed
            arm timer with due_time
```

The default interval in the Windows 11 build 26200.8737 decompilation is **10,000 ms**. The override reader queries the `OplockLowPrivilegeAckTimeoutMs` DWORD under `HKLM\SYSTEM\CurrentControlSet\Control\FileSystem`. This interval bounds the wait for an eligible acknowledgment once the timer is armed. It is neither the delay before the holder receives its break notification nor a deadline for the competing open to finish. On expiry, the worker can invoke oplock cleanup for the holder and allow pending work to proceed without an acknowledgment FSCTL from that holder. A trace showing only a roughly ten-second gap cannot distinguish timeout cleanup from an explicit acknowledgment. Look for the worker or the holder’s acknowledgment, then follow the competing request to its final status.[^oplock-timeout]

For a read-handle (RH) oplock broken by a sharing conflict, distinguish the lifetime of the pending create from the lifetime of the incompatible open. The timeout worker calls `FsRtlpOplockCleanup`. The application’s handle remains open with its original sharing options. The holder can therefore continue to exclude incompatible opens beyond the timeout. A create that resumes may fail its share check. Fastfat shows the ordering when the holder closes its last handle to the file object. During `IRP_MJ_CLEANUP`, it calls `IoRemoveShareAccess` before passing the cleanup IRP to `FsRtlCheckOplock`. When that cleanup releases the waiting create, the holder’s share entry has already been removed. This also applies to directory opens in the Windows 8 and later sample path. The later `IRP_MJ_CLOSE` need not have occurred. [Fastfat cleanup](https://github.com/microsoft/Windows-driver-samples/blob/d49bb7d72f3651952b2b6e4ad28d14fe2247eb69/filesys/fastfat/cleanup.c#L1032)

The gate for reposting the original create is a successful `FatOplockComplete` callback. Fastfat does not test for handle closure in that callback. Timeout processing enters the oplock package through a separate path, so the ordering in Fastfat’s handle-cleanup routine alone cannot establish when a particular timed-out create was reposted. [Create break rules](https://learn.microsoft.com/en-us/windows-hardware/drivers/ifs/irp-mj-create2) · [Handle sharing lifetime](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-createfilew)

**Pseudocode** · `nt!FsRtlpOplockGetAckTimeoutOverride`, `ntoskrnl.26200.8737.c`, lines 1,076,250–1,076,265

```text
if registry query succeeded and value.type == REG_DWORD:
    if value.data <= 250:
        g_OplockAckTimeoutMs = 250
    else:
        g_OplockAckTimeoutMs = min(value.data, 60000)
```

[Oplock grants and breaks](oplocks.md)

[^oplock-timeout]: `ntoskrnl.26200.8737.c`: `g_OplockAckTimeoutMs` (line 42,329), `nt!FsRtlpOplockGetAckTimeoutOverride` (line 1,076,200), `nt!FsRtlpOplockGetThreadIntegrityLevel` (line 1,076,286), `nt!FsRtlpOplockTryPrepForAckTimeout` (line 1,076,814), `nt!FsRtlpOplockTryStartBreakAckTimeout` (line 1,076,896), and `nt!FsRtlpOplockAckTimeoutWorker` (line 793,463). These are implementation observations for the supplied kernel build.
