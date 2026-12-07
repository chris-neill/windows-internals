# User space

[Chapter 05 — Virtual Address Spaces, Paging, and Memory Allocation](../../05-virtual-address-spaces-paging-and-memory-allocation.md)

User allocations are tracked as address ranges, with per-page translation state established as needed. An application can reserve a region, commit part of it, and touch only a subset. Inspection of the VAD shows the allocation's extent, while the working set identifies which pageable pages are currently resident for that [process](../03-process-and-thread-lifecycles-images-and-notifications/process.md).[^sym-4]

![User-mode paths to the Memory Manager](../../img/user-memory-api.svg)

Identify the process context before reading a user address. Two processes can both map the same numeric address to unrelated pages. A kernel dump may omit pageable user data even when the address is valid for the process.

[^sym-4]: Implementation entry point — `nt!MmGetMaximumUserAddress`, line 508,178 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!MmGetMaximumUserAddress` (lines 524,889–524,892).
