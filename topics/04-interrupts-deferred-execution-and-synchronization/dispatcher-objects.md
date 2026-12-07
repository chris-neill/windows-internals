# Dispatcher objects

[Chapter 04 — Interrupts, Deferred Execution, and Synchronization](../../04-interrupts-deferred-execution-and-synchronization.md)

The dispatcher represents waitable state through a DISPATCHER_HEADER. Events, semaphores, kernel mutexes, timers, threads, and processes participate in this model. A wait block relates a waiting thread to an object. When a notification event is set it stays signaled until reset, allowing multiple waits to complete. A synchronization event can satisfy one waiting thread before resetting. A multi-object wait can require any one object or all of them to satisfy the wait.

What happens after a signal depends on the dispatcher object. Setting a notification event leaves it signaled until it is reset, so multiple eligible waiters can proceed. A synchronization event satisfies one wait and returns to the nonsignaled state. A semaphore records a count, and a successful wait consumes one unit. These differences matter when reading a dump after the fact. A nonsignaled synchronization event is consistent with a producer having set it and a waiter already having consumed the signal.[^source-1]

Interpret `SignalState` using the dispatcher-object type. For example, the same positive value can represent a signaled event or an available semaphore unit.

`KeSetEvent` has a short path for an already-signaled notification event when the caller passes `Wait = FALSE`: it returns the previous signaled state without walking the wait list. Conversely, `KeResetEvent` saves the previous signal state, clears it, and returns the saved value. A return value of one from either call can therefore describe the state *before* the call. It cannot count threads awakened by that operation.[^kernel-build-2]

[^source-1]: David Probert, *Synchronization Mechanisms* and *Thread Scheduling*.

[^kernel-build-2]: Windows 11 x64 decompilation, `ntoskrnl.26200.8737.c`, `nt!KeSetEvent` (line 82,361), `nt!KeResetEvent` (line 173,437). See also `ntoskrnl.exe.26300.10075.c`, `nt!KeSetEvent` (lines 107,246–107,660), `nt!KeResetEvent` (lines 140,239–140,274).
