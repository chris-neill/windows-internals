# IRP completion

[Chapter 06 — Device Stacks and the Life of an I/O Request](../../06-device-stacks-and-the-life-of-an-io-request.md)

*Windows 11 counterpart.* Implementation entry point — `nt!IofCompleteRequest`, line 422,415 in `ntoskrnl.26200.8737.c`.

![How IRP completion unwinds](../../img/irp-complete.svg)

On the ordinary cancellation path, `IoCancelIrp` takes the cancel spin lock and exchanges the IRP's cancel-routine pointer with NULL. If it obtains a routine it can call it. This explains why a later NULL routine pointer is ambiguous: a routine might never have been installed, might have been removed by the driver, or might already have been claimed for cancellation. To determine whether cancellation took effect, inspect the status delivered at completion. The helper returns TRUE after invoking a cancel routine and FALSE if it found no routine to invoke. Neither branch assigns the final I/O status. A completion reporting `STATUS_CANCELLED` establishes that outcome for the request. A signaled event can tell a waiting caller when to read its I/O status block.[^nt-evidence-2]

**Pseudocode** · `nt!IoCancelIrp`, `ntoskrnl.26200.8737.c`, lines 470,656–470,689. The same return paths appear in `ntoskrnl.exe.26300.10075.c`, lines 220,172–220,195

```text
saved_irql = acquire_cancel_spin_lock()
irp.Cancel = true
routine = atomic_exchange(irp.CancelRoutine, NULL)
if routine == NULL:
    release_cancel_spin_lock(saved_irql)
    return false

irp.CancelIrql = saved_irql
routine(irp.CurrentStackLocation.DeviceObject, irp)  // ordinary dispatch
return true
```

When a driver finishes its part of an IRP and takes responsibility for completing it, IoCompleteRequest begins the unwind. A higher driver can request a completion callback on success, failure, or cancellation. Its callback can run in an arbitrary thread context at up to DISPATCH_LEVEL. Returning STATUS_MORE_PROCESSING_REQUIRED stops further completion while that driver retains ownership. Depending on the request's origin, the driver may resume completion later or dispose of an IRP it allocated.

Final delivery depends on how the request was issued. The I/O Manager may copy buffered results, update an I/O status block, signal an event, or arrange asynchronous notification. A pending return alone does not establish that every request follows a two-stage APC path.

[Unwinding and final delivery](../../field-notes/06-device-stacks-and-the-life-of-an-io-request/irp-completion.md)

A driver that queues an IRP introduces two possible owners of the next action. A worker can dequeue it to start the operation, while cancellation can try to remove it first. The queue synchronization must decide which path acquired the request. That winner can transfer or complete it, and the other path must release its claim. A cancellation flag alone cannot establish ownership because the worker might already have removed the IRP. When diagnosing a hang, establish who last owned the queue entry before following the completion stack.[^source-1]

Inspect IoStatus.Status, IoStatus.Information and any completion routine that retained the IRP. STATUS_MORE_PROCESSING_REQUIRED can stop the current unwind and transfer responsibility. The upper caller can still be waiting after a lower driver finished.

A completion routine can also change a result buffer during unwind. The [Stuxnet directory-query example](../07-file-objects-volume-mounts-caching-and-oplocks/directory-change-notifications.md#where-a-directory-entry-went-missing) follows the names returned for one IRP across that boundary.

[^nt-evidence-2]: `ntoskrnl.26200.8737.c`, `nt!IoCancelIrp` (line 470,644).

[^source-1]: David Probert, *I/O Architecture*, “Path of an Async IO request” and “Canceling IRPs”.
