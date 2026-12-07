# Following an RH oplock across two opens

[Field notes — File Objects, Volume Mounts, Caching, and Oplocks](../07-file-objects-volume-mounts-caching-and-oplocks.md)

In this experiment the main thread opens an existing local file with `GENERIC_WRITE` and `FILE_FLAG_OVERLAPPED`. It uses that handle to request read and handle caching (RH) with `FSCTL_REQUEST_OPLOCK`. A worker thread calls `CreateFileW` on the same path with `FILE_WRITE_DATA`. Keep the desired access and share mode for each open in the record of the run. They affect whether the second request conflicts with the grant.

The holder supplies an `OVERLAPPED` with its own event to `DeviceIoControl`. For this control code, a return of `FALSE` with `ERROR_IO_PENDING` means the oplock was granted. The outstanding request is how the holder learns of a subsequent break. When its event signals, inspect the completion and the `REQUEST_OPLOCK_OUTPUT_BUFFER`. Its `OriginalOplockLevel` and `NewOplockLevel` describe the change in caching rights. Its `Flags` indicate whether the holder must acknowledge the break. [FSCTL_REQUEST_OPLOCK](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ni-winioctl-fsctl_request_oplock)

Record the worker’s `CreateFileW` return separately. A valid handle establishes that the worker obtained the open. On `INVALID_HANDLE_VALUE`, capture `GetLastError` on the worker thread. The holder’s signaled event alone leaves the outcome of that open unresolved.

Microsoft documents two possible results for the sharing conflict in this experiment. Closing the incompatible handle removes its share restriction and lets the file system reconsider the open. Acknowledging the RH break while keeping that handle open leaves the conflict in place, and the worker can receive `ERROR_SHARING_VIOLATION`. Record which response the holder made. An acknowledgment by itself tells you only that the holder answered the break. [Read-Handle oplock semantics](https://learn.microsoft.com/en-us/windows/win32/fileio/types-of-opportunistic-locks)

- [ ] **TODO** Add a captured run showing both share modes, the granted and broken levels, the holder’s response, and the worker’s result. To identify an internal create retry, follow the original IRP on the file-system worker as described in [Where the file system retries a blocked create](../../topics/07-file-objects-volume-mounts-caching-and-oplocks/where-the-file-system-retries-a-blocked-create.md).
