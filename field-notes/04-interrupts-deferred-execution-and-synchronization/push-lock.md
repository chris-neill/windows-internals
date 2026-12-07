# Historical push-lock bit layout

[Field notes — Interrupts, Deferred Execution, and Synchronization](../04-interrupts-deferred-execution-and-synchronization.md)

This layout illustrates how an uncontended value and a contended value reuse the same bits. Check the target build’s `_EX_PUSH_LOCK` definition before decoding a captured word.

```
L  == Lock bit, This bit is set when the lock is held exclusive or shared
W  == Waiters present
K  == Waking threads or optimizing chains. This bit can't be set unless the waiters bit is set.
M  == Multiple shared owners present. When they release these threads must walk the waitblock list
SC == Share count
P  == Pointer to wait block

+--------------+---+---+---+---+
|      SC      | M | K | W | L | L, W, K and M are single bits W == 0
+--------------+---+---+---+---+

+--------------+---+---+---+---+
|      P       | M | K | W | L | W == 1. Pointer is the address of a chain of stack local wait blocks
+--------------+---+---+---+---+
```

[Chapter discussion — Push lock](../../topics/04-interrupts-deferred-execution-and-synchronization/push-lock.md)

**Build and component scope.** The cited kernel build supplies dispatcher, APC and DPC paths. Historical processor and interrupt-controller diagrams illustrate the named hardware or generation.
