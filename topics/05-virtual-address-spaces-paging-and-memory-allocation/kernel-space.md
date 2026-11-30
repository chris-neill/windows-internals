# Kernel space

[Chapter 05 — Virtual Address Spaces, Paging, and Memory Allocation](../../05-virtual-address-spaces-paging-and-memory-allocation.md)

Kernel virtual space contains executable images, pools, system mappings, and other memory used by kernel components. A system-space mapping allows kernel code in different process contexts to reach the same buffer. Session mappings and changes in page-table isolation complicate any assumption that every high address has identical mappings in every execution context.

Classify the virtual address before interpreting its contents as pool, an image, a stack or a system mapping. An address within a loaded image range has a different lifetime from a pool allocation at a nearby virtual address.

[Historical system virtual-address accounting](../../field-notes/05-virtual-address-spaces-paging-and-memory-allocation/kernel-space.md)
