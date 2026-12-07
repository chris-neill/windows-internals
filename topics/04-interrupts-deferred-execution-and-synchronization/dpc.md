# DPC

[Chapter 04 — Interrupts, Deferred Execution, and Synchronization](../../04-interrupts-deferred-execution-and-synchronization.md)

An ISR can queue a deferred procedure call after recording the device's immediate state. An ordinary DPC runs at DISPATCH_LEVEL, where it can process completed transfers or initiate more work. Moving this work out of the ISR shortens the device-level [interrupt](interrupt.md) path. If the remaining work requires a blocking wait or pageable code, the driver needs a further handoff to a suitable [thread](../03-process-and-thread-lifecycles-images-and-notifications/thread.md) context.

Initialization records the deferred routine and context in the KDPC. A later insertion supplies the two per-invocation system arguments to the queue path. The routine address in a dump identifies the callback configured for that object. Measuring queue delay requires an enqueue time paired with an execution time for the same invocation.[^nt-evidence-1]

![From a device interrupt to deferred work](../../img/interrupt.svg)

A queued KDPC identifies a deferred routine and context. Once it runs, the routine may be visible on a processor stack even though it has left the queue. Use queue and execution timestamps to distinguish delayed dispatch from a long-running routine.

[^nt-evidence-1]: `ntoskrnl.26200.8737.c`, `nt!KeInitializeDpc` (line 527,619), `nt!KeInsertQueueDpc` (line 153,403), `nt!KiInsertQueueDpc` (line 153,409). See also `ntoskrnl.exe.26300.10075.c`, `nt!KeInitializeDpc` (lines 545,833–545,840), `nt!KeInsertQueueDpc` (lines 275,078–275,081).
