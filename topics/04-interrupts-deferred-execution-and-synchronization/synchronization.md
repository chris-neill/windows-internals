# Synchronization

[Chapter 04 — Interrupts, Deferred Execution, and Synchronization](../../04-interrupts-deferred-execution-and-synchronization.md)

The allowable execution context narrows the choice of synchronization primitive. A dispatcher wait can put a [thread](../03-process-and-thread-lifecycles-images-and-notifications/thread.md) to sleep, a spin lock holds a processor in a short busy wait, and an interlocked operation can publish a single atomic state transition. Choose according to the invariant being protected: two individually atomic updates still leave an observable intermediate state between them.[^sym-9]

Identify the wait object, the waiter and the operation that can satisfy the wait. An owner is meaningful for a mutex, while an event can be signaled by a producer with no ownership relationship.

[^sym-9]: Implementation entry point — `nt!KeWaitForSingleObject`, line 277,457 in `ntoskrnl.26200.8737.c`.
