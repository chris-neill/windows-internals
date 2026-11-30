# User APC

[Chapter 04 — Interrupts, Deferred Execution, and Synchronization](../../04-interrupts-deferred-execution-and-synchronization.md)

A regular user APC delivers a user-mode callback to its target thread, commonly during an alertable wait. An application using APC-based asynchronous I/O can receive its completion notification this way. The application's callback is a separate stage from a driver's [completion routine](../06-device-stacks-and-the-life-of-an-io-request/irp-completion.md) and the kernel APC used on some final-delivery paths.[^sym-8]

Match the queued user routine to the target thread. For an ordinary user APC, look for an alertable wait or another applicable delivery point and a subsequent user dispatcher frame. Enqueue success by itself proves only that queuing succeeded.

[^sym-8]: Implementation entry point — `nt!KiInitializeUserApc`, line 427,018 in `ntoskrnl.26200.8737.c`.
