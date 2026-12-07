# Directory change notifications

[Chapter 07 — File Objects, Volume Mounts, Caching, and Oplocks](../../07-file-objects-volume-mounts-caching-and-oplocks.md)

Enumerating a directory asks which entries it contains. A change-notification request asks the file system to complete an outstanding request when a change matches the caller’s criteria. The two operations share the `IRP_MJ_DIRECTORY_CONTROL` major function. Inspect the minor function first. For `IRP_MN_NOTIFY_CHANGE_DIRECTORY`, the directory open, completion filter and subtree flag identify what the caller asked to watch.[^nagar-notify]

In *Windows NT File System Internals*, Rajeev Nagar follows a directory notification from the caller registering its interest to the file system reporting a change. The same distinction is visible in the Windows 11 support routines. `nt!FsRtlNotifyFullChangeDirectory` enters the registration path, while `nt!FsRtlNotifyFullReportChange` passes a changed name, filter match and action to the reporting path. A pending notify IRP shows an outstanding watch. To identify a change actually delivered to that caller, inspect the completion status and returned records. Cleanup of the directory open can also complete an outstanding watch.[^nagar-notify]

The NTFS registration path in build 26300.10075 gives a more specific breakpoint. In `NtfsCommonDirectoryControl`, minor function 1 selects a query path. Minor functions 2 and 3 can reach `NtfsNotifyChangeDirectory` after validation of the open. That routine passes the notify IRP, subtree choice, and completion filter to a registration helper. A breakpoint only on `FsRtlNotifyFullChangeDirectory` can therefore miss the NTFS registration.

**Pseudocode** · `Ntfs!NtfsCommonDirectoryControl / Ntfs!NtfsNotifyChangeDirectory`, `ntfs.sys.26300.10075.c`, lines 267,805–267,839 and 267,936–267,985

```text
for an eligible directory open:
    a query selects a directory enumeration routine
    a notify request enters NtfsNotifyChangeDirectory
    on the accepted registration paths, pass the watch to
        FsRtlNotifyFilterChangeDirectory or FsRtlNotifyFilterChangeDirectoryLite
```

The registration and cleanup paths share a flag in the open context. After registering the watch, `NtfsNotifyChangeDirectory` sets the flag if this open was newly counted. During cleanup, `NtfsCommonCleanup` tests the flag, passes the open context to `FsRtlNotifyCleanup` with the corresponding notify list, clears the flag, and decrements the registration count. In a trace, that context links a watch to the open being cleaned up even when other handles are watching the same directory.

**Pseudocode** · `Ntfs!NtfsNotifyChangeDirectory` and `Ntfs!NtfsCommonCleanup`, `ntfs.sys.26300.10075.c`, lines 267,795–267,801, 267,829–267,842, and 251,013–251,028

```text
after registration, if this open was newly counted:
    set the registration flag on the open context
during cleanup, if the flag is set:
    clean up notifications for this context on its notify list
    clear the flag and decrement the corresponding count
```

### Where a directory entry went missing

During his investigation of Sony XCP, Mark Russinovich found a directory, files and registry keys that ordinary Windows enumeration omitted. For NTFS files, RootkitRevealer compared three observations: the names returned through the Windows API, file records in the master file table (MFT), and names in the parent directory’s on-disk index. An MFT record identifies the file; the directory index associates a name in that directory with a file reference. Record which of those views contained the name and when each was read. A file created or deleted between two passes can produce a discrepancy on a healthy volume. [Russinovich, *Inside Sony’s rootkit*](https://virusbulletin.com/virusbulletin/2005/12/inside-sony-s-rootkit/) · [RootkitRevealer, interpreting discrepancies](https://learn.microsoft.com/en-us/sysinternals/downloads/rootkit-revealer)

Stuxnet gives a specific point in the I/O path where an entry could disappear. ESET describes the legacy file-system filter `MRxNet.sys` filtering the entries returned by a directory query in an I/O completion routine. For an `IRP_MN_QUERY_DIRECTORY` trace, identify the directory open and the requested information class. Compare the returned names for that IRP at entry to the filter’s completion routine with the names passed back above the filter. An entry present at the first observation and absent at the second localizes the change to that interval. A downward dispatch trace alone gives the search parameters before the file system has produced the list. [ESET, *Stuxnet Under the Microscope*, §4.2.2](https://web-assets.esetstatic.com/wls/2017/12/Stuxnet_Under_the_Microscope-2.pdf#page=56)

### What survives in the volume change journal

A directory watch reports changes to a caller with an outstanding request. NTFS also maintains a volume-wide history when the USN change journal is active. Deleting a file can add a record carrying `USN_REASON_FILE_DELETE`. Earlier records for the same file can remain readable until NTFS trims the journal or the journal is deleted. [Change journal records](https://learn.microsoft.com/en-us/windows/win32/fileio/change-journal-records) · [Journal retention](https://learn.microsoft.com/en-us/windows/win32/fileio/creating-modifying-and-deleting-a-change-journal)

Kaspersky’s disassembly of Lotus Wiper shows why the target of a journal operation matters. The displayed routine first issues `FSCTL_CREATE_USN_JOURNAL` with what appear to be zero values for `MaximumSize` and `AllocationDelta`. It proceeds without testing the return value, so the listing leaves the resulting journal size unknown. The routine then queries the volume journal. If that query succeeds, it takes the returned journal ID and requests deletion of that journal on the same handle. The report places the routine around individual file deletions, but the delete request identifies the volume’s journal by ID. A trace of the request establishes an attempt to delete that journal. The completion status is needed to establish the outcome. [Lotus Wiper analysis, journal-control figure](https://securelist.com/tr/lotus-wiper/119472/) · [Journal deletion semantics](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ntifs/ni-ntifs-fsctl_delete_usn_journal)

[^nagar-notify]: Nagar, *Windows NT File System Internals*, chapter 10, “Dispatch Routine: Directory Control” and “Dispatch Routine: Cleanup.” Windows 11 x64 export, `nt!FsRtlNotifyFullChangeDirectory` (line 1,690,573), `nt!FsRtlNotifyFullReportChange` (line 1,690,056) and `nt!FsRtlNotifyCleanup` (line 1,691,199) in `ntoskrnl.26200.8737.c`.
