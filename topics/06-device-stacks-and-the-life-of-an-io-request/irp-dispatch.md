# IRP dispatch

[Chapter 06 — Device Stacks and the Life of an I/O Request](../../06-device-stacks-and-the-life-of-an-io-request.md)

IoCallDriver passes the target [device object](device-object.md) and IRP into the next driver's dispatch routine selected by the major function. That routine can run immediately on the calling thread. If it completes the IRP inline, the caller may already have lost ownership when IoCallDriver returns. Set up [completion](irp-completion.md) state before forwarding and use the agreed ownership protocol to decide when the IRP can next be accessed.

For a device open, a driver’s presence in the attached stack establishes that it occupies a layer. To establish that it received *this create*, look for dispatch evidence identifying the `IRP_MJ_CREATE` request and the device object passed to that layer. A stack snapshot taken after the open can show the current attachments even if the create IRP has already completed. The [VPB example](../07-file-objects-volume-mounts-caching-and-oplocks/vpb.md) shows why the path supplied by the opener can leave the dispatch endpoint unresolved. [Texas Cyber Summit 2023, slides 14–20](https://github.com/chris-neill/txcyber2023/blob/3887e45b7bd7a567b01493cae1d9d54a33d6462e/slides/presentation.pdf#page=14)

The filter in this example forwards requests to the same lower device in two ways. The difference is visible in the IRP while the lower driver owns it.[^filter-forward]

| Forwarding path | What the filter sets up | What to look for in an outstanding IRP |
| --- | --- | --- |
| Ordinary pass-through in `DispatchForward` | `IoSkipCurrentIrpStackLocation` lets the lower driver reuse the current stack location. The filter installs no completion routine of its own. | The absence of a completion entry for this filter is consistent with the IRP having passed through it. |
| Forwarded read with `ReadComplete` | `IoCopyCurrentIrpStackLocationToNext` copies the request parameters. The filter then registers `ReadComplete` for success, error and cancellation before calling down. | A completion pointer resolving to `ReadComplete` identifies the callback arranged for this read. To establish that it ran, look for execution during the unwind. |

When `ReadComplete` runs, it tests `Irp->PendingReturned` and calls `IoMarkIrpPending` if the lower path marked the request pending. The flag carries pending state up the stack. The completed read’s status and byte count come from `IoStatus.Status` and `IoStatus.Information`.

Both directions have dispatch wrappers. `IofCallDriver` selects an ordinary, performance-instrumented or verifier path. `IofCompleteRequest` makes an analogous selection on completion. Two traces of equivalent I/O can therefore have different intermediate kernel frames. Pair the IRP and device identities before attributing a change in those frames to a different driver.[^nt-evidence-1]

![Current and next IRP stack locations when forwarding with a completion routine](../../img/irp-dispatch.svg)

[Advancing the current IRP stack location](../../field-notes/06-device-stacks-and-the-life-of-an-io-request/irp-dispatch.md)

The current IO_STACK_LOCATION contains the MajorFunction, operation-specific parameters and target DeviceObject. On the ordinary dispatch path, the owning DRIVER_OBJECT’s corresponding dispatch entry identifies the handler. The linked historical dispatch listing also shows a separate branch for selected power IRPs.

[^filter-forward]: [Passing IRPs down the driver stack](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/passing-irps-down-the-driver-stack)

[^nt-evidence-1]: `ntoskrnl.26200.8737.c`, `nt!IofCallDriver` (line 120,761), `nt!IofCompleteRequest` (line 422,415).
