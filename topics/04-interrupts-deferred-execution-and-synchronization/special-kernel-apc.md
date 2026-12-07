# Special kernel APC

[Chapter 04 — Interrupts, Deferred Execution, and Synchronization](../../04-interrupts-deferred-execution-and-synchronization.md)

A special kernel APC executes its kernel routine at APC_LEVEL and has no normal routine. Windows uses this class on [I/O completion](../06-device-stacks-and-the-life-of-an-io-request/irp-completion.md) paths that require delivery in the requesting thread's context. A driver's registered IRP completion routine runs during stack unwind and can execute in a different thread. [Types of APCs](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/types-of-apcs)[^sym-7]

For delayed delivery, inspect the target thread's IRQL and special-APC disable state. Queue residence time requires timing evidence.

[^sym-7]: Suppressing kernel APC delivery in a guarded region — `nt!KeEnterGuardedRegion`, line 476,068 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!KeEnterGuardedRegion` (lines 491,882–491,888).
