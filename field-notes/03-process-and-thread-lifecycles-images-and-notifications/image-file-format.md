# PE headers in a raw file

[Field notes — Process and Thread Lifecycles, Images, and Notifications](../03-process-and-thread-lifecycles-images-and-notifications.md)

From the DOS header, use `e_lfanew` as a file offset to the PE signature. Read `NumberOfSections` and `SizeOfOptionalHeader` from the file header to locate and size the section table. In the optional header, the magic distinguishes PE32 from PE32+. The CLR runtime header, when present, is located through `IMAGE_DIRECTORY_ENTRY_COM_DESCRIPTOR`.

[Chapter discussion — Image file format](../../topics/03-process-and-thread-lifecycles-images-and-notifications/image-file-format.md)

**Build and component scope.** Kernel evidence covers process and thread objects, creation, notifications and rundown. Service controller state, application startup and the loader’s module lists also require user-mode evidence.
