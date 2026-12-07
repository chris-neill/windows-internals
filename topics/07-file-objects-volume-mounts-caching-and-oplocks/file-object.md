# File object

[Chapter 07 — File Objects, Volume Mounts, Caching, and Oplocks](../../07-file-objects-volume-mounts-caching-and-oplocks.md)

During create processing, the [file system](file-system.md) associates a `FILE_OBJECT` with its stream and per-open state. The `SectionObjectPointer` member points to a `SECTION_OBJECT_POINTERS` structure shared for the stream. It connects the stream to its data [section](../05-virtual-address-spaces-paging-and-memory-allocation/section-object.md), image section, and shared cache map. The file object's `PrivateCacheMap` holds cache state for that open.[^sym-2]

A Windows Container Isolation Filter investigation shows why a handle count, a pool tag and a stack answer different lifetime questions. In a Windows Performance Recorder pool trace for `wcifs.sys` 10.0.26100.8972, the post-create path reached `wcifs!WcGetSetContextFileObject`. Both branches called `FLTMGR!FltAllocateContext`. The stream-context allocation carried tag `WCsc` and the file-context allocation carried `WCfc`. A separate close stack showed Filter Manager releasing a stream-handle context. That release accounts for state attached to the individual open. Each of the other context types has its own reference lifetime.

Pool counters showed outstanding allocations for the file and stream tags. Handle enumeration in the issue also showed File handles accumulating in the System process. The handle table identifies an owner, the pool counters measure outstanding allocations, and the sampled stacks locate allocation and teardown paths. Together they narrow the investigation. Identifying the exact reference left outstanding requires evidence about its acquisition and release. [Windows Containers issue 646, with allocation and close stacks](https://github.com/microsoft/Windows-Containers/issues/646)

RelatedFileObject supplies an existing open as the base for a relative name. When [dispatching](../06-device-stacks-and-the-life-of-an-io-request/irp-dispatch.md) later I/O, the [I/O Manager](../06-device-stacks-and-the-life-of-an-io-request/io-manager.md) also accounts for the mounted volume and attached devices. The historical device-selection path illustrates why simply reading FILE_OBJECT.DeviceObject can give an incomplete picture of the target stack.

![Per-open and per-stream cache state](../../img/fo_cache_struct.svg)

[Selecting a device for an existing file object](../../field-notes/07-file-objects-volume-mounts-caching-and-oplocks/file-object.md)

Byte-range locks give a concrete example of per-open cleanup. On the stream branch in `NtfsCommonCleanup`, NTFS checks for a lock table, obtains the requestor process from the cleanup IRP, and passes both the file object and that process to `FsRtlFastUnlockAll`. Seeing the routine on a stack therefore identifies the owner information used for the unlock. It does not imply that the stream has lost every other opener’s locks. See [Sharing and byte-range locks](sharing-and-byte-range-locks.md).

**Pseudocode** · `Ntfs!NtfsCommonCleanup`, `ntfs.sys.26300.10075.c`, lines 251,330–251,335

```text
if this stream has the tested node type and a lock table:
    owner_process = IoGetRequestorProcess(cleanup_irp)
    FsRtlFastUnlockAll(stream_locks, file_object, owner_process, null)
```

Closing the last handle to an open instance triggers cleanup. The file system can release state tied to the open's handles at that point. Outstanding I/O or another kernel reference may still keep the file object alive. Close processing comes when the remaining references are gone. In a trace, pair cleanup and close by file-object identity. Two independent opens of one pathname have separate lifetimes, while a duplicated handle contributes to the original open's handle count.[^source-3]

For two simultaneous opens, compare the `FILE_OBJECT` addresses first, then each object's `SectionObjectPointer`. Distinct opens can share one stream's cache state. On NTFS builds with suitable symbols, `FsContext` can identify the stream context and `FsContext2` the per-open context. [FILE_OBJECT members](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/ns-wdm-_file_object)

Two routines expose the stages of device selection. `IoGetBaseFileSystemDeviceObject` selects a device from the mount information or falls back to the file object's device. `IoGetRelatedDeviceObject` also considers attachments. If the file object supplies a device hint, the Windows 11 build 26200.8737 implementation walks the attachment chain to confirm the hinted device is reachable. Otherwise it follows the chain to the top. The file object's stored device, the mounted file-system device, and the selected I/O target can consequently be different addresses.[^kernel-build-1]

**Pseudocode** · `nt!IoGetRelatedDeviceObject`, `ntoskrnl.26200.8737.c`, lines 120,521–120,544

```text
device = device selected from the VPB or file object
if device.AttachedDevice exists:
    hint = device hint from the file-object extension, if present
    if hint exists and is reachable from device via AttachedDevice:
        return hint
    while device.AttachedDevice exists:
        device = device.AttachedDevice
return device
```

[^sym-2]: Implementation entry point — `nt!IopDeleteFile`, line 1,318,287 in `ntoskrnl.26200.8737.c`.

[^source-3]: *Windows NT File System Internals*, chapters 9–11; David Probert, *Object Manager*, “Object Methods”.

[^kernel-build-1]: Windows 11 x64 decompilation, `ntoskrnl.26200.8737.c`, `nt!IoGetBaseFileSystemDeviceObject` (line 119,891), `nt!IoGetRelatedDeviceObject` (line 120,502). See also `ntoskrnl.exe.26300.10075.c`, `nt!IoGetBaseFileSystemDeviceObject` (lines 249,935–249,954), `nt!IoGetRelatedDeviceObject` (lines 250,606–250,649).
