# Separating thread exit from last-thread cleanup

[Field notes — Process and Thread Lifecycles, Images, and Notifications](../03-process-and-thread-lifecycles-images-and-notifications.md)

In the historical exit path, individual threads run down their Win32 thread state and request cancellation of thread-associated IRPs. Last-thread work can also notify a job completion port, release the image section and tear down the address space. An exit notification timestamps one point in that path. Queued I/O can still have its own completion to follow.

[Chapter discussion — Process rundown](../../topics/03-process-and-thread-lifecycles-images-and-notifications/process-rundown.md)

**Build and component scope.** Kernel evidence covers process and thread objects, creation, notifications and rundown. Service controller state, application startup and the loader’s module lists also require user-mode evidence.
