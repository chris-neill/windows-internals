# A buffer beginning partway through a page

[Field notes — Virtual Address Spaces, Paging, and Memory Allocation](../05-virtual-address-spaces-paging-and-memory-allocation.md)

Read `ByteOffset` together with `ByteCount` before interpreting the PFN array. If a nonempty buffer starts near the end of a page, the array can describe two pages even when the transfer is shorter than one page.

[Chapter discussion — MDL](../../topics/05-virtual-address-spaces-paging-and-memory-allocation/mdl.md)

**Build and component scope.** Kernel routines can establish fault handling, mapping and MDL behavior. The depicted x86 address splits, earlier PFN encodings and classic user-mode heap belong to their respective architectures or implementations.
