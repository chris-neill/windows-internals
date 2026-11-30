# Exception handling

[Chapter 01 — Windows Architecture and the System Call Path](../../01-windows-architecture-and-the-system-call-path.md)

Windows dispatches an exception in the context of the affected thread. A handler that unwinds the stack can remove frames that were present when the exception arose.

The kernel-side boundary is visible in `KiDispatchException`. Paths in this routine construct a context from kernel frames, offer the exception to a debugger, or prepare a context for user-mode dispatch. A saved context and an exception record serve different purposes even when both are displayed at the same breakpoint. The subsequent user-mode handler search belongs to Ntdll.[^nt-evidence-3]

A fault in user code first transfers control to a kernel trap handler. If the exception is offered to the application, Windows arranges for the thread to resume at a user-mode dispatcher with an exception record and a saved context. The exception record describes the event, while the context supplies the register state at the fault. The user dispatcher searches for a handler and can request continuation with a supplied context. A debugger stopped at the dispatcher therefore sees two meaningful instruction pointers. Its current instruction belongs to dispatch, while the saved one identifies where the application faulted.[^source-2]

[Architecture-specific exception data](../../field-notes/01-windows-architecture-and-the-system-call-path/exception-handling.md)

[^nt-evidence-3]: `ntoskrnl.26200.8737.c`, `nt!KiDispatchException` (line 429,037).

[^source-2]: David Probert, *Traps, Interrupts, Exceptions*, “KiDispatchException” through “RtlDispatchException”.
