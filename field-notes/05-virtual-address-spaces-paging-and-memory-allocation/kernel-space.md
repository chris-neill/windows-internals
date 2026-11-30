# Historical system virtual-address accounting

[Field notes — Virtual Address Spaces, Paging, and Memory Allocation](../05-virtual-address-spaces-paging-and-memory-allocation.md)

In the older layout, `MiSystemVaType` classified regions of system virtual space at page-directory granularity. The granularity depended on the paging mode. This is useful when interpreting older dumps that identify system PTE, system cache and special pool ranges this way.

[Chapter discussion — Kernel space](../../topics/05-virtual-address-spaces-paging-and-memory-allocation/kernel-space.md)

**Build and component scope.** Kernel routines can establish fault handling, mapping and MDL behavior. The depicted x86 address splits, earlier PFN encodings and classic user-mode heap belong to their respective architectures or implementations.
