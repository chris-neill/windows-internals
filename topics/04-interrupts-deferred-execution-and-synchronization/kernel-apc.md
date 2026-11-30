# Kernel APC

[Chapter 04 — Interrupts, Deferred Execution, and Synchronization](../../04-interrupts-deferred-execution-and-synchronization.md)

During delivery of a normal kernel APC, `KAPC.KernelRoutine` runs first at APC_LEVEL. If a normal routine remains scheduled, the dispatcher lowers IRQL to PASSIVE_LEVEL and invokes `KAPC.NormalRoutine` in the target thread. If you break during delivery, check which routine is running before deciding whether it can block.[^sym-6]

`KeEnterCriticalRegion` adjusts the current thread's normal kernel-APC disable count. `KeAreAllApcsDisabled` tests a broader condition that includes special-APC disable state, interrupt state and IRQL. Entering a critical region alone consequently does not imply that every form of kernel APC delivery has stopped.[^nt-evidence-2]

**Pseudocode** · `nt!KiDeliverApc`, `ntoskrnl.26200.8737.c`, lines 206,822–206,888

```text
if thread.SpecialApcDisable != 0:
    skip the kernel APC queue walk
when examining the first queued kernel APC under the thread lock:
    if the APC has a NormalRoutine:
        if thread.ApcState.InProgressFlags != 0 or thread.KernelApcDisable != 0:
            release the lock and leave the APC queued
        otherwise unlink the APC for delivery
```

[^sym-6]: Implementation entry point — `nt!KiDeliverApc`, line 206,749 in `ntoskrnl.26200.8737.c`.

[^nt-evidence-2]: `ntoskrnl.26200.8737.c`, `nt!KeEnterCriticalRegion` (line 470,844), `nt!KeAreAllApcsDisabled` (line 398,546).
