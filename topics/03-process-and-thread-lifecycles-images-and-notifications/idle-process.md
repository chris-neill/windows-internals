# Idle process

[Chapter 03 — Process and Thread Lifecycles, Images, and Notifications](../../03-process-and-thread-lifecycles-images-and-notifications.md)

The idle [process](process.md) groups the idle [threads](thread.md) used when a processor has no runnable work. Each processor can execute its own idle thread, allowing scheduling and processor-power decisions to remain local. CPU time attributed to PID 0 consequently has a different interpretation from CPU time consumed by an application.[^sym-10]

An idle thread on one processor shows that the scheduler selected that processor's idle path. Check the other processors and ready-thread history before inferring that the entire machine had no runnable work.

[^sym-10]: Implementation entry point — `nt!PoIdle`, line 519,452 in `ntoskrnl.26200.8737.c`.
