# PTE

[Chapter 05 — Virtual Address Spaces, Paging, and Memory Allocation](../../05-virtual-address-spaces-paging-and-memory-allocation.md)

A valid leaf entry identifies the physical frame and the permissions the processor enforces for that mapping.[^sym-8]

Selected fields of a present x64 leaf PTE mapping a 4 KiB page:

| Bit or field | Hardware interpretation |
| --- | --- |
| 63 | Execute-disable when enabled. |
| Physical-address bits starting at 12 | Page-frame address. The upper bound depends on the supported physical-address width. |
| 8, 7, 6 | Global, page attribute table (PAT), dirty. |
| 5, 4, 3 | Accessed, cache-disable, write-through. |
| 2, 1, 0 | User/supervisor, read/write, present. |

A clear hardware-valid bit tells the processor to fault. Windows can use the remaining fields to record what the fault handler should do next. A transition entry can identify a physical page whose contents are still available. A prototype reference directs the handler to shared mapping state, and a paging-file entry can identify backing storage. Consequently, two faults at the same virtual address on successive runs can take very different paths to a valid mapping. The old x86 bit diagrams illustrate the alternatives, with the encoding specific to that paging mode.[^source-2]

[^sym-8]: Implementation entry point — `nt!MiResolveTransitionFault`, line 105,870 in `ntoskrnl.26200.8737.c`.

[^source-2]: David Probert, *Advanced Virtual Memory*, “Valid x86 Hardware PTEs” and “x86 Invalid PTEs”.
