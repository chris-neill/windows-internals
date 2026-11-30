# Process manager

[Chapter 03 — Process and Thread Lifecycles, Images, and Notifications](../../03-process-and-thread-lifecycles-images-and-notifications.md)

The Process Manager brings together resources owned by other [executive](../01-windows-architecture-and-the-system-call-path/executive.md) components. Creating an EPROCESS establishes a process identity that can acquire an address space, token, handle table, and [threads](thread.md). Each ETHREAD contributes the execution state needed to run in that environment. The two objects have separate lifetimes and expose separate notification points.[^sym-1]

From an ETHREAD, identify its owning EPROCESS, then distinguish per-thread scheduling state from process-wide state such as the handle table. Two threads with different waits can still share the same table and address space.

[^sym-1]: Implementation entry point — `nt!PsLookupProcessByProcessId`, line 1,468,388 in `ntoskrnl.26200.8737.c`.
