# File system

[Chapter 07 — File Objects, Volume Mounts, Caching, and Oplocks](../../07-file-objects-volume-mounts-caching-and-oplocks.md)

A local file-system driver exposes a control device for operations directed at the file system itself. When it mounts a volume, it creates a volume [device object](../06-device-stacks-and-the-life-of-an-io-request/device-object.md) for operations against that particular volume. Opening a file on a mounted volume reaches a different endpoint from a control request addressed to the file system as a whole.[^sym-1]

An NTFS directory index maps a filename to a file reference. Its record number identifies the base record in the master file table (MFT). A small data attribute can reside entirely in that record. For a nonresident stream, allocation metadata describes cluster runs. An attribute list can refer to extension records when the base record lacks room for all its attributes.

For a read from a nonresident stream, split the byte offset into a virtual cluster number within the stream and a displacement within that cluster. The run covering the virtual cluster determines the corresponding logical cluster on the volume, or identifies a sparse range. Directory lookup has its own representation. A small index fits in the index-root attribute. Larger indexes use index-allocation buffers and a bitmap that tracks their allocation. These steps explain why opening a pathname and reading an offset can touch different metadata for the same file.[^source-1]

Correlate the create target with the mounted volume, then distinguish the directory index used for lookup from the stream's allocation metadata. If the trace contains only a pathname and timestamp, it cannot identify the physical clusters accessed.

[Reading a volume allocation bitmap](volume-allocation-bitmap.md)

### Where NTFS gets standard file information

In build 26300.10075, `NtfsQueryStandardInfo` can fill the result from stream state already in memory. On another path it first looks up the attribute in the file record and updates the stream control block (SCB). If lookup misses, the tested attribute type matters. Type `0xA0` (index allocation) can continue to the fill routine without an SCB refresh. For the other types on this miss path NTFS records corruption and raises `STATUS_FILE_CORRUPT_ERROR`. A breakpoint on the fill routine identifies result construction. A breakpoint on `NtfsUpdateScbFromAttribute` during this query also shows that NTFS refreshed the SCB from attribute information. The lookup alone does not establish a physical disk read.

**Pseudocode** · `Ntfs!NtfsQueryStandardInfo`, `ntfs.sys.26300.10075.c`, lines 196,866–196,913. The attribute type is tested on a lookup miss.

```text
if the tested stream-state bit is clear:
    look up the stream attribute in the file record
    if found: update the SCB from the attribute
    else if attribute type differs from 0xA0: record corruption and raise
fill the standard-information result from the resulting state
```

[^sym-1]: Implementation entry point — `nt!IoRegisterFileSystem`, line 1,082,286 in `ntoskrnl.26200.8737.c`.

[^source-1]: David Probert, *NTFS*, “File Records” through “Mapping Pairs” and “Indexes”.
