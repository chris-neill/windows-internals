# Recognizing a full page-heap allocation

[Field notes — Virtual Address Spaces, Paging, and Memory Allocation](../05-virtual-address-spaces-paging-and-memory-allocation.md)

Full page heap can place an allocation at the end of accessible memory followed by an inaccessible page. In a user-mode overrun dump, compare the faulting address with the end of the allocation and check whether page heap was enabled for the image.

[Chapter discussion — Heap](../../topics/05-virtual-address-spaces-paging-and-memory-allocation/heap.md)

**Build and component scope.** Kernel routines can establish fault handling, mapping and MDL behavior. The depicted x86 address splits, earlier PFN encodings and classic user-mode heap belong to their respective architectures or implementations.
