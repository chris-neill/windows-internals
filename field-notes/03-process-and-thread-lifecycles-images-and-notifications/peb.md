# Inspecting user-mode state

[Field notes — Process and Thread Lifecycles, Images, and Notifications](../03-process-and-thread-lifecycles-images-and-notifications.md)

Use `!peb` in the target process context for loader data, image base and process parameters. For thread-local information use `!teb` on the thread of interest. A WOW64 process has more than one machine context, so check the pointer width before following either structure.

[Chapter discussion — PEB](../../topics/03-process-and-thread-lifecycles-images-and-notifications/peb.md)

**Build and component scope.** Kernel evidence covers process and thread objects, creation, notifications and rundown. Service controller state, application startup and the loader’s module lists also require user-mode evidence.
