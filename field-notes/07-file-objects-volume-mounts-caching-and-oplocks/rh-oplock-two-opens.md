# Following an RH oplock across two opens

[Field notes — File Objects, Volume Mounts, Caching, and Oplocks](../07-file-objects-volume-mounts-caching-and-oplocks.md)

In this experiment the main thread opens an existing local file with `GENERIC_WRITE` and `FILE_FLAG_OVERLAPPED`. It uses that handle to request read and handle caching (RH) with `FSCTL_REQUEST_OPLOCK`. A worker thread calls `CreateFileW` on the same path with `FILE_WRITE_DATA`. Keep the desired access and share mode for each open in the record of the run. They affect whether the second request conflicts with the grant.

The holder supplies an `OVERLAPPED` with its own event to `DeviceIoControl`. For this control code, a return of `FALSE` with `ERROR_IO_PENDING` means the oplock was granted. The outstanding request is how the holder learns of a subsequent break. When its event signals, inspect the completion and the `REQUEST_OPLOCK_OUTPUT_BUFFER`. Its `OriginalOplockLevel` and `NewOplockLevel` describe the change in caching rights. Its `Flags` indicate whether the holder must acknowledge the break. [FSCTL_REQUEST_OPLOCK](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ni-winioctl-fsctl_request_oplock)

Record the worker’s `CreateFileW` return separately. A valid handle establishes that the worker obtained the open. On `INVALID_HANDLE_VALUE`, capture `GetLastError` on the worker thread. The holder’s signaled event alone leaves the outcome of that open unresolved.

- [ ] **TODO** Add a captured run showing both share modes, the granted and broken levels, the holder’s response, and the worker’s result. To identify an internal create retry, follow the original IRP on the file-system worker as described in [Where the file system retries a blocked create](../../topics/07-file-objects-volume-mounts-caching-and-oplocks/where-the-file-system-retries-a-blocked-create.md).
