# Directory change notifications

[Chapter 07 — File Objects, Volume Mounts, Caching, and Oplocks](../../07-file-objects-volume-mounts-caching-and-oplocks.md)

Enumerating a directory asks which entries it contains. A change-notification request asks the file system to complete an outstanding request when a change matches the caller’s criteria. The two operations share the `IRP_MJ_DIRECTORY_CONTROL` major function. Inspect the minor function first. For `IRP_MN_NOTIFY_CHANGE_DIRECTORY`, the directory open, completion filter and subtree flag identify what the caller asked to watch.[^nagar-notify]

In *Windows NT File System Internals*, Rajeev Nagar follows a directory notification from the caller registering its interest to the file system reporting a change. The same distinction is visible in the Windows 11 support routines. `nt!FsRtlNotifyFullChangeDirectory` enters the registration path, while `nt!FsRtlNotifyFullReportChange` passes a changed name, filter match and action to the reporting path. A pending notify IRP shows an outstanding watch. To identify a change actually delivered to that caller, inspect the completion status and returned records. Cleanup of the directory open can also complete an outstanding watch.[^nagar-notify]

[^nagar-notify]: Nagar, *Windows NT File System Internals*, chapter 10, “Dispatch Routine: Directory Control” and “Dispatch Routine: Cleanup.” Windows 11 x64 export, `nt!FsRtlNotifyFullChangeDirectory` (line 1,690,573), `nt!FsRtlNotifyFullReportChange` (line 1,690,056) and `nt!FsRtlNotifyCleanup` (line 1,691,199) in `ntoskrnl.26200.8737.c`.
