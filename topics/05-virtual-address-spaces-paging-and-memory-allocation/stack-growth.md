# Stack growth

[Chapter 05 — Virtual Address Spaces, Paging, and Memory Allocation](../../05-virtual-address-spaces-paging-and-memory-allocation.md)

A user-mode [thread](../03-process-and-thread-lifecycles-images-and-notifications/thread.md) stack occupies a reserved address range. Only part of that range needs to be committed initially. The executable's stack settings and the thread-creation arguments determine the reserve and initial commit sizes. With `CreateThread`, a nonzero stack size normally specifies the initial commit size. With `STACK_SIZE_PARAM_IS_A_RESERVATION`, it specifies the reservation instead.[^sym-18]

A committed guard page marks the growth boundary. Touching it triggers a guard-page exception. During normal stack growth Windows can commit additional space and establish a new guard farther into the reservation. Once the stack exhausts its available growth space, further growth fails with stack overflow. In a debugger, distinguish the stack's reservation, its current committed extent, and the guard page before interpreting any page count. [Thread stack size](https://learn.microsoft.com/en-us/windows/win32/procthread/thread-stack-size)

Compare the TEB stack base and limit with the reserved virtual range. A guard-page fault near the committed boundary can precede normal user-stack growth. A later stack-overflow status is a separate outcome.

[^sym-18]: Implementation entry point — `nt!MmGrowKernelStack`, line 1,002,355 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!MmGrowKernelStack` (lines 1,021,756–1,021,759).
