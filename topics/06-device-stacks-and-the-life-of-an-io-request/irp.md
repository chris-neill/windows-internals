# IRP

[Chapter 06 — Device Stacks and the Life of an I/O Request](../../06-device-stacks-and-the-life-of-an-io-request.md)

An IRP has a request-wide header followed by an array of IO_STACK_LOCATION records. The header carries shared state such as IoStatus and buffer information. Each location carries a major function, operation-specific parameters, and completion bookkeeping for a layer. The table lists the fields in a single stack location.

A request packet's storage can have several origins. `IoAllocateIrp` can dispatch to ordinary, extended or verifier allocation paths. `IoInitializeIrp` separately initializes a packet supplied by its caller. A request address identifies the live packet in a trace; it does not identify the allocator or the driver ultimately responsible for completion.[^nt-evidence-3]

| `IO_STACK_LOCATION` field | Meaning |
| --- | --- |
| `MajorFunction`, `MinorFunction` | Operation and, where defined, suboperation. |
| `Parameters` | Union containing the arguments for this operation. |
| `FileObject` | Open instance associated with the request, if present. |
| `DeviceObject` | Target device for this dispatch. |
| `CompletionRoutine`, `Context` | Callback and context supplied by the driver arranging completion. |
| `Control` | Per-location flags, including pending state and conditions for invoking the completion routine. |

With a known outstanding request, `!irp <address> 1` displays its stack locations and completion information. Match the marked location's device object to `!devstack <device-object>` to place the current target among the attached drivers. The attached device stack describes the available route. The IRP records state for this particular operation. [WinDbg IRP display](https://learn.microsoft.com/en-us/windows-hardware/drivers/debuggercmds/-irp) Use tracing if the question is which drivers actually ran earlier.

[^nt-evidence-3]: `ntoskrnl.26200.8737.c`, `nt!IoInitializeIrp` (line 508,067), `nt!IoAllocateIrp` (line 119,357). See also `ntoskrnl.exe.26300.10075.c`, `nt!IoInitializeIrp` (lines 524,600–524,619), `nt!IoAllocateIrp` (lines 274,078–274,087).
