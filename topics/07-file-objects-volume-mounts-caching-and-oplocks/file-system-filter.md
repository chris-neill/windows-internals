# File system filter

[Chapter 07 — File Objects, Volume Mounts, Caching, and Oplocks](../../07-file-objects-volume-mounts-caching-and-oplocks.md)

A file-system filter can observe operations on a file-system control device or on mounted volumes. The attachment point determines whether it sees control traffic, ordinary file operations, or both. Legacy [filters](../06-device-stacks-and-the-life-of-an-io-request/filter-drivers.md) also account for fast I/O paths that need no ordinary [IRP](../06-device-stacks-and-the-life-of-an-io-request/irp.md). Minifilters express interest through Filter Manager registrations and receive callbacks for the operations they select.

A minifilter callback's target file object, volume and instance identify where it observed the operation. Look at the callback data's I/O parameter block for the operation itself. A pre-create callback alone supplies no final create status.

A file-size query illustrates why an IRP-only trace can miss an operation. In `FsRtlGetFileSize`, the kernel first offers the query to the related driver's `FastIoQueryStandardInfo` routine when available. If fast I/O handles the query, its I/O status governs the result. If the callback is absent or declines, the helper allocates an IRP for `IRP_MJ_QUERY_INFORMATION` with `FileStandardInformation` and waits on an event if dispatch returns `STATUS_PENDING`. A successful file query returns the end-of-file value. Declining fast I/O and handling a query with an error are distinct outcomes; only the former selects the fallback when a callback exists.[^kernel-build-2]

[Recursive I/O on a file-system stack](../../field-notes/07-file-objects-volume-mounts-caching-and-oplocks/file-system-filter.md)

[Reading pool counts for minifilter contexts](../../field-notes/07-file-objects-volume-mounts-caching-and-oplocks/filter-context-lifetime.md)

[Following a read through Cloud Files hydration](cloud-files-hydration.md)

[^kernel-build-2]: Windows 11 x64 decompilation, `ntoskrnl.26200.8737.c`, `nt!FsRtlGetFileSize` (line 1,596,889).
