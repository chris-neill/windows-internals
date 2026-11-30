# User vs kernel

[Chapter 01 — Windows Architecture and the System Call Path](../../01-windows-architecture-and-the-system-call-path.md)

Processor privilege and page permissions work together. A user thread can supply a virtual address as an argument to a service, but the transition into the kernel does not establish that the address is valid or suitable for the operation. The service interprets the request in light of its origin, the requested operation, and the address space in which the buffer is meaningful.

`ExGetPreviousMode` reads the current thread's recorded PreviousMode. A kernel routine can therefore execute with kernel privilege while handling arguments supplied by a user-mode caller. A stack location in nt and a previous mode of UserMode are consistent observations.[^nt-evidence-2]

In a trap context, inspect the saved execution mode separately from the thread's recorded previous mode. The former describes the interrupted instruction. The latter can affect how a service interprets caller-supplied arguments.

[^nt-evidence-2]: `ntoskrnl.26200.8737.c`, `nt!ExGetPreviousMode` (line 515,842).
