# Device Stacks and the Life of an I/O Request

[Contents](README.md)

A device stack gives several drivers a role in one operation. On an IRP-based path, the dispatch routine receives the target device object and an I/O request packet (IRP). The IRP carries request-wide state and a series of stack locations that hold parameters for individual layers. A driver can satisfy the request locally, pend it, or pass it down.

### Following completion back up the stack

For a read pending below a filter driver, the I/O request packet (IRP) tells you where to pick up the request. Its current stack location identifies the target device and operation. The device stack shows which drivers are attached, while the IRP’s completion entries show where a driver has arranged to regain control. If a completion routine returns `STATUS_MORE_PROCESSING_REQUIRED`, unwinding stops there. To learn how the read ended, follow the same live request until completion resumes and the final status is delivered. A completion routine can run before the forwarding call returns, so elapsed time after that return alone misses some completions. [Microsoft’s completion-routine documentation](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/implementing-an-iocompletion-routine)

## In this chapter

<a id="io-manager"></a>

- [I/O Manager](topics/06-device-stacks-and-the-life-of-an-io-request/io-manager.md)

<a id="io-management"></a>

- [I/O management](topics/06-device-stacks-and-the-life-of-an-io-request/io-management.md)

<a id="io-manager-objects"></a>

- [I/O Manager objects](topics/06-device-stacks-and-the-life-of-an-io-request/io-manager-objects.md)

<a id="hardware-device-tree"></a>

- [Hardware device tree](topics/06-device-stacks-and-the-life-of-an-io-request/hardware-device-tree.md)

<a id="pnp-manager"></a>

- [Plug and Play Manager](topics/06-device-stacks-and-the-life-of-an-io-request/pnp-manager.md)

<a id="power-manager"></a>

- [Power manager](topics/06-device-stacks-and-the-life-of-an-io-request/power-manager.md)

<a id="driver-types"></a>

- [Driver types](topics/06-device-stacks-and-the-life-of-an-io-request/driver-types.md)

<a id="device-object"></a>

- [Device object](topics/06-device-stacks-and-the-life-of-an-io-request/device-object.md)

<a id="driver-layering"></a>

- [Driver layering](topics/06-device-stacks-and-the-life-of-an-io-request/driver-layering.md)

<a id="filter-drivers"></a>

- [Filter drivers](topics/06-device-stacks-and-the-life-of-an-io-request/filter-drivers.md)

<a id="irp"></a>

- [IRP](topics/06-device-stacks-and-the-life-of-an-io-request/irp.md)

<a id="irp-processing"></a>

- [IRP processing](topics/06-device-stacks-and-the-life-of-an-io-request/irp-processing.md)

<a id="irp-data-buffering"></a>

- [IRP data buffering](topics/06-device-stacks-and-the-life-of-an-io-request/irp-data-buffering.md)

<a id="irp-dispatch"></a>

- [IRP dispatch](topics/06-device-stacks-and-the-life-of-an-io-request/irp-dispatch.md)

<a id="irp-completion"></a>

- [IRP completion](topics/06-device-stacks-and-the-life-of-an-io-request/irp-completion.md)

<a id="io-rings"></a>

- [I/O rings](topics/06-device-stacks-and-the-life-of-an-io-request/io-rings.md)

<a id="io-completion-ports"></a>

- [I/O completion ports](topics/06-device-stacks-and-the-life-of-an-io-request/io-completion-ports.md)

[Field notes and listings](field-notes/06-device-stacks-and-the-life-of-an-io-request.md)

<a id="usb-configuration-and-pipes"></a>

- [From a USB configuration descriptor to a pipe](topics/06-device-stacks-and-the-life-of-an-io-request/usb-configuration-and-pipes.md)
