# Recursive I/O on a file-system stack

[Field notes — File Objects, Volume Mounts, Caching, and Oplocks](../07-file-objects-volume-mounts-caching-and-oplocks.md)

A cached operation may enter the file system again for paging I/O. When interpreting nested frames on one thread, check the file object and byte range on each IRP. A lower storage request may describe activity generated while servicing the outer request.

[Chapter discussion — File system filter](../../topics/07-file-objects-volume-mounts-caching-and-oplocks/file-system-filter.md)

**Build and component scope.** The kernel provides Cache Manager, file-system runtime and I/O routing support. NTFS on-disk allocation and file-system-specific state require the corresponding file-system evidence.
