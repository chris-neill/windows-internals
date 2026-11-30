# ERESOURCE

[Chapter 04 — Interrupts, Deferred Execution, and Synchronization](../../04-interrupts-deferred-execution-and-synchronization.md)

An ERESOURCE allows concurrent readers or one exclusive owner. File-system paths use this distinction when many operations can inspect shared state but an update must exclude them. Acquisition can block. The caller must satisfy the routine's IRQL and APC requirements and release the resource on every path that acquires it.[^sym-11]

Use the resource's shared/exclusive state and owner records to distinguish a writer waiting for readers from two writers contending. A reader-owned resource may have multiple owners to examine before the writer can proceed.

[Inspecting an executive resource](../../field-notes/04-interrupts-deferred-execution-and-synchronization/eresource.md)

[^sym-11]: Implementation entry point — `nt!ExAcquireResourceExclusiveLite`, line 85,734 in `ntoskrnl.26200.8737.c`.
