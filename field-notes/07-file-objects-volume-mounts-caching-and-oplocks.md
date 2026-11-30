# Field notes — File Objects, Volume Mounts, Caching, and Oplocks

[Read the chapter](../07-file-objects-volume-mounts-caching-and-oplocks.md)

**Build and component scope.** The kernel provides Cache Manager, file-system runtime and I/O routing support. NTFS on-disk allocation and file-system-specific state require the corresponding file-system evidence.

## Field notes

<a id="file-object"></a>

- [Selecting a device for an existing file object](07-file-objects-volume-mounts-caching-and-oplocks/file-object.md)

<a id="vpb"></a>

- [A mounted-volume create](07-file-objects-volume-mounts-caching-and-oplocks/vpb.md)

<a id="file-system-filter"></a>

- [Recursive I/O on a file-system stack](07-file-objects-volume-mounts-caching-and-oplocks/file-system-filter.md)

<a id="rh-oplock-two-opens"></a>

- [Following an RH oplock across two opens](07-file-objects-volume-mounts-caching-and-oplocks/rh-oplock-two-opens.md)

<a id="filter-context-lifetime"></a>

- [Reading pool counts for minifilter contexts](07-file-objects-volume-mounts-caching-and-oplocks/filter-context-lifetime.md)
