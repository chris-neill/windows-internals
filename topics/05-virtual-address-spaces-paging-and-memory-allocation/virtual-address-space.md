# Virtual address space

[Chapter 05 — Virtual Address Spaces, Paging, and Memory Allocation](../../05-virtual-address-spaces-paging-and-memory-allocation.md)

A [process](../03-process-and-thread-lifecycles-images-and-notifications/process.md) sees addresses within its own virtual address space. The same [user](user-space.md) address can resolve to unrelated frames after a process switch, while views in different processes can deliberately share a frame. The following layouts show example user and [kernel](kernel-space.md) layouts. Their boundaries depend on the architecture, Windows build, and configuration.[^sym-3]

| Historical 32-bit Windows layout | User virtual addresses | System virtual addresses |
| --- | --- | --- |
| Default 2 GiB split | `0x00000000–0x7FFFFFFF` | `0x80000000–0xFFFFFFFF` |
| 3 GiB user configuration | `0x00000000–0xBFFFFFFF` | `0xC0000000–0xFFFFFFFF` |

| Region | Examples or interpretation |
| --- | --- |
| High canonical addresses | Kernel images, pool, system mappings |
| Architecture-dependent gap | Noncanonical addresses in four-level x64 mode |
| Low canonical addresses | Process images, mapped views, heaps, stacks |
| Exact usable limits | Depend on architecture, configuration, and Windows build |

The Windows 10 Fall Update's SGX support illustrates a specialized kind of user address range. The process first creates an enclave range, loads pages into it and initializes the enclave before executing enclave code. The initial contents and page attributes contribute to the enclave measurement. An address can belong to the host process's virtual map while hardware imposes additional restrictions on access to the page. This historical SGX implementation uses a different isolation mechanism from the VTL-based trustlets in chapter 12.[^source-4]

[^sym-3]: Implementation entry point — `nt!NtQueryVirtualMemory`, line 1,570,918 in `ntoskrnl.26200.8737.c`.

[^source-4]: Alex Ionescu, *Intel SGX Enclave Support in Windows 10 Fall Update (Threshold 2)*, “Creating an Enclave” through “Enclave Lifetime Management”.
