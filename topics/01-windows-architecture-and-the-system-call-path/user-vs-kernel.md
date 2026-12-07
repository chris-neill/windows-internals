# User vs kernel

[Chapter 01 — Windows Architecture and the System Call Path](../../01-windows-architecture-and-the-system-call-path.md)

Processor privilege and page permissions work together. A user thread can supply a virtual address as an argument to a service, but the transition into the kernel does not establish that the address is valid or suitable for the operation. The service interprets the request in light of its origin, the requested operation, and the address space in which the buffer is meaningful.

`ExGetPreviousMode` reads the current thread's recorded PreviousMode. A kernel routine can therefore execute with kernel privilege while handling arguments supplied by a user-mode caller. A stack location in nt and a previous mode of UserMode are consistent observations.[^nt-evidence-2]

In a trap context, inspect the saved execution mode separately from the thread's recorded previous mode. The former describes the interrupted instruction. The latter can affect how a service interprets caller-supplied arguments.

### What the service does with the recorded mode

In Windows 11 x64 build 26200.8737, `nt!NtQueryVirtualMemory` forwards both the address to query (`BaseAddress`) and the caller’s output buffer (`MemoryInformation`) to `nt!MmQueryVirtualMemory`. The latter reads `CurrentThread->PreviousMode`. On the user-mode path with a nonzero output length, the code checks output-buffer alignment and the bounds of the address range, then touches the buffer across page boundaries to probe it for writing. A fault in that probe concerns the buffer where the answer would go. The virtual address the caller asked about is a separate argument. See `ntoskrnl.26200.8737.c`, lines 1,570,918 and 1,571,126. [PreviousMode](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/previousmode)

Yarden Shafir describes an additional check on the x64 system-call path beginning with Windows 11 23H2. The entry code records `UserMode` on the thread. The return path checks that value before returning to user mode; a mismatch can produce bug check `PREVIOUS_MODE_MISMATCH` (0x1F9). A dump at that check identifies the failed return invariant. Establishing where the value changed requires earlier evidence from the same thread. [PreviousMode mitigation](https://windows-internals.com/random-windows-things-part-1-previousmode-mitigation/)

[^nt-evidence-2]: `ntoskrnl.26200.8737.c`, `nt!ExGetPreviousMode` (line 515,842). See also `ntoskrnl.exe.26300.10075.c`, `nt!ExGetPreviousMode` (lines 531,530–531,533).
