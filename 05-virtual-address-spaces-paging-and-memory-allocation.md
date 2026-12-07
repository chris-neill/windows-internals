# Virtual Address Spaces, Paging, and Memory Allocation

[Contents](README.md)

A virtual address prompts three separate questions. Which allocation contains it? How will the processor translate it? If a physical page is resident, who is using that page? A virtual address descriptor (VAD) describes an address range, a page-table entry (PTE) describes translation state, and the page frame number (PFN) database tracks physical pages. A single inspection often needs all three views.

<a id="from-a-mapped-view-to-a-resident-page"></a>

### Did this page fault require a storage read?

If a thread faults on the second page of a mapped file, find the VAD covering the fault address in that process and inspect the PTE for the second page. The VAD can still describe a file-backed range while the PTE is in transition. If the page remains resident on standby, the fault can make the translation valid again. Both a resident page and a page that needs a storage read can take you through `nt!MmAccessFault`. In a classic kernel ETW trace that captured hard faults, look for a `PageFault_HardFault` record whose `TThreadId` and `VirtualAddress` match the faulting thread and address at that time. Its `FileObject`, `ReadOffset`, and `ByteCount` identify the backing file object and the range read to satisfy the fault. [Hard-fault event fields](https://learn.microsoft.com/en-us/windows/win32/etw/pagefault-hardfault)

The [section object](topics/05-virtual-address-spaces-paging-and-memory-allocation/section-object.md) matters if another process maps the same file: its view has its own addresses and translations.[^nt-evidence-1][^nt-evidence-2]

## In this chapter

<a id="memory-manager"></a>

- [Memory manager](topics/05-virtual-address-spaces-paging-and-memory-allocation/memory-manager.md)

<a id="memory-management"></a>

- [Memory management](topics/05-virtual-address-spaces-paging-and-memory-allocation/memory-management.md)

<a id="system-commit-pressure"></a>

- [System commit pressure](topics/05-virtual-address-spaces-paging-and-memory-allocation/system-commit-pressure.md)

<a id="virtual-address-space"></a>

- [Virtual address space](topics/05-virtual-address-spaces-paging-and-memory-allocation/virtual-address-space.md)

<a id="user-space"></a>

- [User space](topics/05-virtual-address-spaces-paging-and-memory-allocation/user-space.md)

<a id="kernel-space"></a>

- [Kernel space](topics/05-virtual-address-spaces-paging-and-memory-allocation/kernel-space.md)

<a id="session-space"></a>

- [Session space](topics/05-virtual-address-spaces-paging-and-memory-allocation/session-space.md)

<a id="vad"></a>

- [VAD](topics/05-virtual-address-spaces-paging-and-memory-allocation/vad.md)

<a id="virtual-address-translation"></a>

- [Virtual address translation](topics/05-virtual-address-spaces-paging-and-memory-allocation/virtual-address-translation.md)

<a id="pte"></a>

- [PTE](topics/05-virtual-address-spaces-paging-and-memory-allocation/pte.md)

<a id="pte-space"></a>

- [PTE space](topics/05-virtual-address-spaces-paging-and-memory-allocation/pte-space.md)

<a id="pfn-database"></a>

- [PFN database](topics/05-virtual-address-spaces-paging-and-memory-allocation/pfn-database.md)

<a id="working-set"></a>

- [Working set](topics/05-virtual-address-spaces-paging-and-memory-allocation/working-set.md)

<a id="page-lists"></a>

- [Page lists](topics/05-virtual-address-spaces-paging-and-memory-allocation/page-lists.md)

<a id="standby-list"></a>

- [Standby list](topics/05-virtual-address-spaces-paging-and-memory-allocation/standby-list.md)

<a id="section-object"></a>

- [Section object](topics/05-virtual-address-spaces-paging-and-memory-allocation/section-object.md)

<a id="page-locked-memory"></a>

- [Page locked memory](topics/05-virtual-address-spaces-paging-and-memory-allocation/page-locked-memory.md)

<a id="mdl"></a>

- [MDL](topics/05-virtual-address-spaces-paging-and-memory-allocation/mdl.md)

<a id="mdl-address-mapping"></a>

- [MDL address mapping](topics/05-virtual-address-spaces-paging-and-memory-allocation/mdl-address-mapping.md)

<a id="kernel-pool"></a>

- [Kernel pool](topics/05-virtual-address-spaces-paging-and-memory-allocation/kernel-pool.md)

<a id="kernel-stack"></a>

- [Kernel stack](topics/05-virtual-address-spaces-paging-and-memory-allocation/kernel-stack.md)

<a id="stack-growth"></a>

- [Stack growth](topics/05-virtual-address-spaces-paging-and-memory-allocation/stack-growth.md)

<a id="heap"></a>

- [Heap](topics/05-virtual-address-spaces-paging-and-memory-allocation/heap.md)

[Field notes and listings](field-notes/05-virtual-address-spaces-paging-and-memory-allocation.md)

[^nt-evidence-1]: `ntoskrnl.26200.8737.c`, `nt!MmAccessFault` (line 103,284), `nt!MiResolveTransitionFault` (line 105,870), `nt!MiIssueHardFault` (line 316,561).

[^nt-evidence-2]: `ntoskrnl.26200.8737.c`, `nt!MmMapViewOfSection` (line 1,451,686), `nt!MmUnmapViewOfSection` (line 1,393,235). See also `ntoskrnl.exe.26300.10075.c`, `nt!MmUnmapViewOfSection` (lines 1,486,461–1,486,464).
