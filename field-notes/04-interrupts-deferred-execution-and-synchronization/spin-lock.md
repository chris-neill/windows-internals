# Spotting an in-stack queued acquisition

[Field notes — Interrupts, Deferred Execution, and Synchronization](../04-interrupts-deferred-execution-and-synchronization.md)

A `KLOCK_QUEUE_HANDLE` on the caller’s stack belongs to an in-stack queued acquisition. Follow that handle through the matching release. The handle identifies this acquisition even when several callers are queued on the same lock.

[Chapter discussion — Spin lock](../../topics/04-interrupts-deferred-execution-and-synchronization/spin-lock.md)

**Build and component scope.** The cited kernel build supplies dispatcher, APC and DPC paths. Historical processor and interrupt-controller diagrams illustrate the named hardware or generation.
