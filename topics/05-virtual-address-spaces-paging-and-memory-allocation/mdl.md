# MDL

[Chapter 05 — Virtual Address Spaces, Paging, and Memory Allocation](../../05-virtual-address-spaces-paging-and-memory-allocation.md)

An MDL describes a byte range. Allocating the descriptor reserves space for its page-frame array. Locking a pageable buffer or building the MDL for nonpaged memory populates the array.

The first byte is at `StartVa + ByteOffset`. Use `ByteCount` for the length. A buffer starting near the end of a page can span two physical frames even when its byte count is smaller than one page.

To calculate an MDL size, choose a 32-byte buffer starting 16 bytes before a 4 KiB page boundary. It spans two pages. The x64 `MmSizeOfMdl` on Windows 11 build 26200.8737 computes 48 bytes of fixed descriptor storage plus eight bytes per page, or 64 bytes in this case. The same buffer beginning at a page boundary needs one page entry and a 56-byte descriptor. `IoAllocateMdl` can satisfy small requests from a larger fixed-size allocation. The allocated block size, the required descriptor size, and the 32 bytes of described data are three separate quantities. [MmSizeOfMdl](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/nf-wdm-mmsizeofmdl)[^kernel-build-1]

[A buffer beginning partway through a page](../../field-notes/05-virtual-address-spaces-paging-and-memory-allocation/mdl.md)

[^kernel-build-1]: Windows 11 x64 decompilation, `ntoskrnl.26200.8737.c`, `nt!MmSizeOfMdl` (line 530,925), `nt!IoAllocateMdl` (line 122,607). See also `ntoskrnl.exe.26300.10075.c`, `nt!MmSizeOfMdl` (lines 550,107–550,110).
