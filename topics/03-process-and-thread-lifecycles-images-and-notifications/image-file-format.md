# Image file format

[Chapter 03 — Process and Thread Lifecycles, Images, and Notifications](../../03-process-and-thread-lifecycles-images-and-notifications.md)

A PE file begins with a DOS header whose e_lfanew field leads to the NT headers. The file header identifies the machine and section count. The optional header describes the image layout, entry point, and data directories. Section headers relate file offsets to virtual addresses. A relative virtual address therefore needs the section layout when translating it to a position in the file.[^sym-6]

For a mapped image, an RVA is relative to the actual load base. For bytes backed by a section in the file, subtract the section's VirtualAddress from the RVA and add PointerToRawData. Check the displacement against SizeOfRawData: a zero-filled virtual tail has no corresponding bytes on disk. The Certificate Table is a separate case. Its directory entry gives a file offset, and the loader does not map the certificate data into the image. [PE format](https://learn.microsoft.com/en-us/windows/win32/debug/pe-format)

![RVA 0x2180 maps to file offset 0x780. RVA 0x2600 is in the zero-filled tail and has no file byte.](../../img/pe-address-example.svg)

[PE format](https://learn.microsoft.com/en-us/windows/win32/debug/pe-format)

[PE headers in a raw file](../../field-notes/03-process-and-thread-lifecycles-images-and-notifications/image-file-format.md)

[^sym-6]: Implementation entry point — `nt!RtlImageNtHeaderEx`, line 479,887 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!RtlImageNtHeaderEx` (lines 493,901–493,941).
