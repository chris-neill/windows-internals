# Oplocks

[Chapter 07 — File Objects, Volume Mounts, Caching, and Oplocks](../../07-file-objects-volume-mounts-caching-and-oplocks.md)

An opportunistic lock is a cache-coherency agreement between a file system and a holder, often a network redirector. The grant describes which read, write, or handle state the holder may cache. A conflicting open can cause the file system to complete the holder's outstanding oplock request with a break notification. If the break requires acknowledgment, the competing operation can remain pending while the holder reconciles its state.

The older control codes distinguish level 1, level 2, and batch grants. FSCTL_OPLOCK_BREAK_ACKNOWLEDGE and FSCTL_OPLOCK_BREAK_ACK_CLOSE_PENDING communicate the holder's response. The unified FSCTL_REQUEST_OPLOCK interface expresses caching rights through OPLOCK_LEVEL_CACHE_READ, OPLOCK_LEVEL_CACHE_WRITE, and OPLOCK_LEVEL_CACHE_HANDLE. Closing the acquiring handle releases its grant.

Consider two opens. A requests read, write, and handle caching. B then requests write access. Record the caching rights A actually received and the desired access and share mode of each open. If A's pending oplock request completes with a break, its result identifies the new caching level and whether A must acknowledge. Compare any acknowledgment with the time and status of B's create. Attribute a recorded break to A’s oplock request. Use the final status of B’s create to determine whether B obtained a handle.

The operation that caused the break matters even for the same RH grant. On NTFS, an incoming open whose access conflicts with a cached handle’s share mode gives the holder an opportunity to close that handle. A write through an already open handle can instead cause an advisory RH break. The write proceeds while the holder is notified that cached data may be stale. In a trace, distinguish the competing `IRP_MJ_CREATE` from an `IRP_MJ_WRITE` before interpreting the completion of the holder’s request as evidence of a wait. [Types of opportunistic locks — Read-Handle](https://learn.microsoft.com/en-us/windows/win32/fileio/types-of-opportunistic-locks) · [Breaking oplocks](https://learn.microsoft.com/en-us/windows-hardware/drivers/ifs/breaking-oplocks)

**Illustrative sequence.** The figure assumes a break that requires acknowledgment.

![Holder A’s pending oplock request completes with a break. After A acknowledges, the file system finishes B’s create and reports its own result.](../../img/oplock-break-sequence.svg)

[FSCTL_REQUEST_OPLOCK](https://learn.microsoft.com/en-us/windows-hardware/drivers/ifs/fsctl-request-oplock)

On Windows 11 build 26200.8737, `FsRtlCheckOplock` examines the incoming IRP's major function. For a create it derives flags from the create options and passes them, the IRP, and the supplied callbacks to `FsRtlCheckOplockEx2`. If you break in the wrapper, the file system is checking compatibility. The break notification appears on the holder’s outstanding oplock request.[^kernel-build-4]

[Where the file system retries a blocked create](where-the-file-system-retries-a-blocked-create.md) · [When the holder does not acknowledge](when-the-holder-does-not-acknowledge.md)

[Following an RH oplock across two opens](../../field-notes/07-file-objects-volume-mounts-caching-and-oplocks/rh-oplock-two-opens.md)

[^kernel-build-4]: Windows 11 x64 decompilation, `ntoskrnl.26200.8737.c`, `nt!FsRtlCheckOplock` (line 424,326).
