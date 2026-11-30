# Process list

[Chapter 03 — Process and Thread Lifecycles, Images, and Notifications](../../03-process-and-thread-lifecycles-images-and-notifications.md)

The [Process Manager](process-manager.md) maintains links among active process objects. Other components maintain their own memberships, such as the [processes](process.md) associated with a job or session. A list walk is therefore meaningful only with its membership rule and observation time. An EPROCESS can remain referenced after its process has exited.[^sym-8]

The active process list provides a point-in-time enumeration. A referenced process object can survive removal during exit. Compare object identity and exit state before interpreting a discrepancy between a saved handle and a later listing.

Looking up one known PID takes a different path from enumerating the active processes. In build 26200.8737, `PsLookupProcessByProcessId` consults the kernel client-ID table (`PspCidTable`). On success the caller receives a referenced process object and must release the reference. In a dump, a PID is a lookup key, an EPROCESS pointer identifies the object during its lifetime, and a caller's process handle carries granted access. A successful PID lookup does not establish that the caller opened such a handle. [Process lookup contract](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ntifs/nf-ntifs-pslookupprocessbyprocessid)[^kernel-build-1]

[System and idle process landmarks](../../field-notes/03-process-and-thread-lifecycles-images-and-notifications/process-list.md)

[^sym-8]: Implementation entry point — `nt!PsGetNextProcess`, line 1,345,702 in `ntoskrnl.26200.8737.c`.

[^kernel-build-1]: Windows 11 x64 decompilation, `ntoskrnl.26200.8737.c`, `nt!PsLookupProcessByProcessId` (line 1,468,388).
