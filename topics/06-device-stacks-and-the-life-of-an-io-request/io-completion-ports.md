# I/O completion ports

[Chapter 06 — Device Stacks and the Life of an I/O Request](../../06-device-stacks-and-the-life-of-an-io-request.md)

Suppose a server issues an overlapped read on a handle associated with an I/O completion port. On a path that posts a completion packet, three events matter: the drivers finish the IRP, the packet becomes available on the port, and a worker dequeues it and processes the result. A driver completion routine runs during the IRP unwind. The application worker receives the transferred byte count, completion key and original `OVERLAPPED` pointer through the port. The application chooses the key when it associates the handle with the port and can use the pointer to distinguish outstanding operations on that handle. [I/O completion ports](https://learn.microsoft.com/en-us/windows/win32/fileio/i-o-completion-ports) · [Completion packet fields](https://learn.microsoft.com/en-us/windows/win32/api/ioapiset/nf-ioapiset-getqueuedcompletionstatus)

The issuing thread can already be doing other work when a worker receives the packet. The port queues packets in arrival order, while multiple workers can finish processing them in a different order. Its concurrency setting limits how many associated threads can run concurrently. To locate a delay, correlate the read with its packet and compare completion, dequeue and handler timestamps where available. A late handler timestamp alone leaves both device time and queueing time unresolved. In build 26200.8737, `nt!NtRemoveIoCompletion` references the port object and calls `nt!IoRemoveIoCompletion` on the dequeue path.[^port-dequeue]

For a caller using an [I/O ring](io-rings.md), the result is retrieved from the ring’s completion queue with the user data supplied for that operation.

[^port-dequeue]: Windows 11 x64 build 26200.8737, `nt!NtRemoveIoCompletion` (line 1,576,333), `nt!IoRemoveIoCompletion` (line 217,546) in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!NtRemoveIoCompletion` (lines 1,639,767–1,639,837).
