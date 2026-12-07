# IRP processing

[Chapter 06 — Device Stacks and the Life of an I/O Request](../../06-device-stacks-and-the-life-of-an-io-request.md)

A dispatch routine can [complete](irp-completion.md) an [IRP](irp.md) locally, [forward](irp-dispatch.md) it, or retain it for asynchronous work. Local completion sets the status and information fields before starting completion. A driver that queues the request follows the pending protocol and arranges exactly one eventual completion path, including cancellation where applicable.[^sym-10]

Track one IRP through dispatch, forwarding, pending and completion. Preserve object identity over the interval of interest. A freed IRP address can later be reused for a different request.

A file-system read can generate more I/O on the same thread. In *Windows NT File System Internals*, Rajeev Nagar follows a cached read that faults on a page. The file system appears on the stack again when it services the resulting paging I/O. The top-level IRP value helps the file system recognize the surrounding operation. In build 26200.8737, `nt!IoGetTopLevelIrp` reads state from the current thread. The documented values include an IRP pointer and reserved markers for system components. Decode the value before treating it as a request address. To relate the nested read to the outer operation, compare the two stack paths, file objects and byte ranges. Thread identity alone leaves both requests plausible.[^nagar-nested]

When a worker services a queued IRP, `IoGetRequestorProcess` derives attribution from the request rather than from the running worker. The implementation has a path for request-carried process information. On the thread-based path, a missing IRP thread yields NULL. With a thread present, APC environment 0 selects its owning process and 1 selects its APC-state process. Other values on this path yield NULL. In a completion trace, record the worker identity separately and allow the requestor to remain unknown. [IoGetRequestorProcess](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ntifs/nf-ntifs-iogetrequestorprocess)[^kernel-build-2]

[^sym-10]: Implementation entry point — `nt!IofCallDriver`, line 120,761 in `ntoskrnl.26200.8737.c`.

[^nagar-nested]: Rajeev Nagar, *Windows NT File System Internals*, chapter 10, “I/O Revisited: Who Called?” and “Top-Level Component for an IRP.” Windows 11 x64 export, `nt!IoGetTopLevelIrp`, line 477,424 in `ntoskrnl.26200.8737.c`. [Documented top-level values](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ntifs/nf-ntifs-iogettoplevelirp) See also `ntoskrnl.exe.26300.10075.c`, `nt!IoGetTopLevelIrp` (lines 492,923–492,926).

[^kernel-build-2]: Windows 11 x64 decompilation, `ntoskrnl.26200.8737.c`, `nt!IoGetRequestorProcess` (line 422,363). See also `ntoskrnl.exe.26300.10075.c`, `nt!IoGetRequestorProcess` (lines 368,196–368,213).
