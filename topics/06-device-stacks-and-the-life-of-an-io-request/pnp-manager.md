# Plug and Play Manager

[Chapter 06 — Device Stacks and the Life of an I/O Request](../../06-device-stacks-and-the-life-of-an-io-request.md)

The Plug and Play Manager coordinates enumeration, driver selection, resource assignment, start, and removal. A function driver must account for a device that has been discovered but has yet to start, and for removal while clients still hold references. The devnode records progress through this lifecycle. A device object's existence alone does not establish that its hardware can accept I/O.[^sym-5]

Correlate a device instance with its devnode state and the minor PnP operation on the IRP. Seeing a device object proves allocation. To determine whether the stack accepted the assigned resources and started the device, find its `IRP_MN_START_DEVICE` request and inspect the final `IoStatus.Status`. To determine whether the device is still started at dump time, inspect its current devnode state.

[From a USB configuration descriptor to a pipe](usb-configuration-and-pipes.md)

[^sym-5]: Implementation entry point — `nt!PipCallDriverAddDevice`, line 1,587,050 in `ntoskrnl.26200.8737.c`.
