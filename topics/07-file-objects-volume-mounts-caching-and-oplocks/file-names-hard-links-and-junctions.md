# File names, hard links and junctions

[Chapter 07 — File Objects, Volume Mounts, Caching, and Oplocks](../../07-file-objects-volume-mounts-caching-and-oplocks.md)

After Object Manager lookup reaches a volume, the file system interprets the rest of the pathname. On NTFS, two directory entries on the same volume can be hard links to one file. Opening each name separately can produce two `FILE_OBJECT` instances with separate per-open state. To test whether both opens reached the same underlying file, compare the volume identity and file ID from the two live opens. The path strings tell you which names were used. The file-object pointers tell you which open instances you are examining. [Hard links and junctions](https://learn.microsoft.com/en-us/windows/win32/fileio/hard-links-and-junctions) · [File identity information](https://learn.microsoft.com/en-us/windows/win32/api/winbase/ns-winbase-file_id_info)

A directory junction changes how traversal proceeds. Its reparse data identifies a target directory, which can reside on another local volume. A path that passes through the junction can therefore start on one volume and open a file on another. To attribute that change of route, look for the reparse tag and target on the traversed directory and the volume of the final open. A final file ID alone cannot reconstruct the path taken. Other reparse tags have other meanings. For the kernel-side validation of a reparse buffer, see `nt!FsRtlValidateReparsePointBuffer`; the file system or filter handling the tag supplies its semantics. [Reparse points](https://learn.microsoft.com/en-us/windows/win32/fileio/reparse-points)[^reparse-buffer]

## Resolving the remaining pathname

For a volume-rooted open, the file system starts at the volume root and looks up the remaining components. For an open relative to an existing directory handle, the directory file object supplies the starting point. The names used to reach that directory are already resolved. Components supplied below it still require lookup. Microsoft’s Fastfat sample shows both starting points in `FatCommonCreate`: the volume’s `Vcb->RootDcb` and the directory identified by `FileObject->RelatedFileObject`. [Fastfat create source](https://github.com/microsoft/Windows-driver-samples/blob/d49bb7d72f3651952b2b6e4ad28d14fe2247eb69/filesys/fastfat/create.c)

Suppose an application uses `GetFileAttributes` to check a directory, then opens a child by its full pathname. The attribute query describes the directory at the time of the query. The subsequent open receives a name and resolves that directory again. If a component now names a junction, reparse processing can redirect the remaining suffix. To identify the file actually opened, query the volume and file ID through the returned handle.

James Forshaw’s font-loading analysis gives a published example of the distinction. By the time an oplock signaled during Win32k’s initial check, the file system had already selected the font for that open. A later lookup of the name could select another font. [Forshaw, *A Shadow of our Former Self*](https://projectzero.google/2016/08/a-shadow-of-our-former-self.html)

## How a same-volume move uses both paths

Suppose a service calls `MoveFileW` to move `C:\work\old.txt` to `C:\work\new.txt`. Before the call, it checked that `work` was an ordinary directory. That observation describes what the name meant when the check ran. The source open must still resolve `work` to find `old.txt`. If the wrapper supplies an absolute native destination name to `NtSetInformationFile`, the I/O manager resolves `work` a second time to open the parent of `new.txt`. The diagram illustrates that form of a successful same-volume rename. The destination leaf can be absent because the helper opens its parent directory. Either open can independently encounter the [create retry described in the oplock discussion](where-the-file-system-retries-a-blocked-create.md).

```mermaid
sequenceDiagram
    participant W as MoveFileW
    participant IO as I/O manager
    participant FS as File system
    W->>IO: Open source pathname
    IO->>FS: IRP_MJ_CREATE for old.txt
    FS-->>IO: Source open succeeds
    IO-->>W: Handle to the resolved old.txt
    Note over W,IO: Source file identity is now fixed
    W->>IO: NtSetInformationFile with source handle and destination name
    IO->>FS: IRP_MJ_CREATE for parent of new.txt
    FS-->>IO: Opened destination directory
    IO->>FS: IRP_MJ_SET_INFORMATION on the source
    Note over IO,FS: ParentOfTarget identifies the directory to receive new.txt
    FS-->>IO: Rename result
    IO-->>W: Return status
```

Once the source open succeeds, its handle identifies the file for the rename. A later lookup of the destination parent can reach a different directory even if both path strings used the same parent spelling. For a service acting on a caller’s behalf, this matters at both ends: the resolved source determines whose file contents move, and the resolved parent determines where the service can place them using its access. In a trace, identify the source through its file object and the destination directory through `ParentOfTarget`. [Rename access requirements](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ntifs/ns-ntifs-_file_rename_information)

**Pseudocode** · `nt!NtSetInformationFile`, `ntoskrnl.26200.8737.c`, lines 399088–399127, after validation of the name length

```text
if destination.name starts with '\' or destination.rootDirectory is non-null:
    status = IopOpenLinkOrRenameTarget(out parentHandle, irp, destination, sourceFile)
    if status indicates failure:
        complete the set-information request with that status
        skip dispatch to the file system
```

The same test applies to `FileRenameInformation` and `FileLinkInformation`. A bare new name with a null root handle skips this helper. A supplied directory handle anchors a relative lookup and also takes the helper branch. In `nt!IopOpenLinkOrRenameTarget`, lines 1550241–1550275, a successful target-directory open and matching related device objects allow the helper to put the parent file object in the set-information stack location. A minifilter sees that object as `Parameters.SetFileInformation.ParentOfTarget`. When reading a trace, distinguish entry to the rename system call from dispatch of the rename IRP. A pending parent create falls between them. [Set file information processing](https://learn.microsoft.com/en-us/windows-hardware/drivers/ifs/set-file-information-processing) · [Minifilter set-information parameters](https://learn.microsoft.com/en-us/windows-hardware/drivers/ifs/flt-parameters-for-irp-mj-set-information)

[How a cloud placeholder supplies a missing range](cloud-files-hydration.md)

[^reparse-buffer]: Windows 11 x64 build 26200.8737, `nt!FsRtlValidateReparsePointBuffer` (line 510,099) in `ntoskrnl.26200.8737.c`.
