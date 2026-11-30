# Interlocked operations

[Chapter 04 — Interrupts, Deferred Execution, and Synchronization](../../04-interrupts-deferred-execution-and-synchronization.md)

An interlocked increment or compare-and-exchange makes a particular update indivisible with respect to competing atomic operations. Compare-and-exchange is especially useful when an update depends on the value observed. If several fields jointly describe an object, the caller still needs a publication and lifetime protocol for the whole object.

For an interlocked state transition, identify the memory operand, expected old value and returned value where available. The final word in a dump cannot distinguish a successful exchange from several failed compare-exchange attempts followed by success.
