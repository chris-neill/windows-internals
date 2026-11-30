# Thread callback

[Chapter 03 — Process and Thread Lifecycles, Images, and Notifications](../../03-process-and-thread-lifecycles-images-and-notifications.md)

`PsSetCreateThreadNotifyRoutine` registers a [callback](notification-callback.md) for [thread](thread.md) creation and deletion. On creation (`Create == TRUE`), the callback runs on the thread that created the new thread. Its `ThreadId` argument identifies the new thread, and `ProcessId` identifies the process that owns it. To reconstruct who created whom, record the executing thread’s ID alongside those two arguments.[^sym-15]

[Microsoft Learn — Thread notification arguments and execution context](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ntddk/nc-ntddk-pcreate_thread_notify_routine)

[^sym-15]: Implementation entry point — `nt!PsSetCreateThreadNotifyRoutine`, line 1,164,358 in `ntoskrnl.26200.8737.c`.
