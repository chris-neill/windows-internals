# Page locked memory

[Chapter 05 — Virtual Address Spaces, Paging, and Memory Allocation](../../05-virtual-address-spaces-paging-and-memory-allocation.md)

A driver can lock the physical pages backing a buffer so they remain resident during an operation. The virtual range can be contiguous while its frames are scattered throughout RAM. An MDL records those frames. If a device needs a particular DMA addressing arrangement, its DMA interface must also account for device and platform constraints.

`MmProbeAndLockPages` can raise an exception while processing the pages. If you break inside the routine, the MDL may still be incomplete. Once the call returns successfully, the driver can use the MDL to identify the locked pages.[^nt-evidence-3]

For an I/O buffer, establish which operation locked the pages and which path releases them. Locked PFNs remain available for the request's lifetime, but their original user virtual address still depends on process context.

[Identifying how pages were acquired](../../field-notes/05-virtual-address-spaces-paging-and-memory-allocation/page-locked-memory.md)

[^nt-evidence-3]: `ntoskrnl.26200.8737.c`, `nt!MmProbeAndLockPages` (line 94,499).
