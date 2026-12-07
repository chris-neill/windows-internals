# System cache

[Chapter 07 — File Objects, Volume Mounts, Caching, and Oplocks](../../07-file-objects-volume-mounts-caching-and-oplocks.md)

For cached file I/O, the Cache Manager works with the [Memory Manager](../05-virtual-address-spaces-paging-and-memory-allocation/memory-manager.md) to map regions of a file and retain resident data. Cache identity follows the stream and file offset. Read-ahead can populate pages before the next read, while lazy writing can persist modified pages after the caller's write has returned. A successful cached write and durable storage are consequently different milestones.[^sym-3]

During NTFS read-ahead, the thread’s top-level IRP slot can contain a small integer. In build 26300.10075, the NTFS acquire callback sets the slot to 2 after acquiring the paging resource, and only if the slot was empty. Its release callback clears the slot if it still contains 2. The kernel getter and setter access the same location on the current thread. In a dump of the read-ahead thread, a value of 2 here is a marker for the operation. Treating it as the address of a request would send the reader looking for an IRP at address 2.

**Pseudocode** · `Ntfs!NtfsAcquireScbForReadAhead` and `Ntfs!NtfsReleaseScbFromReadAhead`, `ntfs.sys.26300.10075.c`, lines 38,883–38,907 and 39,190–39,199. Thread-slot accessors: `nt!IoGetTopLevelIrp` and `nt!IoSetTopLevelIrp`, `ntoskrnl.exe.26300.10075.c`, lines 492,923–492,926 and 500,072–500,075.

```text
on successful read-ahead resource acquisition:
    if IoGetTopLevelIrp() is null:
        IoSetTopLevelIrp(2)
on release:
    if IoGetTopLevelIrp() == 2:
        IoSetTopLevelIrp(null)
```

The deferred operation and the data copy have separate entry points. `CcDeferWrite` can enqueue deferred work and schedule a lazy-write scan, whereas `CcCopyWrite` passes the file, offset, length and caller's wait preference into the copy path. A deferred-write stack explains why the producer paused; it does not identify a completed write of those bytes to a storage device.[^nt-evidence-2]

**Pseudocode** · `nt!CcDeferWrite`, `ntoskrnl.26200.8737.c`, lines 788,734–788,765

```text
if a deferred-write record was allocated:
    save the callback and its two context arguments in the record
    if Retrying:
        insert record at the head of the deferred-write queue
    else:
        insert record at the tail
    CcPostDeferredWrites(...)
    schedule a lazy-write scan under the partition lock
```

For an ordinary stream, file size sets the logical end, valid data length (VDL) marks the initialized prefix, and allocation size describes backing space. Suppose a file has been extended to 64 KiB but its VDL is 16 KiB. With those assumed sizes, an ordinary read wholly within the uninitialized range at 32 KiB would yield zeros. A read beginning at 64 KiB would start at end of file. Extending the stream can thus preserve zero-read semantics without exposing old cluster contents.

File systems can also use the cache to modify their own metadata. Pinning a region gives the file system a stable cached buffer while it edits it. The file system marks the pinned data dirty and releases the pin when finished. A logging file system can associate a log sequence number with the update so the required log records reach storage before the affected metadata. Releasing the pin ends the caller's use of the buffer. Persistence remains a separate event.[^source-2]

A cached writer can produce dirty pages faster than storage can absorb them. The file system can ask `CcCanIWrite` whether a write may proceed and use `CcDeferWrite` to arrange a callback when the cache can admit more work. A caller can therefore experience storage pressure while still on the cached write path, before any device request for its particular bytes appears. Compare the backlog of dirty pages with writeback progress when interpreting that interval.[^source-4]

Correlate the stream and byte range across the caller's cached write and later paging I/O. Those operations can occur on different threads and use different file objects. Matching only the initiating thread can hide the eventual writeback.

The scope of write throttling can vary even within one kernel build. `CcCanIWrite` obtains cache-partition state for a file and checks whether per-volume lazy writing is enabled. That choice changes which deferred-write list it consults before stream-level admission checks. If writes stall on one volume, compare that volume's outstanding cached writes and writeback progress with activity elsewhere. The presence of the per-volume branch in the binary does not establish which mode a running machine selected.[^kernel-build-3]

### Comparing a cached read with a disk read

F-Secure’s TDL3 analysis describes an infected storage driver whose file contents appeared clean in the system cache. The same variant could substitute data returned by live reads of protected disk sectors. Suppose a cached file read and a live sector read yield identical hashes for the corresponding bytes. The first read could have been satisfied from memory, while the second still traversed the affected storage stack. Agreement establishes what the two callers received. To establish what the medium contained, compare the same extents in an image acquired through an independent, trusted storage path and account for any changes between acquisitions. [F-Secure, *The Case of a [T]rojan [D]own[L]oader*, §§VI.7–VI.8](https://archive.f-secure.com/weblog/archives/The_Case_of_TDL3.pdf#page=32)

[^sym-3]: Initializing a stream’s cache map — `nt!CcInitializeCacheMap`, line 535,491 in `ntoskrnl.26200.8737.c`. [CcInitializeCacheMap](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ntifs/nf-ntifs-ccinitializecachemap)

[^nt-evidence-2]: `ntoskrnl.26200.8737.c`, `nt!CcDeferWrite` (line 788,714), `nt!CcCopyWrite` (line 601,854).

[^source-2]: David Probert, *Cache Manager*, “The Three File Sizes,” “Valid Data Length” and “Mapping/Pinning Method”; *Windows NT File System Internals*, chapters 6–8.

[^source-4]: David Probert, *Cache Manager*, “Write Throttling”.

[^kernel-build-3]: Windows 11 x64 decompilation, `ntoskrnl.26200.8737.c`, `nt!CcCanIWrite` (line 649,998).
