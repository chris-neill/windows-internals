# Segment-relative access to the TEB

[Field notes — Process and Thread Lifecycles, Images, and Notifications](../03-process-and-thread-lifecycles-images-and-notifications.md)

User-mode disassembly on x86 can obtain the TEB self-pointer through FS. Native x64 code uses GS. When looking at a WOW64 thread, identify which instruction set the saved registers belong to before interpreting a segment-relative load.

[Chapter discussion — TEB](../../topics/03-process-and-thread-lifecycles-images-and-notifications/teb.md)

**Build and component scope.** Kernel evidence covers process and thread objects, creation, notifications and rundown. Service controller state, application startup and the loader’s module lists also require user-mode evidence.
