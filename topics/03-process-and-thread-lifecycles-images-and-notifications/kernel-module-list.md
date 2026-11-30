# Kernel module list

[Chapter 03 — Process and Thread Lifecycles, Images, and Notifications](../../03-process-and-thread-lifecycles-images-and-notifications.md)

The [kernel](../01-windows-architecture-and-the-system-call-path/kernel-overview.md) tracks loaded modules through loader entries associated with PsLoadedModuleList. A driver object's [DriverSection](../05-virtual-address-spaces-paging-and-memory-allocation/section-object.md) can point into this bookkeeping. For a crash address, establish which image range contains the address and then apply that image's symbols. Loader records and driver objects describe different things: the loaded image can supply code for several device objects.[^sym-7]

Use the loaded kernel module's base and size to classify a kernel instruction address. A DRIVER_OBJECT identifies a driver instance and its callbacks, while a loader entry describes the image mapping. They answer different questions about the same address.

[Locating a driver’s loader entry](../../field-notes/03-process-and-thread-lifecycles-images-and-notifications/kernel-module-list.md)

[^sym-7]: Implementation entry point — `nt!MiInitializeLoadedModuleList`, line 2,042,909 in `ntoskrnl.26200.8737.c`.
