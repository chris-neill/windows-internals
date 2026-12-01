# Interrupt

[Chapter 04 — Interrupts, Deferred Execution, and Synchronization](../../04-interrupts-deferred-execution-and-synchronization.md)

A device signals that it needs attention. The interrupt controller and processor deliver the interrupt to the registered handler, and the kernel invokes the driver's interrupt service routine at the assigned device IRQL. The ISR acknowledges the device and records enough state to continue later. Deferring the rest limits the time other work is masked at that priority.[^sym-2]

![From a device interrupt to deferred work](../../img/interrupt.svg)

Timer expiration illustrates another distinction between interrupt and dispatcher state. A timer carries both a due-time interpretation and dispatcher behavior when the timer expires. In the historical KTIMER header, a byte recorded whether the due time was absolute. Windows 7 packed that indication into a flags byte when it added support for coalescable timers, whose callers can permit some delay. Decode the header using both the object type and build before interpreting a nonzero byte as an absolute deadline.[^source-3]

An ISR stack establishes which handler ran on the selected processor. Match the interrupt object or vector and device context to later DPC activity. CPU number and proximity in time alone can join unrelated interrupts.

[Interrupt routing on x86](../../field-notes/04-interrupts-deferred-execution-and-synchronization/interrupt.md)

[Following an ARM64 interrupt from the controller to the ISR](arm64-interrupt-dispatch.md)

[^sym-2]: Implementation entry point — `nt!KiCallInterruptServiceRoutine`, line 274,228 in `ntoskrnl.26200.8737.c`.

[^source-3]: Geoff Chappell, *TimerControlFlags*.
