# Interrupt routing on x86

[Field notes — Interrupts, Deferred Execution, and Synchronization](../04-interrupts-deferred-execution-and-synchronization.md)

The IDT vector identifies the processor entry. A device IRQ, an IDT vector and the Windows IRQL are separate values. When comparing two processors, use the IDT and interrupt-object state for the processor that took the interrupt.

[Chapter discussion — Interrupt](../../topics/04-interrupts-deferred-execution-and-synchronization/interrupt.md)

**Build and component scope.** The cited kernel build supplies dispatcher, APC and DPC paths. Historical processor and interrupt-controller diagrams illustrate the named hardware or generation.
