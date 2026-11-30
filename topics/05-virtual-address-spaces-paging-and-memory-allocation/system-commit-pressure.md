# System commit pressure

[Chapter 05 — Virtual Address Spaces, Paging, and Memory Allocation](../../05-virtual-address-spaces-paging-and-memory-allocation.md)

A process can have room for a new virtual address range yet fail to commit private memory for it. Reserving addresses sets aside part of that process’s address space. Committing private pages also asks Windows to account for backing that may be needed when the process writes to them. The charge can precede the first access. A process with a modest working set can therefore encounter a system-wide commitment shortage.

| Observation | Question it answers |
| --- | --- |
| System `Committed Bytes` and `Commit Limit` | How much commitment is outstanding across the system, and how much can Windows currently support? |
| Process private commit | How much private commitment is attributed to this process? |
| Process working set | Which pages are resident in this process’s working set at the time of inspection? It can include shared pages. |

For a failed allocation, identify the requested size, whether the operation requested commitment, and the returned status. Compare system charge and limit near the failure. Page-file growth can raise the limit, so a later snapshot can show more headroom. In the supplied build, `nt!MiChargeCommit` includes paths that request page-file extension. A frame in that routine identifies the accounting path. Attributing a particular failure to exhausted commit also requires the allocation result and contemporaneous system state. [System commitment and page files](https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/introduction-to-the-page-file) · [Memory performance counters](https://learn.microsoft.com/en-us/windows/win32/memory/memory-performance-information)[^commit-accounting]

[^commit-accounting]: Windows 11 x64 build 26200.8737, `nt!MiChargeCommit` (line 300,755) in `ntoskrnl.26200.8737.c`.
