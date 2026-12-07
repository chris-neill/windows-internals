# Interrupts, Deferred Execution, and Synchronization

[Contents](README.md)

When choosing where work can run, ask which thread must execute it, whether it can wait, and which memory it may touch. IRQL belongs to the current processor. Thread scheduling priority answers a different question about which runnable thread should receive processor time.

<a id="deferring-work"></a>

### Where did the interrupt work wait?

A driver might acknowledge an interrupt, queue a deferred procedure call (DPC), then hand work that can block to a system worker thread. A dump of a queued `KDPC` identifies its deferred routine. Measuring queue delay requires a trace of one particular invocation. For example, driver instrumentation could record a sequence number and timestamp when the DPC is queued and record that same number and a second timestamp at routine entry. Subtract the two times for that sequence number. Matching by routine address alone can pair the enqueue with a different invocation. Once the work item runs, its worker-thread stack can explain a subsequent wait at `PASSIVE_LEVEL`. An [APC](topics/04-interrupts-deferred-execution-and-synchronization/apc.md) has a different constraint: its target is a particular thread, so that thread’s delivery state matters.[^nt-evidence-1]

## In this chapter

<a id="execution-context"></a>

- [Execution context](topics/04-interrupts-deferred-execution-and-synchronization/execution-context.md)

<a id="interrupt"></a>

- [Interrupt](topics/04-interrupts-deferred-execution-and-synchronization/interrupt.md)

<a id="arm64-interrupt-dispatch"></a>

- [Following an ARM64 interrupt from the controller to the ISR](topics/04-interrupts-deferred-execution-and-synchronization/arm64-interrupt-dispatch.md)

<a id="irql"></a>

- [IRQL](topics/04-interrupts-deferred-execution-and-synchronization/irql.md)

<a id="dpc"></a>

- [DPC](topics/04-interrupts-deferred-execution-and-synchronization/dpc.md)

<a id="work-item"></a>

- [Work item](topics/04-interrupts-deferred-execution-and-synchronization/work-item.md)

<a id="apc"></a>

- [APC](topics/04-interrupts-deferred-execution-and-synchronization/apc.md)

<a id="kernel-apc"></a>

- [Kernel APC](topics/04-interrupts-deferred-execution-and-synchronization/kernel-apc.md)

<a id="special-kernel-apc"></a>

- [Special kernel APC](topics/04-interrupts-deferred-execution-and-synchronization/special-kernel-apc.md)

<a id="user-apc"></a>

- [User APC](topics/04-interrupts-deferred-execution-and-synchronization/user-apc.md)

<a id="synchronization"></a>

- [Synchronization](topics/04-interrupts-deferred-execution-and-synchronization/synchronization.md)

<a id="dispatcher-objects"></a>

- [Dispatcher objects](topics/04-interrupts-deferred-execution-and-synchronization/dispatcher-objects.md)

<a id="mutex"></a>

- [Mutex](topics/04-interrupts-deferred-execution-and-synchronization/mutex.md)

<a id="eresource"></a>

- [ERESOURCE](topics/04-interrupts-deferred-execution-and-synchronization/eresource.md)

<a id="push-lock"></a>

- [Push lock](topics/04-interrupts-deferred-execution-and-synchronization/push-lock.md)

<a id="spin-lock"></a>

- [Spin lock](topics/04-interrupts-deferred-execution-and-synchronization/spin-lock.md)

<a id="interlocked-operations"></a>

- [Interlocked operations](topics/04-interrupts-deferred-execution-and-synchronization/interlocked-operations.md)

[Field notes and listings](field-notes/04-interrupts-deferred-execution-and-synchronization.md)

[^nt-evidence-1]: `ntoskrnl.26200.8737.c`, `nt!KeInitializeDpc` (line 527,619), `nt!KeInsertQueueDpc` (line 153,403), `nt!KiInsertQueueDpc` (line 153,409). See also `ntoskrnl.exe.26300.10075.c`, `nt!KeInitializeDpc` (lines 545,833–545,840), `nt!KeInsertQueueDpc` (lines 275,078–275,081).
