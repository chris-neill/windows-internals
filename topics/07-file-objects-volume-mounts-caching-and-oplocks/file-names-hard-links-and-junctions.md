# File names, hard links and junctions

[Chapter 07 — File Objects, Volume Mounts, Caching, and Oplocks](../../07-file-objects-volume-mounts-caching-and-oplocks.md)

After Object Manager lookup reaches a volume, the file system interprets the rest of the pathname. On NTFS, two directory entries on the same volume can be hard links to one file. Opening each name separately can produce two `FILE_OBJECT` instances with separate per-open state. To test whether both opens reached the same underlying file, compare the volume identity and file ID from the two live opens. The path strings tell you which names were used. The file-object pointers tell you which open instances you are examining. [Hard links and junctions](https://learn.microsoft.com/en-us/windows/win32/fileio/hard-links-and-junctions) · [File identity information](https://learn.microsoft.com/en-us/windows/win32/api/winbase/ns-winbase-file_id_info)

A directory junction changes how traversal proceeds. Its reparse data identifies a target directory, which can reside on another local volume. A path that passes through the junction can therefore start on one volume and open a file on another. To attribute that change of route, look for the reparse tag and target on the traversed directory and the volume of the final open. A final file ID alone cannot reconstruct the path taken. Other reparse tags have other meanings. For the kernel-side validation of a reparse buffer, see `nt!FsRtlValidateReparsePointBuffer`; the file system or filter handling the tag supplies its semantics. [Reparse points](https://learn.microsoft.com/en-us/windows/win32/fileio/reparse-points)[^reparse-buffer]

[How a cloud placeholder supplies a missing range](cloud-files-hydration.md)

[^reparse-buffer]: Windows 11 x64 build 26200.8737, `nt!FsRtlValidateReparsePointBuffer` (line 510,099) in `ntoskrnl.26200.8737.c`.
