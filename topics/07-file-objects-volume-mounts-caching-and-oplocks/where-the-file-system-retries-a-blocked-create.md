# Where the file system retries a blocked create

[Chapter 07 — File Objects, Volume Mounts, Caching, and Oplocks](../../07-file-objects-volume-mounts-caching-and-oplocks.md)

A read-handle (RH) oplock can make a competing create wait when the new open would otherwise cause a sharing violation. The cause of the break matters: losing a caching right and waiting for acknowledgment are separate decisions. The create rules vary with the grant, the oplock keys, the requested access and the create options. [Microsoft’s create break rules](https://learn.microsoft.com/en-us/windows-hardware/drivers/ifs/irp-mj-create2)

In Microsoft’s Fastfat sample, a handle-caching conflict can cause the oplock package to pend the original create IRP. Fastfat then leaves the current create path. When the package calls `FatOplockComplete` with `STATUS_SUCCESS`, the callback posts the saved IRP and context to the file system’s worker queue. On the error path it completes the request with the reported status. The worker dispatcher, `FatFspDispatch`, handles `IRP_MJ_CREATE` by calling `FatCommonCreate` again. Success at the callback thus means that create processing may resume. The retried create still has its own result. In a trace, two entries into the common create routine can belong to one original IRP and one user-mode open.[^fastfat-retry]

The retry re-enters the file-system driver (FSD) at its common create routine. The original create reached the FSD through the attached file-system stack. On retry, the FSD worker already has the request context and calls its own create code directly. An upper minifilter can therefore see one pre-create callback while the file system processes the same create twice. The worker can run after the original dispatch has returned pending, so the two calls need not be nested on one thread.[^fastfat-retry]

The diagram follows one create IRP through the successful oplock callback path in the Fastfat sample.[^fastfat-retry]

```mermaid
sequenceDiagram
    participant Stack as Filtered I/O stack
    participant Fat as Fastfat
    participant Opl as Oplock package
    participant Worker as Fastfat worker
    Note over Stack: Minifilter sees pre-create
    Stack->>Fat: Dispatch create IRP
    Fat->>Fat: FatCommonCreate (original IRP)
    Fat->>Opl: Check oplock for this create
    Opl-->>Fat: STATUS_PENDING
    Fat-->>Stack: Return pending
    Opl->>Fat: FatOplockComplete (STATUS_SUCCESS)
    Fat-)Worker: Post saved IRP and context
    Worker->>Worker: FatFspDispatch calls FatCommonCreate (same IRP)
```

On NTFS, I observed the blocked create reenter the file-system driver directly when it was retried. Filters above NTFS see the original create go down the stack. The internal retry does not give them a second create to dispatch. A published NTFS worker stack shows `Ntfs!NtfsFspDispatch` and `Ntfs!NtfsCommonCreate` on the same stack. Those frames tell you where NTFS processes the create on a worker. To tell whether an oplock sent it there, match the resumed IRP to the create that pended and the intervening break. [Historical NTFS worker stack](https://www.windowsbbs.com/threads/bsod-probably-caused-by-ntfs-sys.97416/)

A pathname query such as `GetFileAttributes` describes what the name resolved to when the query ran. It supplies no handle binding the later open to the same file. Metadata queries can use an optimized path, so a particular open/query/close syscall sequence requires capture evidence. If identity matters, query the attributes and file identity through the handle on which the subsequent work will operate. An oplock wait orders the blocked request relative to the break; it does not make two separate pathname operations atomic.

[Oplock grants and breaks](oplocks.md)

[The same open from the oplock holder and competing caller](../../field-notes/07-file-objects-volume-mounts-caching-and-oplocks/rh-oplock-two-opens.md)

[^fastfat-retry]: Microsoft Fastfat sample, revision `d49bb7d`: [create path](https://github.com/microsoft/Windows-driver-samples/blob/d49bb7d72f3651952b2b6e4ad28d14fe2247eb69/filesys/fastfat/create.c#L2931), [oplock completion callback](https://github.com/microsoft/Windows-driver-samples/blob/d49bb7d72f3651952b2b6e4ad28d14fe2247eb69/filesys/fastfat/workque.c#L34), and [worker create dispatch](https://github.com/microsoft/Windows-driver-samples/blob/d49bb7d72f3651952b2b6e4ad28d14fe2247eb69/filesys/fastfat/fspdisp.c#L154).
