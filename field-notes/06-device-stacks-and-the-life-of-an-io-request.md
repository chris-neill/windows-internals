# Field notes — Device Stacks and the Life of an I/O Request

[Read the chapter](../06-device-stacks-and-the-life-of-an-io-request.md)

**Build and component scope.** The I/O Manager supplies routing and completion machinery. A device-specific result or the behavior of an individual driver requires its own implementation or request trace.

## Field notes

<a id="filter-drivers"></a>

- [Attaching a device under the I/O database lock](06-device-stacks-and-the-life-of-an-io-request/filter-drivers.md)

<a id="irp-dispatch"></a>

- [Advancing the current IRP stack location](06-device-stacks-and-the-life-of-an-io-request/irp-dispatch.md)

<a id="irp-completion"></a>

- [Unwinding and final delivery](06-device-stacks-and-the-life-of-an-io-request/irp-completion.md)
