# File Objects, Volume Mounts, Caching, and Oplocks

[Contents](README.md)

A file object represents an open instance. Independent opens of the same stream can have distinct file objects, while duplicated handles refer to the same one. The file system connects open-specific state to its stream and volume structures. That distinction helps explain how callers can share cached data while maintaining different open state.

### When a second open arrives

A client holds an oplock and a second client asks to open the same file for writing. There are two requests to keep track of. The holder has an outstanding oplock request. Its completion can carry a break notification and tell the holder which caching rights remain. The second client has a create request. Its completion status tells you whether the open succeeded. If the break requires acknowledgment, the interval between the two completions can include time spent waiting for the holder. The [two-open example](topics/07-file-objects-volume-mounts-caching-and-oplocks/oplocks.md) shows which access masks, caching rights and statuses to compare.

## In this chapter

<a id="file-system"></a>

- [File system](topics/07-file-objects-volume-mounts-caching-and-oplocks/file-system.md)

<a id="file-names-hard-links-and-junctions"></a>

- [File names, hard links and junctions](topics/07-file-objects-volume-mounts-caching-and-oplocks/file-names-hard-links-and-junctions.md)

<a id="file-object"></a>

- [File object](topics/07-file-objects-volume-mounts-caching-and-oplocks/file-object.md)

<a id="vpb"></a>

- [VPB](topics/07-file-objects-volume-mounts-caching-and-oplocks/vpb.md)

<a id="file-system-filter"></a>

- [File system filter](topics/07-file-objects-volume-mounts-caching-and-oplocks/file-system-filter.md)

<a id="system-cache"></a>

- [System cache](topics/07-file-objects-volume-mounts-caching-and-oplocks/system-cache.md)

<a id="directory-change-notifications"></a>

- [Directory change notifications](topics/07-file-objects-volume-mounts-caching-and-oplocks/directory-change-notifications.md)

<a id="sharing-and-byte-range-locks"></a>

- [Sharing and byte-range locks](topics/07-file-objects-volume-mounts-caching-and-oplocks/sharing-and-byte-range-locks.md)

<a id="oplocks"></a>

- [Oplocks](topics/07-file-objects-volume-mounts-caching-and-oplocks/oplocks.md)

<a id="where-the-file-system-retries-a-blocked-create"></a>

- [Where the file system retries a blocked create](topics/07-file-objects-volume-mounts-caching-and-oplocks/where-the-file-system-retries-a-blocked-create.md)

<a id="when-the-holder-does-not-acknowledge"></a>

- [When the holder does not acknowledge](topics/07-file-objects-volume-mounts-caching-and-oplocks/when-the-holder-does-not-acknowledge.md)

[Field notes and listings](field-notes/07-file-objects-volume-mounts-caching-and-oplocks.md)

<a id="volume-allocation-bitmap"></a>

- [Reading a volume allocation bitmap](topics/07-file-objects-volume-mounts-caching-and-oplocks/volume-allocation-bitmap.md)

<a id="reading-a-volume-snapshot"></a>

- [Reading a volume snapshot](topics/07-file-objects-volume-mounts-caching-and-oplocks/reading-a-volume-snapshot.md)

<a id="cloud-files-hydration"></a>

- [Following a read through Cloud Files hydration](topics/07-file-objects-volume-mounts-caching-and-oplocks/cloud-files-hydration.md)
