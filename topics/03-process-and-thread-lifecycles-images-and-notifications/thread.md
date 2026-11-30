# Thread

[Chapter 03 — Process and Thread Lifecycles, Images, and Notifications](../../03-process-and-thread-lifecycles-images-and-notifications.md)

Windows schedules threads. A KTHREAD carries kernel scheduling state, including priority and wait state. A user thread also has a user stack and a TEB. When diagnosing a stalled process, start with the thread that owns the operation and inspect its wait and kernel stack.[^sym-3]

`PsGetNextProcessThread` takes a process, traverses thread membership under synchronization and attempts to acquire a safe reference to the next thread. The reference keeps the returned thread object available for inspection. It says nothing about whether the scheduler dispatched the thread during the enumeration.[^nt-evidence-2]

**Pseudocode** · `nt!PsGetNextProcessThread`, `ntoskrnl.26200.8737.c`, lines 1,466,125–1,466,147

```text
candidate = successor of previous thread, or first thread if starting
while candidate is a list entry:
    if a safe object reference can be taken on its thread:
        selected = candidate.thread
        break
    candidate = candidate.next
release the process thread-list lock
if previous thread was supplied:
    drop its reference
return the referenced thread, or NULL if none was selected
```

![Thread scheduling states](../../img/thread-states.svg)

![Thread priority across waits and CPU bursts](../../img/priority-boost.svg)

![Thread and process structure relationships](../../img/thread-struct-relation.svg)

Consider a thread waiting on an event. Satisfying the wait makes it eligible to run. The scheduler must still choose an eligible processor and decide whether the thread should displace the current one or join a ready queue. In the scheduler David Probert describes in *Thread Scheduling*, some threads first went onto a per-processor deferred-ready list while that placement decision was pending. A trace can therefore show an interval between the signal, the ready event and the context switch. Only the final transition establishes when the thread resumed execution.[^source-2]

In an ETHREAD, the embedded KTHREAD describes scheduling and wait state. The TEB belongs to the user-mode side. A thread stalled in a kernel wait may have both a useful kernel stack and a user stack whose pages the dump did not capture.

[^sym-3]: Implementation entry point — `nt!PsLookupThreadByThreadId`, line 1,324,704 in `ntoskrnl.26200.8737.c`.

[^nt-evidence-2]: `ntoskrnl.26200.8737.c`, `nt!PsGetNextProcessThread` (line 1,466,102).

[^source-2]: David Probert, *Thread Scheduling*, “Thread scheduling states” and “KiDeferredReadyThread”.
