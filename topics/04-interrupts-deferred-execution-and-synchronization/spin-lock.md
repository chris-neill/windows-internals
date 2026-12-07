# Spin lock

[Chapter 04 — Interrupts, Deferred Execution, and Synchronization](../../04-interrupts-deferred-execution-and-synchronization.md)

A spin lock serializes a short critical section without putting the waiter to sleep. Raising [IRQL](irql.md) on the local processor prevents particular forms of local preemption; the atomic lock still matters because another processor can enter the same code concurrently. Everything touched while holding an ordinary [executive](../01-windows-architecture-and-the-system-call-path/executive.md) spin lock must be accessible at DISPATCH_LEVEL.[^sym-13]

A spinning stack at elevated IRQL locates an acquisition path. Sample the other processors or collect contention timing to find the holder. A raw KSPIN_LOCK value generally does not identify an owning thread.

[Spotting an in-stack queued acquisition](../../field-notes/04-interrupts-deferred-execution-and-synchronization/spin-lock.md)

[^sym-13]: Implementation entry point — `nt!KeAcquireSpinLockRaiseToDpc`, line 153,761 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!KeAcquireSpinLockRaiseToDpc` (lines 275,435–275,453).
