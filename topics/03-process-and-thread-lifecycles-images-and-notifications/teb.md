# TEB

[Chapter 03 — Process and Thread Lifecycles, Images, and Notifications](../../03-process-and-thread-lifecycles-images-and-notifications.md)

The [thread](thread.md) environment block provides user-mode runtime state for one thread, including stack bounds, thread-local storage, and a link to the PEB. Architecture-specific segment-relative access makes common fields inexpensive to reach. In WinDbg, select the thread before using `!teb`; a switch of threads within the same process changes the TEB while leaving the process environment shared.[^sym-5]

Compare the saved user stack pointer with the bounds in that thread's TEB. For WOW64, establish the machine context before interpreting pointer-sized fields.

[Segment-relative access to the TEB](../../field-notes/03-process-and-thread-lifecycles-images-and-notifications/teb.md)

In a Windows ARM64 user-mode register context, `x18` supplies the current TEB address. Selecting a kernel-mode context changes how Windows uses that register. [Interpreting x18 in the selected context](../01-windows-architecture-and-the-system-call-path/kpcr.md)

[^sym-5]: Retrieving the thread environment block — `nt!PsGetThreadTeb`, line 529,515 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!PsGetThreadTeb` (lines 548,629–548,632).
