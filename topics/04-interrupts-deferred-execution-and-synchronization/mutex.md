# Mutex

[Chapter 04 — Interrupts, Deferred Execution, and Synchronization](../../04-interrupts-deferred-execution-and-synchronization.md)

A kernel mutex, represented by a KMUTANT, is a dispatcher object with thread ownership and recursive acquisition semantics. A FAST_MUTEX and a KGUARDED_MUTEX provide other forms of exclusive synchronization with different acquisition constraints. Code using these primitives must account for their APC and [IRQL](irql.md) rules and whether recursive acquisition is permitted.[^sym-10]

The initial signal state has type-specific meaning. `KeInitializeMutex` initializes a mutant with a signal state of one. `KeInitializeSemaphore` installs the caller's initial count and records a separate limit. A one in the common dispatcher header means availability in the first case and one available unit in the second.[^nt-evidence-3]

For a KMUTANT, inspect the owner and waiting threads and follow the owner's stack. A thread waiting for the mutex establishes contention. A deadlock diagnosis additionally needs a cycle or other evidence that the owner cannot progress.

[Identifying the lock in a dump](../../field-notes/04-interrupts-deferred-execution-and-synchronization/mutex.md)

[^sym-10]: Implementation entry point — `nt!KeReleaseMutex`, line 227,514 in `ntoskrnl.26200.8737.c`.

[^nt-evidence-3]: `ntoskrnl.26200.8737.c`, `nt!KeInitializeMutex` (line 564,950), `nt!KeInitializeSemaphore` (line 534,440).
