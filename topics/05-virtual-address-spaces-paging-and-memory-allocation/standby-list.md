# Standby list

[Chapter 05 — Virtual Address Spaces, Paging, and Memory Allocation](../../05-virtual-address-spaces-paging-and-memory-allocation.md)

When a clean page leaves a working set, it can remain resident on a standby list. Its PFN entry records its priority. The implementation described here has eight priorities, numbered 0 through 7, with lower-priority pages preferred for reuse. A reference before reuse can return the page to a working set without a storage read.[^sym-13]

A page-fault count includes faults that require no storage I/O. Correlate the fault with its PTE state or with paging I/O before attributing latency to storage.

[^sym-13]: Implementation entry point — `nt!MiUnlinkStandbyPage`, line 81,037 in `ntoskrnl.26200.8737.c`.
