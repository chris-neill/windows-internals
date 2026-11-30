# Kernel pool

[Chapter 05 — Virtual Address Spaces, Paging, and Memory Allocation](../../05-virtual-address-spaces-paging-and-memory-allocation.md)

Drivers allocate pool for objects whose lifetimes extend beyond a single stack frame. Paged pool is appropriate only where faults can be serviced. An object accessed by a DPC or while holding a spin [lock](../04-interrupts-deferred-execution-and-synchronization/synchronization.md) requires resident storage, including any separately allocated fields reached on that path. A pool tag ties allocations back to their owner during leak analysis.[^sym-16]

Drivers targeting Windows 10, version 2004 and later can allocate tagged pool with ExAllocatePool2. Its default zero initialization changes what a caller may assume about freshly allocated bytes. At DISPATCH_LEVEL the allocation must be nonpaged. [ExAllocatePool2](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/nf-wdm-exallocatepool2)

For a candidate allocation, inspect pool type, block state, size and tag. A tag can narrow the likely allocating component. Repeated allocation and free events or recorded stacks are needed to identify a leaking call site reliably.

[Pool tags and special pool](../../field-notes/05-virtual-address-spaces-paging-and-memory-allocation/kernel-pool.md)

[^sym-16]: Implementation entry point — `nt!ExAllocatePool2`, line 1,921,507 in `ntoskrnl.26200.8737.c`.
