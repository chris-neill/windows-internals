# System process

[Chapter 03 — Process and Thread Lifecycles, Images, and Notifications](../../03-process-and-thread-lifecycles-images-and-notifications.md)

The System [process](process.md), conventionally PID 4, provides a process context for many [kernel](../05-virtual-address-spaces-paging-and-memory-allocation/kernel-space.md) [threads](thread.md), including system workers. A stack sampled there may belong to work queued by a driver on behalf of another process. The owner of the executing thread and the originator of an I/O request can therefore be different.[^sym-11]

For a system worker thread, the owning System process is often less informative than the active callback on its stack. Identify the callback's module and any queued operation it references to attribute the work.

[^sym-11]: Testing process identity — `nt!PsIsSystemProcess`, line 469,533 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!PsIsSystemProcess` (lines 488,306–488,309).
