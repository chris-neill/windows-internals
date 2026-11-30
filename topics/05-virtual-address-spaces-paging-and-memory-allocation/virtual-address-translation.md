# Virtual address translation

[Chapter 05 — Virtual Address Spaces, Paging, and Memory Allocation](../../05-virtual-address-spaces-paging-and-memory-allocation.md)

The processor uses portions of a [virtual address](virtual-address-space.md) to index successive paging structures, obtaining a physical frame and combining it with the page offset. A translation lookaside buffer can satisfy later accesses without another walk. The two-level x86 illustration and the x64 illustration describe different paging modes. Large pages can terminate the walk at an earlier level.[^sym-7]

![Multiple virtual pages map into physical memory](../../img/memory-v-to-p.svg)

![Virtual-to-physical translation](../../img/vaddr-trans-overview.svg)

![Two-level x86 translation without PAE](../../img/vaddr-trans.svg)

![Four-level x64 address translation for 4 KiB pages](../../img/vaddr-trans-64.svg)

For a dump with the necessary pages, establish the process context, then run `!pte <VA>`. If a valid leaf identifies a PFN, inspect that frame with `!pfn <PFN>`. If the entry instead encodes a transition or other software state, interpret that state before following any apparent page number. This connects one virtual mapping to its physical page without assuming that every committed page has a valid hardware translation. [WinDbg paging-entry display](https://learn.microsoft.com/en-us/windows-hardware/drivers/debuggercmds/-pte)

If an intermediate paging entry is absent, the hardware walk stops there. With [KVA shadow](../01-windows-architecture-and-the-system-call-path/kernel-va-shadow.md), the same kernel address can have a valid translation through the process’s kernel root and no translation through its user root.

[^sym-7]: Implementation entry point — `nt!MmGetPhysicalAddress`, line 165,465 in `ntoskrnl.26200.8737.c`.
