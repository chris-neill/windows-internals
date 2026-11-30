# Sharing and byte-range locks

[Chapter 07 — File Objects, Volume Mounts, Caching, and Oplocks](../../07-file-objects-volume-mounts-caching-and-oplocks.md)

Two callers can encounter a conflict at different points in a file’s lifetime. At create time, the share check works in both directions. The new caller’s requested read, write or delete access must fit the sharing allowed by existing opens. Its own share mode must also permit the relevant access those opens already hold. To explain a sharing violation, collect desired access **and** share mode for the competing opens. The Windows 11 implementation entry point is `nt!IoCheckShareAccess`.[^nagar-share]

After a successful open, an ordinary read can encounter a byte-range lock. In `nt!FsRtlCheckLockForReadAccess`, the kernel can take the offset and length from the read’s stack location and pass them to the lock check with the file object and requestor process. A conflict here concerns a particular interval and lock owner. An [oplock](oplocks.md) addresses a third question: whether a client must give up caching rights before another operation can proceed. Identify which operation produced the status before interpreting any of these as evidence for the others.[^nagar-share]

[^nagar-share]: Nagar, *Windows NT File System Internals*, chapter 9, create processing, and chapter 11, “Dispatch Routine: Byte-Range Locks.” Windows 11 x64 export, `nt!IoCheckShareAccess` (line 1,410,964), `nt!IoCheckLinkShareAccess` (line 1,410,975) and `nt!FsRtlCheckLockForReadAccess` (line 422,263) in `ntoskrnl.26200.8737.c`.
