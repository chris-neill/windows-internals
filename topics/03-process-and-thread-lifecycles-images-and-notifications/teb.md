# TEB

[Chapter 03 — Process and Thread Lifecycles, Images, and Notifications](../../03-process-and-thread-lifecycles-images-and-notifications.md)

The [thread](thread.md) environment block provides user-mode runtime state for one thread, including stack bounds, thread-local storage, and a link to the PEB. Architecture-specific segment-relative access makes common fields inexpensive to reach. In WinDbg, select the thread before using `!teb`; a switch of threads within the same process changes the TEB while leaving the process environment shared.[^sym-5]

Compare the saved user stack pointer with the bounds in that thread's TEB. For WOW64, establish the machine context before interpreting pointer-sized fields.

[Segment-relative access to the TEB](../../field-notes/03-process-and-thread-lifecycles-images-and-notifications/teb.md)

In a Windows ARM64 user-mode register context, `x18` supplies the current TEB address. Selecting a kernel-mode context changes how Windows uses that register. [Interpreting x18 in the selected context](../01-windows-architecture-and-the-system-call-path/kpcr.md)

[^sym-5]: Retrieving the thread environment block — `nt!PsGetThreadTeb`, line 529,515 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!PsGetThreadTeb` (lines 548,629–548,632).

### Reading the native status after Win32 translation

On build 26300.10075, `ntdll!RtlNtStatusToDosError` saves its input in the current thread’s `LastStatusValue` before returning a Win32 error code. The pending-I/O branch shows both values directly.[^status]

```text
teb = current thread's TEB
if teb exists:
    teb.LastStatusValue = incoming status
if incoming status equals STATUS_PENDING:
    return ERROR_IO_PENDING
```

Here the native value is 259 and the returned value is 997. In WinDbg, select the calling thread and inspect `LastStatusValue` with `!teb` immediately after the conversion. A later call on that thread can overwrite the field. To associate a saved status with a specific API failure, establish that the failing path used this helper and check the value before another conversion. The translated return value and the TEB’s `LastErrorValue` are separate observations.[^status]

[^status]: `ntdll.dll.26300.10075.c`, `RtlNtStatusToDosError`, lines 131,615–131,639.
