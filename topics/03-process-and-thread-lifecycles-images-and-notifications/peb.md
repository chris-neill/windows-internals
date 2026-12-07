# PEB

[Chapter 03 — Process and Thread Lifecycles, Images, and Notifications](../../03-process-and-thread-lifecycles-images-and-notifications.md)

The [process](process.md) environment block holds user-mode process state, including loader information, process parameters, and heap information. Starting at the PEB lets a debugger follow the process parameters to the command line or the loader data to a module list. Since the PEB resides in user memory, these observations describe what is present in that [address space](../05-virtual-address-spaces-paging-and-memory-allocation/user-space.md) at inspection time.[^sym-4]

If a trace records a mapping that an early dump’s loader list omits, check when the dump was taken relative to loader initialization. The image event records a mapping at a particular time. The list reached through `PEB.Ldr` can still be under construction.

[Inspecting user-mode state](../../field-notes/03-process-and-thread-lifecycles-images-and-notifications/peb.md)

[^sym-4]: Retrieving the process environment block — `nt!PsGetProcessPeb`, line 514,954 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!PsGetProcessPeb` (lines 530,417–530,420).
