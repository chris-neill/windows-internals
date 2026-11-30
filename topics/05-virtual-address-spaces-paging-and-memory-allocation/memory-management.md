# Memory management

[Chapter 05 — Virtual Address Spaces, Paging, and Memory Allocation](../../05-virtual-address-spaces-paging-and-memory-allocation.md)

To investigate a fault, begin with the address and its owning process. A VAD describes the range and its protection, a [PTE](pte.md) describes the current translation, and a PFN entry describes the physical frame when one is involved. A mapped file adds a section and backing file to the chain. Each structure answers a narrower question than the general observation that a page fault occurred.[^sym-2]

A stack stopped at `MmAccessFault` establishes entry into fault handling. For finer attribution, the transition path contains `MiMakeTransitionPteValid`, while the hard-fault path can enter `MiIssueHardFaultIo` and wait for in-page completion. To assign a storage latency to a particular fault, correlate that I/O with the faulting thread and address.[^nt-evidence-1]

Correlate a faulting instruction with the address it accessed and the fault outcome. A successful demand fault can resume at the same instruction. A stack ending in the fault handler alone cannot establish an application-visible access violation.

[^sym-2]: Implementation entry point — `nt!NtAllocateVirtualMemory`, line 1,497,377 in `ntoskrnl.26200.8737.c`.

[^nt-evidence-1]: `ntoskrnl.26200.8737.c`, `nt!MmAccessFault` (line 103,284), `nt!MiResolveTransitionFault` (line 105,870), `nt!MiIssueHardFault` (line 316,561).
