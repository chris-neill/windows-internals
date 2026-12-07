# Reading a volume allocation bitmap

[File Objects, Volume Mounts, Caching, and Oplocks](../../07-file-objects-volume-mounts-caching-and-oplocks.md)

A caller issues `FSCTL_GET_VOLUME_BITMAP` against a volume handle to ask which clusters are allocated. The input `STARTING_LCN_INPUT_BUFFER.StartingLcn` selects a starting logical cluster number (LCN). The file system can round that request down. Bit zero of the returned bitmap describes `VOLUME_BITMAP_BUFFER.StartingLcn`, so use the **returned** LCN as the base when decoding the bits.

Microsoft’s example requests LCN `0xA007` and gets a bitmap starting at `0xA000`. The requested cluster is bit 7 of the first byte. A set bit means the cluster was allocated when sampled. Determining which file owns it requires a file-to-volume mapping. For a partial response, use the number of bitmap bytes actually returned to determine which bits you can inspect. Allocation may change between calls. [Control code](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ni-winioctl-fsctl_get_volume_bitmap) · [Returned bitmap layout and example](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ns-winioctl-volume_bitmap_buffer)

In build 26300.10075, NTFS rounds the starting LCN down to a multiple of eight. The two lengths in a partial reply answer different questions. `BitmapSize` counts clusters from that rounded LCN to the end of the volume. The IRP’s `IoStatus.Information` counts bytes returned, including the 16-byte header. Subtract the header before decoding the payload, and stop at the smaller of the declared bit count and the bits that fit in those bytes.

**Pseudocode** · `Ntfs!NtfsGetVolumeBitmap`, `ntfs.sys.26300.10075.c`, lines 330,705–330,746

```text
if the next bitmap fragment exceeds the remaining buffer:
    copy only the bytes that fit and report STATUS_BUFFER_OVERFLOW
reply.StartingLcn = requested_lcn rounded down to a multiple of eight
reply.BitmapSize = volume_cluster_count - reply.StartingLcn
bytes_returned = 16 + ceiling(bits_copied / 8)
```

To follow an offset in a known file, start from the stream’s virtual cluster number (VCN). In the extent-returning path of `NtfsGetRetrievalPointers`, NTFS locates the run containing the requested VCN and returns the starting VCN of that run. Each extent then gives the *next* VCN and the current run’s LCN. The next VCN is an exclusive end. If another extent would exceed the output buffer, NTFS reports `STATUS_BUFFER_OVERFLOW` and the byte count for the completed entries. This lets a reader distinguish a partial run list from a file whose mapping ends at the last returned VCN.

**Pseudocode** · `Ntfs!NtfsGetRetrievalPointers`, `ntfs.sys.26300.10075.c`, lines 330,410–330,450

```text
locate the run containing the requested VCN
set StartingVcn to the start of that run
for each run:
    if the next entry would exceed capacity: report partial output
    append (run_start_vcn + run_length, run_lcn)
    increment ExtentCount
```

Kaspersky’s Lotus Wiper analysis distinguishes two operations on different objects. The sample issued `FSCTL_SET_ZERO_DATA` for a byte range in a file. Separately, it issued writes to physical drives. Successful completion of the file-system control establishes that the specified file range reads as zero. On NTFS, zeroing a range in a sparse or compressed file can release its allocated clusters. A subsequent volume bitmap can show that a cluster is free at the time of the query. Establishing what was written to its former sectors requires evidence from the disk I/O itself. [Lotus Wiper analysis](https://securelist.com/tr/lotus-wiper/119472/) · [FSCTL_SET_ZERO_DATA](https://learn.microsoft.com/en-us/windows-hardware/drivers/ifs/fsctl-set-zero-data)

HermeticWiper illustrates the distinction between disk damage and loss of a particular file. SentinelLabs found separate paths for corrupting the master boot record and processing partitions according to their file system. The NTFS path parsed the MFT. If a machine fails to boot and an image shows a damaged boot record, the state of a named file is still an open question. Use surviving file metadata to locate its data and examine those bytes. If the mapping is lost, a cluster allocation bit alone cannot identify which bytes belonged to that file. [SentinelLabs, *HermeticWiper*](https://www.sentinelone.com/labs/hermetic-wiper-ukraine-under-attack/)

A file-to-cluster mapping also has a time attached to it. F-Secure documented TDL3 variants that protected clusters against relocation and later variants that tracked the mapping as it changed. If a file’s extents were recorded before defragmentation and a cluster is still allocated afterward, the later bitmap establishes only that the cluster was in use when queried. To attribute its contents to the same file, use a mapping valid at the time of the read. [F-Secure, §VI.7.1](https://archive.f-secure.com/weblog/archives/The_Case_of_TDL3.pdf#page=33)

[How a snapshot tracks preserved blocks](reading-a-volume-snapshot.md)
