# Process creation

[Chapter 03 — Process and Thread Lifecycles, Images, and Notifications](../../03-process-and-thread-lifecycles-images-and-notifications.md)

For a conventional Win32 launch, [user](../01-windows-architecture-and-the-system-call-path/user-vs-kernel.md)-mode code prepares the [image](image-file-format.md) name, command line, environment, and creation attributes before calling NtCreateUserProcess. Kernel services open the image, establish an image section and [address space](../05-virtual-address-spaces-paging-and-memory-allocation/virtual-address-space.md), and create the [process](process.md) and initial [thread](thread.md) [objects](../02-the-object-manager-namespaces-and-handles/object-manager.md). Win32 subsystem bookkeeping and loader initialization complete different parts of startup. A process-create notification, an image mapping, and arrival at the application's entry point are three distinct observations.

`NtCreateUserProcess` captures creation information, assembles a process-creation context and can open the image through the I/O Manager. A file-open frame beneath this service can therefore belong to process creation itself. First execution of the application entry point occurs later. For a service, arrival at `ServiceMain` is a further user-mode milestone recorded by different components.[^nt-evidence-1]

![From a creation request to application entry](../../img/creating-process.svg)

Correlate process creation, the initial thread, image loads and first application execution separately. An EPROCESS and a mapped executable can exist before loader initialization finishes or the application entry point runs.

[^nt-evidence-1]: `ntoskrnl.26200.8737.c`, `nt!NtCreateUserProcess` (line 1,866,944).
