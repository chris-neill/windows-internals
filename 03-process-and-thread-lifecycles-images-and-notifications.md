# Process and Thread Lifecycles, Images, and Notifications

[Contents](README.md)

A process supplies an address space, a handle table, and a primary token. Its threads supply the schedulable execution contexts. Separating those responsibilities explains how an image can already be mapped and a process object visible while the application's entry point has yet to run.

<a id="looking-at-a-process-from-either-side"></a>

### When did the program begin executing?

In a classic kernel ETW trace, look for `Image/Load` (event type 10). Its payload gives the executable’s path (`FileName`), the target PID (`ProcessId`) and the mapped address (`ImageBase`). The time of the load comes from `EVENT_HEADER.TimeStamp`. Match that PID and time to the corresponding `Process/Start` record and, if captured, `Process/End`. Windows can reuse a PID after a process exits.[^etw-image] An [image notification](topics/03-process-and-thread-lifecycles-images-and-notifications/image-callback.md) and an image-load event can describe that same mapping. A later dump may show the module in the loader’s list and an `ETHREAD` belonging to the process. At a breakpoint on the executable’s entry point, record the ID of the thread that hit it. To establish that the initial thread reached the entry point, match that ID to the initial thread identified at process creation.[^nt-evidence-1][^nt-evidence-2][^nt-evidence-3]

[Service startup](topics/03-process-and-thread-lifecycles-images-and-notifications/service-startup.md) has its own timeline. The service control dispatcher starts a new thread to run the selected service’s `ServiceMain`. In a shared host, the process may have been running long before that service received its start request. [ServiceMain and the dispatcher](https://learn.microsoft.com/en-us/windows/win32/services/service-servicemain-function)

## In this chapter

<a id="process-manager"></a>

- [Process manager](topics/03-process-and-thread-lifecycles-images-and-notifications/process-manager.md)

<a id="process"></a>

- [Process](topics/03-process-and-thread-lifecycles-images-and-notifications/process.md)

<a id="process-creation"></a>

- [Process creation](topics/03-process-and-thread-lifecycles-images-and-notifications/process-creation.md)

<a id="service-startup"></a>

- [Service startup](topics/03-process-and-thread-lifecycles-images-and-notifications/service-startup.md)

<a id="thread"></a>

- [Thread](topics/03-process-and-thread-lifecycles-images-and-notifications/thread.md)

<a id="peb"></a>

- [PEB](topics/03-process-and-thread-lifecycles-images-and-notifications/peb.md)

<a id="teb"></a>

- [TEB](topics/03-process-and-thread-lifecycles-images-and-notifications/teb.md)

<a id="image-file-format"></a>

- [Image file format](topics/03-process-and-thread-lifecycles-images-and-notifications/image-file-format.md)

<a id="loaded-module-list"></a>

- [Loaded module list](topics/03-process-and-thread-lifecycles-images-and-notifications/loaded-module-list.md)

<a id="kernel-module-list"></a>

- [Kernel module list](topics/03-process-and-thread-lifecycles-images-and-notifications/kernel-module-list.md)

<a id="process-list"></a>

- [Process list](topics/03-process-and-thread-lifecycles-images-and-notifications/process-list.md)

<a id="job"></a>

- [Job](topics/03-process-and-thread-lifecycles-images-and-notifications/job.md)

<a id="idle-process"></a>

- [Idle process](topics/03-process-and-thread-lifecycles-images-and-notifications/idle-process.md)

<a id="system-process"></a>

- [System process](topics/03-process-and-thread-lifecycles-images-and-notifications/system-process.md)

<a id="process-rundown"></a>

- [Process rundown](topics/03-process-and-thread-lifecycles-images-and-notifications/process-rundown.md)

<a id="notification-callback"></a>

- [Notification callback](topics/03-process-and-thread-lifecycles-images-and-notifications/notification-callback.md)

<a id="process-callback"></a>

- [Process callback](topics/03-process-and-thread-lifecycles-images-and-notifications/process-callback.md)

<a id="thread-callback"></a>

- [Thread callback](topics/03-process-and-thread-lifecycles-images-and-notifications/thread-callback.md)

<a id="image-callback"></a>

- [Image callback](topics/03-process-and-thread-lifecycles-images-and-notifications/image-callback.md)

[Field notes and listings](field-notes/03-process-and-thread-lifecycles-images-and-notifications.md)

[^nt-evidence-1]: `ntoskrnl.26200.8737.c`, `nt!NtCreateUserProcess` (line 1,866,944).

[^nt-evidence-2]: `ntoskrnl.26200.8737.c`, `nt!PsGetNextProcessThread` (line 1,466,102).

[^nt-evidence-3]: `ntoskrnl.26200.8737.c`, `nt!PsCallImageNotifyRoutines` (line 1,507,356). See also `ntoskrnl.exe.26300.10075.c`, `nt!PsCallImageNotifyRoutines` (lines 1,500,500–1,500,569).

[^etw-image]: Microsoft Learn, [Image class](https://learn.microsoft.com/en-us/windows/win32/etw/image), [Image_Load payload](https://learn.microsoft.com/en-us/windows/win32/etw/image-load), [process events](https://learn.microsoft.com/en-us/windows/win32/etw/process-typegroup1), and [EVENT_HEADER](https://learn.microsoft.com/en-us/windows/win32/api/evntcons/ns-evntcons-event_header).
