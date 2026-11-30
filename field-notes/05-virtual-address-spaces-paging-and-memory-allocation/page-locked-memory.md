# Identifying how pages were acquired

[Field notes — Virtual Address Spaces, Paging, and Memory Allocation](../05-virtual-address-spaces-paging-and-memory-allocation.md)

`MmAllocateContiguousMemorySpecifyCache` requests contiguous physical memory. `MmAllocatePagesForMdlEx` allocates pages described by an MDL. `MmProbeAndLockPages` instead locks pages underlying an existing buffer. Look at the acquisition path when identifying which cleanup routine owns the pages.

[Chapter discussion — Page locked memory](../../topics/05-virtual-address-spaces-paging-and-memory-allocation/page-locked-memory.md)

**Build and component scope.** Kernel routines can establish fault handling, mapping and MDL behavior. The depicted x86 address splits, earlier PFN encodings and classic user-mode heap belong to their respective architectures or implementations.
