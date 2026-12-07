# Driver layering

[Chapter 06 — Device Stacks and the Life of an I/O Request](../../06-device-stacks-and-the-life-of-an-io-request.md)

A higher driver can satisfy an operation, transform it into new requests, or forward it to a lower device object. Forwarding supplies the lower driver with a stack location containing the parameters it needs. A higher layer that needs control afterward registers a [completion](irp-completion.md) routine before calling down because the lower driver can finish synchronously.[^sym-8]

Suppose filters A and B both request attachment to device T. If A attaches first, B’s immediate lower device can be A even though B supplied T as the target. In the filter I used for this exercise, `DriverEntry` passes the address of the filter’s `TargetDevice` field to `IoAttachDeviceToDeviceStackSafe`. The call stores the actual lower device there. Later, `DispatchForward` reads that field when it forwards the IRP. In a dump, locate the filter in the attached stack, then compare the device immediately below it with the pointer in its device extension. The original target name alone leaves the attachment order unresolved.[^filter-attach]

The [TDL3 cached-read example](../07-file-objects-volume-mounts-caching-and-oplocks/system-cache.md#comparing-a-cached-read-with-a-disk-read) illustrates why opening a raw disk on a running host can still leave a storage driver on the observation path.

[^sym-8]: Implementation entry point — `nt!IoAttachDeviceToDeviceStackSafe`, line 400,001 in `ntoskrnl.26200.8737.c`.

[^filter-attach]: Windows 11 x64 export, `nt!IopAttachDeviceToDeviceStackSafe`, line 399,785 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!IopAttachDeviceToDeviceStackSafe` (lines 477,729–477,913).
