# Reading a volume allocation bitmap

[File Objects, Volume Mounts, Caching, and Oplocks](../../07-file-objects-volume-mounts-caching-and-oplocks.md)

A caller issues `FSCTL_GET_VOLUME_BITMAP` against a volume handle to ask which clusters are allocated. The input `STARTING_LCN_INPUT_BUFFER.StartingLcn` selects a starting logical cluster number (LCN). The file system can round that request down. Bit zero of the returned bitmap describes `VOLUME_BITMAP_BUFFER.StartingLcn`, so use the **returned** LCN as the base when decoding the bits.

Microsoft’s example requests LCN `0xA007` and gets a bitmap starting at `0xA000`. The requested cluster is bit 7 of the first byte. A set bit means the cluster was allocated when sampled. Determining which file owns it requires a file-to-volume mapping. For a partial response, use the number of bitmap bytes actually returned to determine which bits you can inspect. Allocation may change between calls. [Control code](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ni-winioctl-fsctl_get_volume_bitmap) · [Returned bitmap layout and example](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ns-winioctl-volume_bitmap_buffer)
