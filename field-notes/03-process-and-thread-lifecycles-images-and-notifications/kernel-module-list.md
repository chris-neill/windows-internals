# Locating a driver’s loader entry

[Field notes — Process and Thread Lifecycles, Images, and Notifications](../03-process-and-thread-lifecycles-images-and-notifications.md)

On layouts that use `KLDR_DATA_TABLE_ENTRY`, compare the entry reached through `DriverObject->DriverSection` with the entries linked from `PsLoadedModuleList`. `PsLoadedModuleResource` is a synchronization landmark when inspecting module insertion or removal.

[Chapter discussion — Kernel module list](../../topics/03-process-and-thread-lifecycles-images-and-notifications/kernel-module-list.md)

**Build and component scope.** Kernel evidence covers process and thread objects, creation, notifications and rundown. Service controller state, application startup and the loader’s module lists also require user-mode evidence.
