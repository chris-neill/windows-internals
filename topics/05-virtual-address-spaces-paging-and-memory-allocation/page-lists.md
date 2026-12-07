# Page lists

[Chapter 05 — Virtual Address Spaces, Paging, and Memory Allocation](../../05-virtual-address-spaces-paging-and-memory-allocation.md)

The [Memory Manager](memory-manager.md) groups available or transitional pages according to the work needed before reuse. A zeroed page is ready to satisfy a demand-zero request. A free page may first need clearing, a standby page still holds recoverable contents, and a modified page generally needs its contents written before reuse. Page-list movement describes changes in physical-page state across allocations.[^sym-12]

Geoff Chappell’s analysis of `MMPFNLIST_SHORT` identifies a compact list head for pages on the same NUMA node in the x64 Windows 10 builds he examined. It contains a count and forward and backward page-frame numbers. Those links identify entries in the PFN database. Treating them as virtual addresses loses the relationship to the physical pages. A node-local count also answers a narrower question than a machine-wide total, which matters when investigating uneven memory pressure across nodes.[^source-5]

A list head describes pages in a particular state or locality at capture. For a suspected shortage, compare available, modified and standby counts over time. One low count gives no rate of reclamation or writeback.

[^sym-12]: Implementation entry point — `nt!MiRemovePageAnyColor`, line 303,722 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!MiRemovePageAnyColor` (lines 238,286–238,441).

[^source-5]: Geoff Chappell, *MMPFNLIST_SHORT*.
