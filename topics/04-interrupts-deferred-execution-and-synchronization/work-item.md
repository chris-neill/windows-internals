# Work item

[Chapter 04 — Interrupts, Deferred Execution, and Synchronization](../../04-interrupts-deferred-execution-and-synchronization.md)

A producer running at DISPATCH_LEVEL can queue work for a system worker thread. The callback then runs at PASSIVE_LEVEL in the System process, so it can perform work that requires a wait. It does not inherit the submitting thread's user address space. The Io work-item family associates outstanding work with a device object and keeps that object referenced while the callback is pending.[^sym-4]

A worker stack supplies the callback actually running at passive level. The original submitter's stack is usually absent there. Correlate the work item's context or request identifier with the enqueue event to reconstruct its origin.

[^sym-4]: Implementation entry point — `nt!ExQueueWorkItem`, line 213,272 in `ntoskrnl.26200.8737.c`.
