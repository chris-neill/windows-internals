# I/O rings

[Chapter 06 — Device Stacks and the Life of an I/O Request](../../06-device-stacks-and-the-life-of-an-io-request.md)

Suppose an application needs to read two ranges of a file. With an I/O ring, it can describe both reads in a submission queue and submit them together. The batch saves a separate submission call for each read. Each read still has its own file offset, destination buffer, completion status and byte count.

### From a submission entry to a file read

`CreateIoRing` establishes a ring with a submission queue and a completion queue. Yarden Shafir’s analysis of the native implementation follows `nt!NtCreateIoRing` through creation of an `IoRing` kernel object and the section that backs the shared queues. The application produces submission queue entries (SQEs). The kernel consumes them and publishes completion queue entries (CQEs) for the application to retrieve.[^initial]

For the two reads, the application calls `BuildIoRingReadFile` twice, assigning a distinct `UserData` value to each outstanding read. At this point it has built two entries. `SubmitIoRing` makes the queued work available for processing. In the Windows 11 x64 build 26200.8737 decompilation, `nt!NtSubmitIoRing` references the ring handle against `IoRingObjectType` and calls `nt!IopProcessIoRingEntry` as it processes the batch. A stack stopped in that dispatcher places the thread on the submission path. To determine how either read finished, follow its completion.[^build]

**Pseudocode** · `nt!NtSubmitIoRing`, `ntoskrnl.26200.8737.c`, lines 632,115–632,132

```text
head = submission_queue.head
while head != tail_captured_for_this_batch:
    slot = head & ring_mask
    entry = copy_64_bytes(submission_queue.entries[slot])
    head = head + 1
    submission_queue.head = head
    IopProcessIoRingEntry(ring, entry, batch_state)
```

An SQE can refer directly to a file handle and buffer, or use resources registered with that ring. A registered-buffer reference identifies a slot and an offset within the registered range. The ring keeps the registration state across submissions. In gengstah’s architecture overview, `IORING_OBJECT` represents the ring and `IOP_MC_BUFFER_ENTRY` describes an individual registered buffer. In a dump, use symbols for the captured build to interpret the registration. Distinguish the offset within the **destination buffer** from the read’s **file offset**, which selects the bytes to fetch.[^architecture]

### Reading the result

| Observation | What it tells you |
| --- | --- |
| `SubmitIoRing` returns and reports how many entries it submitted | How much of the batch was submitted. Processing an individual entry can still produce an error completion. |
| `PopIoRingCompletion` returns `S_OK` | One CQE was retrieved. Match its `UserData` to the read, then inspect `ResultCode`. For a successful read, `Information` gives the bytes transferred. |
| `PopIoRingCompletion` returns `S_FALSE` | The completion queue was empty at that instant. A previously submitted read may still be outstanding. |

On the IRP-backed path in build 26200.8737, `nt!IopIoRingCompleteIrp` passes the IRP’s I/O status block to `nt!IopCompleteIoRingEntry`. That is a useful point in a kernel stack for relating [IRP completion](irp-completion.md) to publication of the ring result. The application can retrieve the CQE later.[^build] [Submission](https://learn.microsoft.com/en-us/windows/win32/api/ioringapi/nf-ioringapi-submitioring) · [CQE fields](https://learn.microsoft.com/en-us/windows/win32/api/ioringapi/ns-ioringapi-ioring_cqe) · [Retrieving a CQE](https://learn.microsoft.com/en-us/windows/win32/api/ioringapi/nf-ioringapi-popioringcompletion)

```mermaid
sequenceDiagram
    participant A as Application
    participant S as Submission queue
    participant K as Kernel
    participant C as Completion queue
    A->>S: Build read with UserData A
    A->>S: Build read with UserData B
    A->>K: Submit both entries
    loop For each submitted entry
        K->>S: Consume next SQE
        K->>K: Dispatch the read
    end
    Note over K,C: Each read produces its own completion
    loop As completions become available
        K->>C: Publish CQE with that read's UserData
        A->>C: Pop an available CQE
        C-->>A: UserData A or B, ResultCode, Information
    end
```

The two loops show the work done for this batch. Submission, completion, and retrieval can overlap. Match each CQE to its read by `UserData`, regardless of which finishes first. On build 26200.8737, `NtSubmitIoRing` consumes the SQEs and the IRP completion path reaches `IopCompleteIoRingEntry` through `IopIoRingCompleteIrp`.[^build]

### What changed after the preview

Shafir’s 2021 article describes a preview whose file-data operation was read. Her 2022 follow-up documents write and flush operations, operation-specific SQE arguments, and an optional user completion event. For a particular ring, `IsIoRingOpSupported` checks whether it accepts the requested opcode.[^changes] [Checking an opcode](https://learn.microsoft.com/en-us/windows/win32/api/ioringapi/nf-ioringapi-isioringopsupported)

The documented notification rule matters when both reads finish close together. With an event registered by `SetIoRingCompletionEvent`, the first CQE added to an empty queue signals the event. If the second CQE arrives while the first is still queued, one wakeup can cover both reads. Drain the queue until `PopIoRingCompletion` returns `S_FALSE` before waiting again. [Completion event semantics](https://learn.microsoft.com/en-us/windows/win32/api/ioringapi/nf-ioringapi-setioringcompletionevent)

[^initial]: Yarden Shafir, [I/O Rings – When One I/O Operation is Not Enough](https://windows-internals.com/i-o-rings-when-one-i-o-operation-is-not-enough/), May 2021.

[^changes]: Yarden Shafir, [One Year to I/O Ring: What Changed?](https://windows-internals.com/one-year-to-i-o-ring-what-changed/), April 2022.

[^architecture]: gengstah, [Windows I/O Ring, architecture overview](https://gengstah.github.io/wiki/kernel/ioring/#architecture-overview).

[^build]: `ntoskrnl.26200.8737.c`, `nt!NtCreateIoRing` (line 1,084,551), `nt!NtSubmitIoRing` (line 632,018), and `nt!IopIoRingCompleteIrp` (line 400,747). See also `ntoskrnl.exe.26300.10075.c`, `nt!NtSubmitIoRing` (lines 648,325–648,458).
