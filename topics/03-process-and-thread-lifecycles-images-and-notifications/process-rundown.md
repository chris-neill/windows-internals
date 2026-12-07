# Process rundown

[Chapter 03 — Process and Thread Lifecycles, Images, and Notifications](../../03-process-and-thread-lifecycles-images-and-notifications.md)

[Thread](thread.md) exit starts with resources that belong to that thread. The kernel coordinates rundown, delivers applicable thread notifications, handles outstanding thread-associated I/O, and releases thread-specific state such as the [TEB](teb.md) and windowing data. Other threads in the [process](process.md) may still need the address space and [handle table](../02-the-object-manager-namespaces-and-handles/handle-table.md), so ordinary thread exit cannot dispose of them.[^nt-evidence-5]

Thread I/O rundown has a cancellation phase. `IoCancelThreadIo` calls `IoCancelIrp` and has separate paths for waiting and disassociating a request. A trace of a cancellation attempt at thread exit consequently does not supply the final status of every outstanding IRP. An outstanding request can outlive the initiating thread’s involvement.[^nt-evidence-5]

A caller can ask for protection against process exit. `PsAcquireProcessExitSynchronization` returns success if it acquires the process rundown reference and `STATUS_PROCESS_IS_TERMINATING` if acquisition fails. The return value tells you whether the caller acquired protection. A failed acquisition alone does not date the last thread’s exit.[^sym-12]

The last exiting thread changes the scope of cleanup. Process-exit notifications and [job](job.md) accounting become relevant, handles are closed, and references supporting the image and address space are released as teardown proceeds. The process becomes signaled, allowing waiters to observe termination. A process handle retained by a debugger can keep the terminated process object alive after its [user address space](../05-virtual-address-spaces-paging-and-memory-allocation/user-space.md) has gone. The precise teardown order is build-dependent.

![Overlapping lifetimes of two threads, the process address space, and a process object retained by a debugger.](../../img/process-rundown-lifetimes.svg)

In this example, one thread exits while another still uses the address space. After the last thread exits and process cleanup releases the address space, a debugger’s outstanding handle still refers to the process object. The bands show relative lifetimes. For the exit path on build 26200.8737, see `nt!PspExitThread`.[^nt-evidence-5]

[Separating thread exit from last-thread cleanup](../../field-notes/03-process-and-thread-lifecycles-images-and-notifications/process-rundown.md)

[^sym-12]: Implementation entry point — `nt!PsAcquireProcessExitSynchronization`, line 1,467,051 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!PsAcquireProcessExitSynchronization` (lines 1,383,860–1,383,863).

[^nt-evidence-5]: `ntoskrnl.26200.8737.c`, `nt!PspExitThread` (line 1,477,584), `nt!IoCancelThreadIo` (line 1,477,943).
