# MDL address mapping

[Chapter 05 — Virtual Address Spaces, Paging, and Memory Allocation](../../05-virtual-address-spaces-paging-and-memory-allocation.md)

An MDL identifies a set of physical pages. A user address and a system-space address can map those same pages, allowing a driver to keep accessing the buffer after the originating process context changes. Establishing the MDL for a user buffer requires access to the original address space. Flags such as MDL_MAPPED_TO_SYSTEM_VA and MDL_SOURCE_IS_NONPAGED_POOL describe existing state and affect which mapping operations are appropriate.[^sym-15]

In a worker thread, use the MDL's mapping state to determine which virtual address remains usable in the current process context.

[^sym-15]: Implementation entry point — `nt!MmMapLockedPagesSpecifyCache`, line 173,975 in `ntoskrnl.26200.8737.c`.
