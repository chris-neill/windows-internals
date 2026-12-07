# PFN database

[Chapter 05 — Virtual Address Spaces, Paging, and Memory Allocation](../../05-virtual-address-spaces-paging-and-memory-allocation.md)

The page frame number database records state for [physical pages](memory-management.md) managed by Windows. An entry can tie a frame to a controlling [PTE](pte.md) and carry counts and list links whose meaning depends on the page's state. Determine that state before interpreting overlapping fields. A single physical page can back several valid virtual mappings.[^sym-10]

![PTE states and corresponding PFN records](../../img/pfn-database.svg)

![Physical page state transitions](../../img/page-frame-trans.svg)

| Page use | Examples of state-dependent metadata |
| --- | --- |
| Working set | Working-set index and share count |
| Standby or modified list | Forward and backward list links |
| I/O in progress | Event associated with pending I/O |
| Kernel stack | Stack ownership and linkage |
| Across states | PTE address, flags, reference count, original PTE |

The physical page number selects a PFN database entry, but the page's current use determines how to read it. Early versions already overlaid a list link, a working-set index and an event pointer in the first union. A page moving between a working set and a page list can therefore change the meaning of the same bytes. Identify its state and the target build before following a union member as a pointer. A symbol declaration gives all the possible interpretations at once.[^source-1]

The PTE describes one mapping. Its PFN selects the record for the underlying physical page, which can participate in several mappings.

[^sym-10]: Using page-frame metadata to recover a virtual address — `nt!MmGetVirtualForPhysical`, line 997,838 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!MmGetVirtualForPhysical` (lines 1,016,858–1,016,862).

[^source-1]: Geoff Chappell, *MMPFN Union 1*; David Probert, *Advanced Virtual Memory*, “PFN Fields”.
