# Execution context

[Chapter 04 — Interrupts, Deferred Execution, and Synchronization](../../04-interrupts-deferred-execution-and-synchronization.md)

Before following a callback, identify its processor IRQL, current [thread](../03-process-and-thread-lifecycles-images-and-notifications/thread.md), and current process address space. An ISR can [interrupt](interrupt.md) an unrelated thread. A [DPC](dpc.md) can continue device work on an arbitrary thread's stack context, while a work item runs on a system worker thread. Only a mechanism targeting a particular thread, such as an [APC](apc.md), gives that thread's identity by construction.[^sym-1]

A kernel thread may temporarily attach to another process to access its user virtual addresses. The thread keeps its identity, but address translation now uses the attached process, and the kernel accounts for the change in its APC state. For a stack that crosses an attach, record both the owning process and the active address space. Decoding a user pointer against the owner's page tables can produce a plausible address belonging to an entirely different allocation.[^source-2]

On Windows 11 build 26200.8737, `PsGetCurrentProcess` reads the process from the running thread's APC state. If the thread has attached to another process, that result identifies the attached context. Record both the owning process and the attached process when explaining a kernel worker's access to user memory.[^kernel-build-1]

[^sym-1]: Implementation entry point — `nt!KeStackAttachProcess`, line 230,145 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!KeStackAttachProcess` (lines 116,672–116,675).

[^source-2]: David Probert, *Thread Scheduling*, “Kernel Thread Attach” and “KiAttachProcess”.

[^kernel-build-1]: Windows 11 x64 decompilation, `ntoskrnl.26200.8737.c`, `nt!PsGetCurrentProcess` (line 472,271). See also `ntoskrnl.exe.26300.10075.c`, `nt!PsGetCurrentProcess` (lines 490,586–490,589).
