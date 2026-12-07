# Working set

[Chapter 05 — Virtual Address Spaces, Paging, and Memory Allocation](../../05-virtual-address-spaces-paging-and-memory-allocation.md)

A [process](../03-process-and-thread-lifecycles-images-and-notifications/process.md) working set contains pageable pages currently resident on its behalf. Demand faults add pages as the process touches code and data. Trimming removes pages from the working set, but clean pages can remain in RAM on standby. This explains why a process can fault repeatedly during a workload without generating a disk read for each fault.[^sym-11]

Examine the process working set and PTE for the page in question. If a page leaves that working set, another process or the standby list can still retain the physical contents. A smaller working set does not by itself imply disk I/O.

[Working-set structures in older symbols](../../field-notes/05-virtual-address-spaces-paging-and-memory-allocation/working-set.md)

[^sym-11]: Implementation entry point — `nt!MiTrimWorkingSet`, line 370,851 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!MiTrimWorkingSet` (lines 351,823–351,959).
