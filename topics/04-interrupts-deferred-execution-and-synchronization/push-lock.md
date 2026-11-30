# Push lock

[Chapter 04 — Interrupts, Deferred Execution, and Synchronization](../../04-interrupts-deferred-execution-and-synchronization.md)

An executive push [lock](synchronization.md) packs the uncontended state into a pointer-sized field. Readers can acquire it in shared mode, while a writer requests exclusive ownership. On contention, waiters supply the extra state needed to block and wake. Normal kernel APC delivery must be disabled around acquisition as required by the interface. Recursive acquisition can deadlock.[^sym-12]

[Historical push-lock bit layout](../../field-notes/04-interrupts-deferred-execution-and-synchronization/push-lock.md)

An EX_PUSH_LOCK encodes acquisition and contention state compactly. Decode it for the target build. A contended snapshot identifies a synchronization point but generally supplies less ownership information than an ERESOURCE.

[^sym-12]: Implementation entry point — `nt!ExfAcquirePushLockExclusiveEx`, line 278,581 in `ntoskrnl.26200.8737.c`.
