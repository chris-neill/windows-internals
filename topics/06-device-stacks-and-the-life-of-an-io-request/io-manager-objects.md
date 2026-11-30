# I/O Manager objects

[Chapter 06 — Device Stacks and the Life of an I/O Request](../../06-device-stacks-and-the-life-of-an-io-request.md)

A driver object owns dispatch entry points. A [device](device-object.md) object represents an endpoint or layer that those routines serve. A [file](../07-file-objects-volume-mounts-caching-and-oplocks/file-object.md) object represents one open instance through which a caller can issue operations. A symbolic link can give callers a convenient route to the device name. These objects participate together in an open, but their lifetimes and multiplicities differ.[^sym-3]

![Upward and downward attachment links between adjacent device objects](../../img/object-relationship.svg)

From the IRP's current stack location, follow `DeviceObject` to the endpoint and its `DriverObject` to the dispatch table. The stack location's `FileObject`, when present, identifies the open.

[^sym-3]: Implementation entry point — `nt!IoCreateDriver`, line 1,842,854 in `ntoskrnl.26200.8737.c`.
