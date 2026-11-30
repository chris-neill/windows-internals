# Heap

[Chapter 05 — Virtual Address Spaces, Paging, and Memory Allocation](../../05-virtual-address-spaces-paging-and-memory-allocation.md)

A user-mode heap obtains regions from the virtual memory system and divides them into smaller allocations. Most allocations can therefore complete within the [process](../03-process-and-thread-lifecycles-images-and-notifications/process.md). When a heap needs to grow or commit more storage, it calls into the memory-management layer. Fragmentation, heap metadata, and unused committed space explain why the total heap footprint can exceed the sum of live application blocks.

![Classic NT heap allocation layers](../../img/nt-heap.svg)

![Heap allocation paths](../../img/heap.svg)

The low-fragmentation front end of the classic NT heap groups small requests into size classes. It serves a class from subsegments divided into equal-size blocks. A freed block can satisfy another request in the same class even when differently sized objects nearby remain live. Rounding consumes some space inside each allocation but reduces the small unusable gaps that mixed sizes can leave behind. Local allocation state also reduces contention among processors. For a heap trace, the requested byte count, the bucket size and the underlying committed size answer different questions.[^source-3]

Identify the owning heap and block state before interpreting the requested size. A heap block belongs to a larger underlying virtual allocation. Looking up its address with a VA query alone can identify that allocation while missing the individual block boundary.

David Probert’s *User-mode Heap Manager* includes a debugger session labeled “Default NT Heap Side.” In that session, `!heap -s 003b0000` reports 7,424 KiB reserved, 5,720 KiB committed and 43 KiB free. The first two fields describe the heap’s virtual storage. The third is the free space reported by the heap walk. Subtracting committed from reserved gives 1,704 KiB of uncommitted reservation in that snapshot. The 43 KiB answers a different question about space already managed by the allocator.[^source-3]

- [ ] **TODO** Add a cited per-block debugger reading for a classic heap. Identify the owning heap, whether the selected block is busy or free, and which displayed size the debugger reports. Keep the heap-wide summary above as a separate observation.

[Recognizing a full page-heap allocation](../../field-notes/05-virtual-address-spaces-paging-and-memory-allocation/heap.md)

[^source-3]: David Probert, *User-mode Heap Manager*, “LFH Design” through “Processor Locality”.
