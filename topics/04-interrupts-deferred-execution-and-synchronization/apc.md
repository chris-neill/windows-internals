# APC

[Chapter 04 — Interrupts, Deferred Execution, and Synchronization](../../04-interrupts-deferred-execution-and-synchronization.md)

An asynchronous procedure call targets a particular [thread](../03-process-and-thread-lifecycles-images-and-notifications/thread.md). Queuing a KAPC and delivering it are separate events. Delivery depends on the APC class and the thread's execution state. WinDbg's `!apc` command can help identify queued APCs.[^sym-5]

| Class | Execution of the payload | Delivery detail |
| --- | --- | --- |
| Normal kernel APC | Normal routine at PASSIVE_LEVEL | A critical region defers normal kernel APC delivery. |
| Special kernel APC | Kernel routine at APC_LEVEL | Can run while normal kernel APCs are disabled in a critical region. A guarded region defers both classes. |
| Regular user APC | User routine in user mode | An alertable user-mode wait provides a delivery opportunity. |
| Special user APC | User routine in user mode | Supports delivery without an alertable wait. |

[Types of APCs](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/types-of-apcs)

A queue snapshot establishes that delivery is pending. To establish execution, look for a delivery event or a target-thread stack inside the routine.

[^sym-5]: Implementation entry point — `nt!KeInsertQueueApc`, line 228,006 in `ntoskrnl.26200.8737.c`.
