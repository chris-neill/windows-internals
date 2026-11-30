# Device object

[Chapter 06 — Device Stacks and the Life of an I/O Request](../../06-device-stacks-and-the-life-of-an-io-request.md)

Drivers attach device [objects](io-manager-objects.md) to form a stack. Each layer has its own device extension and driver object, even when all layers serve the same hardware. Following the attachments reveals where a request can travel; following DriverObject reveals the [dispatch](irp-dispatch.md) routines that implement a given layer.[^sym-7]

In a dump, start with a `DEVICE_OBJECT *dev`. Follow `dev->AttachedDevice` to move up one layer or `dev->DeviceObjectExtension->AttachedTo` to move down one layer. The downward link lives in the I/O Manager’s device object extension. The [filter attachment example](driver-layering.md) saves its forwarding target in its own `DeviceExtension`. At each layer, `DriverObject` identifies the driver and `StackSize` gives the number of IRP stack locations needed to send a request to that device.

To reach the bottom of an attachment chain on Windows 11 build 26200.8737, `IoGetDeviceAttachmentBaseRef` takes the I/O attachment lock, follows downward links via `IopGetDeviceAttachmentBase`, and references the selected device before releasing the lock. The reference keeps the returned object alive. It does not freeze the rest of the stack. A later stack snapshot may therefore show different attachments around the same device.[^kernel-build-1]

[^sym-7]: Implementation entry point — `nt!IoCreateDevice`, line 1,409,406 in `ntoskrnl.26200.8737.c`.

[^kernel-build-1]: Windows 11 x64 decompilation, `ntoskrnl.26200.8737.c`, `nt!IoGetDeviceAttachmentBaseRef` (line 321,059).
