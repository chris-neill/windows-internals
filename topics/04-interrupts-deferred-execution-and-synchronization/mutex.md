# Mutex

[Chapter 04 — Interrupts, Deferred Execution, and Synchronization](../../04-interrupts-deferred-execution-and-synchronization.md)

A kernel mutex, represented by a KMUTANT, is a dispatcher object with thread ownership and recursive acquisition semantics. A FAST_MUTEX and a KGUARDED_MUTEX provide other forms of exclusive synchronization with different acquisition constraints. Code using these primitives must account for their APC and [IRQL](irql.md) rules and whether recursive acquisition is permitted.[^sym-10]

The initial signal state has type-specific meaning. `KeInitializeMutex` initializes a mutant with a signal state of one. `KeInitializeSemaphore` installs the caller's initial count and records a separate limit. A one in the common dispatcher header means availability in the first case and one available unit in the second.[^nt-evidence-3]

For a KMUTANT, inspect the owner and waiting threads and follow the owner's stack. A thread waiting for the mutex establishes contention. A deadlock diagnosis additionally needs a cycle or other evidence that the owner cannot progress.

[Identifying the lock in a dump](../../field-notes/04-interrupts-deferred-execution-and-synchronization/mutex.md)

### What a PID in a mutex name identifies

CrySyS Lab observed Flame mutex names of the form `TH_POOL_SHD_PQOISNG_<PID>SYNCMTX`, where the embedded PID identified the process with which the component associated the mutex. The program chose that name. When examining a dump, record the name, resolve the handles to the underlying mutant object, and inspect its owning thread if it has one. These observations answer three different questions: which PID the program encoded, which processes held the object open, and which thread owned the mutex at capture time. A second process can open an existing named mutex, so its handle alone cannot identify the creator. [CrySyS Lab, *sKyWIper*, §3.5](https://icscsi.org/library/Documents/Cyber_Events/CrySys%20Lab%20-%20Flame%20v1.05.pdf#page=21) · [Named objects](https://learn.microsoft.com/en-us/windows/win32/sync/using-named-objects) · [Mutex ownership](https://learn.microsoft.com/en-us/windows/desktop/api/synchapi/nf-synchapi-releasemutex)

[^sym-10]: Implementation entry point — `nt!KeReleaseMutex`, line 227,514 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!KeReleaseMutex` (lines 376,969–376,980).

[^nt-evidence-3]: `ntoskrnl.26200.8737.c`, `nt!KeInitializeMutex` (line 564,950), `nt!KeInitializeSemaphore` (line 534,440). See also `ntoskrnl.exe.26300.10075.c`, `nt!KeInitializeMutex` (lines 580,467–580,479), `nt!KeInitializeSemaphore` (lines 555,180–555,188).
