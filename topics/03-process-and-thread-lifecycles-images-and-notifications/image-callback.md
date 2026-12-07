# Image callback

[Chapter 03 — Process and Thread Lifecycles, Images, and Notifications](../../03-process-and-thread-lifecycles-images-and-notifications.md)

A driver registers for [image](image-file-format.md) mappings with `PsSetLoadImageNotifyRoutine`. For a user image, the callback receives the target process ID and an `IMAGE_INFO` whose `ImageBase` and `ImageSize` describe the mapping. The optional `FullImageName` argument can be NULL. Initialization, successful completion of a loader operation, and execution of a particular routine each require separate evidence.[^sym-16]

For a driver image, Windows invokes the callback after mapping the image and before calling its entry point. Kaspersky’s 2018 Slingshot analysis describes both stages for `LiveKdD.sys`. Cahnadr received the image notification, but driver initialization subsequently failed with `STATUS_FAILED_DRIVER_ENTRY`. A trace that ends at the notification establishes when the image was mapped. To determine whether the driver initialized, follow the load through the entry-point return. [Image callback timing](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ntddk/nc-ntddk-pload_image_notify_routine) · [Slingshot analysis, p. 7](https://media.kasperskycontenthub.com/wp-content/uploads/sites/43/2018/03/09133534/The-Slingshot-APT_report_ENG_final.pdf#page=7)

On Windows 11 build 26200.8737, `PsCallImageNotifyRoutines` contains both image-load logging and a callback-block reference/dispatch path. A trace reporting a load and a driver's image-load callback can describe one mapping through different observation points. Count the mapping by process lifetime, image base and load time before treating those records as separate loads.[^nt-evidence-3]

Use the mapping base and size in `IMAGE_INFO` to locate the image in the reported address space. To investigate a driver unloading while notifications are active, follow the callback registration itself. Match the callback address passed to `PsRemoveLoadImageNotifyRoutine` with the address used at registration. In build 26200.8737 the matching registration is removed from the callback array, and the kernel waits for outstanding references to drain before freeing the callback block. A thread stopped in that rundown wait may be waiting for an invocation already in progress. Successful removal establishes that this registration has drained. [Pending I/O completions](../06-device-stacks-and-the-life-of-an-io-request/irp-completion.md) have a separate lifetime.[^image-removal]

[Microsoft Learn — Load-image notification arguments](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ntddk/nc-ntddk-pload_image_notify_routine)

A managed runtime can also obtain assembly bytes through a [read-only data mapping after an image mapping fails](../05-virtual-address-spaces-paging-and-memory-allocation/section-object.md#when-an-image-mapping-fails).

[^sym-16]: Implementation entry point — `nt!PsSetLoadImageNotifyRoutine`, line 1,164,385 in `ntoskrnl.26200.8737.c`. See also `ntoskrnl.exe.26300.10075.c`, `nt!PsSetLoadImageNotifyRoutine` (lines 1,190,395–1,190,398).

[^nt-evidence-3]: `ntoskrnl.26200.8737.c`, `nt!PsCallImageNotifyRoutines` (line 1,507,356). See also `ntoskrnl.exe.26300.10075.c`, `nt!PsCallImageNotifyRoutines` (lines 1,500,500–1,500,569).

[^image-removal]: Windows 11 x64 export, `nt!PsRemoveLoadImageNotifyRoutine`, line 1,837,540 in `ntoskrnl.26200.8737.c`. [Image-notification removal contract](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ntddk/nf-ntddk-psremoveloadimagenotifyroutine) See also `ntoskrnl.exe.26300.10075.c`, `nt!PsRemoveLoadImageNotifyRoutine` (lines 1,879,045–1,879,075).
