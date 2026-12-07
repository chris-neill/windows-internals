# Inspecting an executive resource

[Field notes — Interrupts, Deferred Execution, and Synchronization](../04-interrupts-deferred-execution-and-synchronization.md)

Use the owner and waiter information for the specific `ERESOURCE` when examining contention. A thread blocked on shared acquisition may be behind an exclusive waiter. Record the acquisition routine as well as the current owner.

[Chapter discussion — ERESOURCE](../../topics/04-interrupts-deferred-execution-and-synchronization/eresource.md)

**Build and component scope.** The cited kernel build supplies dispatcher, APC and DPC paths. Historical processor and interrupt-controller diagrams illustrate the named hardware or generation.
