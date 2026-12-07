# Identifying the lock in a dump

[Field notes — Interrupts, Deferred Execution, and Synchronization](../04-interrupts-deferred-execution-and-synchronization.md)

A kernel mutex appears as a `KMUTANT` dispatcher object. A `FAST_MUTEX` has its own owner, count, contention state and event. Check the type before interpreting a field as a dispatcher wait list.

[Chapter discussion — Mutex](../../topics/04-interrupts-deferred-execution-and-synchronization/mutex.md)

**Build and component scope.** The cited kernel build supplies dispatcher, APC and DPC paths. Historical processor and interrupt-controller diagrams illustrate the named hardware or generation.
