# Pool tags and special pool

[Field notes — Virtual Address Spaces, Paging, and Memory Allocation](../05-virtual-address-spaces-paging-and-memory-allocation.md)

In a pool allocation, the tag can narrow the allocating code path. A special-pool allocation can place a guard page next to the allocation. For an overrun stop, compare the fault address with the end of the requested allocation.

[Chapter discussion — Kernel pool](../../topics/05-virtual-address-spaces-paging-and-memory-allocation/kernel-pool.md)

**Build and component scope.** Kernel routines can establish fault handling, mapping and MDL behavior. The depicted x86 address splits, earlier PFN encodings and classic user-mode heap belong to their respective architectures or implementations.
