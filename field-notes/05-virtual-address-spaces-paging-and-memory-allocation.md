# Field notes — Virtual Address Spaces, Paging, and Memory Allocation

[Read the chapter](../05-virtual-address-spaces-paging-and-memory-allocation.md)

**Build and component scope.** Kernel routines can establish fault handling, mapping and MDL behavior. The depicted x86 address splits, earlier PFN encodings and classic user-mode heap belong to their respective architectures or implementations.

## Field notes

<a id="kernel-space"></a>

- [Historical system virtual-address accounting](05-virtual-address-spaces-paging-and-memory-allocation/kernel-space.md)

<a id="working-set"></a>

- [Working-set structures in older symbols](05-virtual-address-spaces-paging-and-memory-allocation/working-set.md)

<a id="page-locked-memory"></a>

- [Identifying how pages were acquired](05-virtual-address-spaces-paging-and-memory-allocation/page-locked-memory.md)

<a id="mdl"></a>

- [A buffer beginning partway through a page](05-virtual-address-spaces-paging-and-memory-allocation/mdl.md)

<a id="kernel-pool"></a>

- [Pool tags and special pool](05-virtual-address-spaces-paging-and-memory-allocation/kernel-pool.md)

<a id="heap"></a>

- [Recognizing a full page-heap allocation](05-virtual-address-spaces-paging-and-memory-allocation/heap.md)
