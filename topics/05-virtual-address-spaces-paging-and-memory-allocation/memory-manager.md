# Memory manager

[Chapter 05 — Virtual Address Spaces, Paging, and Memory Allocation](../../05-virtual-address-spaces-paging-and-memory-allocation.md)

The Memory Manager connects four views of memory: reserved address ranges, committed backing, virtual-to-physical translations, and resident physical pages. A successful reservation establishes a range. Commitment accounts for backing, while access can bring a page into the working set later. These distinctions explain how a large address reservation can have little immediate effect on resident memory.[^sym-1]

![Copy-on-write before the first write](../../img/cow-1.svg)

![Copy-on-write after process B writes](../../img/cow-2.svg)

For one virtual address, establish the owning address space, its range description and its translation state. A VAD can describe committed memory whose PTE is currently invalid in hardware. Commitment, residency and backing describe different properties.

[^sym-1]: Implementation entry point — `nt!MmAccessFault`, line 103,284 in `ntoskrnl.26200.8737.c`.
