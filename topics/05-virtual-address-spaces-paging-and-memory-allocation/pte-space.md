# PTE space

[Chapter 05 — Virtual Address Spaces, Paging, and Memory Allocation](../../05-virtual-address-spaces-paging-and-memory-allocation.md)

The Memory Manager needs a virtual route to the paging structures themselves. Recursive mapping schemes expose these structures through a kernel address range, allowing software to locate the entry controlling a given address. The active page tables and the build's layout determine what that calculation yields. Fixed historical PTE base addresses require matching build evidence.[^sym-9]

Distinguish the virtual address being translated from the kernel virtual address at which its paging entry is visible. The latter addresses translation metadata. Fixed self-map addresses from an older diagram need verification on the target build.

[^sym-9]: Reserving system PTEs — `nt!MiReservePtes`, line 174,197 in `ntoskrnl.26200.8737.c`.
