# IRQL

[Chapter 04 — Interrupts, Deferred Execution, and Synchronization](../../04-interrupts-deferred-execution-and-synchronization.md)

Interrupt request level describes what can preempt the current processor. Raising IRQL masks applicable [interrupts](interrupt.md) at equal or lower levels on that processor; it leaves other processors free to run. At DISPATCH_LEVEL, code must be resident and cannot wait for an operation that would block. A high scheduling priority gives a runnable [thread](../03-process-and-thread-lifecycles-images-and-notifications/thread.md) preference for CPU time but does not relax these IRQL constraints.[^sym-3]

| Relative level | Examples | Execution constraint |
| --- | --- | --- |
| Higher hardware IRQLs | Clock and device interrupt handling | Interrupts masked by priority |
| DISPATCH_LEVEL • 2 | Ordinary DPC and dispatcher | Resident code and data |
| APC_LEVEL • 1 | Special kernel APC | Normal kernel APC deferred |
| PASSIVE_LEVEL • 0 | Ordinary thread execution | Blocking possible when context permits |

A single IRQL sample gives no duration. To investigate a stall, inspect ISR and DPC execution times on the affected processor.

[^sym-3]: Implementation entry point — `nt!KeRaiseIrqlToDpcLevel`, line 453,619 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!KeRaiseIrqlToDpcLevel` (lines 467,014–467,023).
