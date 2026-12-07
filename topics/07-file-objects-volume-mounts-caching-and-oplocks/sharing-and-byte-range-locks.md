# Sharing and byte-range locks

[Chapter 07 — File Objects, Volume Mounts, Caching, and Oplocks](../../07-file-objects-volume-mounts-caching-and-oplocks.md)

Two callers can encounter a conflict at different points in a file’s lifetime. At create time, the share check works in both directions. The new caller’s requested read, write or delete access must fit the sharing allowed by existing opens. Its own share mode must also permit the relevant access those opens already hold. To explain a sharing violation, collect desired access **and** share mode for the competing opens. The Windows 11 implementation entry point is `nt!IoCheckShareAccess`.[^nagar-share]

After a successful open, an ordinary read can encounter a byte-range lock. In `nt!FsRtlCheckLockForReadAccess`, the kernel can take the offset and length from the read’s stack location and pass them to the lock check with the file object and requestor process. A conflict here concerns a particular interval and lock owner. An [oplock](oplocks.md) addresses a third question: whether a client must give up caching rights before another operation can proceed. Identify which operation produced the status before interpreting any of these as evidence for the others.[^nagar-share]

NTFS checks the same locking rule at two different points. On the IRP path in `NtfsCommonRead`, a failed check selects `STATUS_FILE_LOCK_CONFLICT`. On the read branch of `NtfsFastIoCheckIfPossibleInternal`, the check takes the file object, current process, byte offset, length, and lock key. A conflict there returns FALSE to the fast-I/O caller. A trace containing only that FALSE return shows that the fast path declined the read. Follow the subsequent IRP, if one is issued, for its completion status.

**Pseudocode** · `Ntfs!NtfsCommonRead` and `Ntfs!NtfsFastIoCheckIfPossibleInternal`, `ntfs.sys.26300.10075.c`, lines 11,866–11,875 and 27,624–27,634

```text
ordinary read, on the branch that checks byte-range locks:
    if a lock table exists and the IRP fails the range check:
        select STATUS_FILE_LOCK_CONFLICT
fast-I/O eligibility check for a read on the same kind of stream:
    if a lock table exists and the requested range fails the check:
        return FALSE
```

### Reading the locked range through a mapped view

Suppose one handle holds an exclusive byte-range lock and another process already has a readable view of the same file. An ordinary read through a different handle can encounter a lock conflict. The other process can still read those bytes through its view. Microsoft documents that byte-range locks do not prevent reads or writes through a mapped view. The view’s own protection still governs which accesses it permits. [LockFileEx remarks](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-lockfileex)

Rajeev Nagar describes the reason for this distinction in *Windows NT File System Internals* (chapter 9, p. 436). The filesystem checks the original read. A fault during the cached copy can reenter the filesystem with a paging read, where the driver assumes the earlier check has taken place. Nagar explicitly points out that a fault from a mapped view takes the same paging path. When a byte-range lock applies, NTFS checks the caller’s requested range before `NtfsCommonRead` calls `NtfsCachedRead`. On the copy path, that routine calls `CcCopyReadEx`. If the copy faults on file data that must be read from storage, the Memory Manager can send a paging read back through NTFS to bring the page into memory. The caller’s read has already passed the lock check. The nested request supplies the page needed to finish that read and can cover bytes outside the caller’s range. Repeating the check against the page-sized range could reject an otherwise permitted read because of a lock on neighboring bytes. The neighboring-byte case follows from the difference in request sizes. [Nested file-system I/O](../06-device-stacks-and-the-life-of-an-io-request/irp-processing.md)

A load through a readable mapped view starts at a virtual address. The Memory Manager enforces the view’s protection and maintains the shared file-backed pages that give local shared views their coherence. A resident page can satisfy the load without entering NTFS. If the page must be fetched from storage, the paging read skips the byte-range check shown below. The lock therefore has the same effect on the mapped load in either case: acquiring it does not revoke access to bytes already mapped. The coherence guarantee here concerns shared views of the same local file. [File-backed sections](../05-virtual-address-spaces-paging-and-memory-allocation/section-object.md) · [MapViewOfFile remarks](https://learn.microsoft.com/en-us/windows/win32/api/memoryapi/nf-memoryapi-mapviewoffile)

```mermaid
flowchart TD
    R["Ordinary cached read IRP"] --> L{"Requested bytes conflict with a lock?"}
    L -->|Yes| E["STATUS_FILE_LOCK_CONFLICT"]
    L -->|No| C["Copy from the file cache"]
    M["Load from a readable file mapping"] --> P{"Must file data be fetched from storage?"}
    C --> P
    P -->|No| D["Use the page already in memory"]
    P -->|Yes| F["Memory Manager issues a paging read"]
    F --> N["NTFS supplies file data without repeating the range check"]
```

The range check belongs to the ordinary read IRP. Both the cached copy and the mapped load can require a paging read. The NTFS branches shown here are in `NtfsCommonRead` and `NtfsCachedRead` on build 26300.10075. The pseudocode below identifies the paging flag and source lines.

OSR makes the corresponding point for writes in its guidance for isolation filters. At paging write-back, a filter cannot distinguish an application’s changes through a mapping from dirty data being flushed from the cache. OSR places byte-range enforcement on nonpaging reads and writes. [OSR, *The Isolation Driver (Part II)*, “Byte Range Locks”](https://www.osr.com/nt-insider/2011-issue1/isolation-driver-part-ii/)

**Pseudocode** · `Ntfs!NtfsCommonRead`, `ntfs.sys.26300.10075.c`, lines 11,234–11,236, 12,029–12,080, and 11,866–11,875. For the subsequent cached copy, see `Ntfs!NtfsCommonRead`, lines 12,180–12,192, and `Ntfs!NtfsCachedRead`, lines 16,186–16,195 in the same export. Other read checks are omitted.

```text
paging_read = (irp.Flags & IRP_PAGING_IO) != 0
if paging_read:
    continue past the byte-range lock check
on the ordinary file-read branch that reaches the lock table:
    if the table exists and FsRtlCheckLockForReadAccess rejects the IRP:
        select STATUS_FILE_LOCK_CONFLICT
```

[^nagar-share]: Nagar, *Windows NT File System Internals*, chapter 9, create processing, and chapter 11, “Dispatch Routine: Byte-Range Locks.” Windows 11 x64 export, `nt!IoCheckShareAccess` (line 1,410,964), `nt!IoCheckLinkShareAccess` (line 1,410,975) and `nt!FsRtlCheckLockForReadAccess` (line 422,263) in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!IoCheckLinkShareAccess` (lines 1,645,611–1,645,712), `nt!FsRtlCheckLockForReadAccess` (lines 368,096–368,122).
