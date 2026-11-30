# System and idle process landmarks

[Field notes — Process and Thread Lifecycles, Images, and Notifications](../03-process-and-thread-lifecycles-images-and-notifications.md)

`PsInitialSystemProcess` identifies the System process. `PsIdleProcess` identifies the idle process on builds exposing that symbol. Use the corresponding object pointers when comparing a list walk with a PID lookup.

[Chapter discussion — Process list](../../topics/03-process-and-thread-lifecycles-images-and-notifications/process-list.md)

**Build and component scope.** Kernel evidence covers process and thread objects, creation, notifications and rundown. Service controller state, application startup and the loader’s module lists also require user-mode evidence.
