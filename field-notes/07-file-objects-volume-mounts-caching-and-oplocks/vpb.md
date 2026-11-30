# A mounted-volume create

[Field notes — File Objects, Volume Mounts, Caching, and Oplocks](../07-file-objects-volume-mounts-caching-and-oplocks.md)

This is a schematic sequence for a mounted-volume open. The device chosen for the file-system create depends on the VPB association at lookup time. In the historical code, acquire and release of the VPB spin lock bracket access to shared VPB state.

```
I/O Manager receives an open/create request for an object residing on the physical device object (e.g., an open for "C:\dirl");
I/O Manager obtains a pointer to the VPB structure associated with the physical device object representing "C:";
I/O Manager checks the "Flags" field in the VPB to see if a mounted logical volume exists for the physical device object;
if (no mounted volume exists, i.e., VPB_MOUNTED is not set) {
  I/O Manager requests each of the file systems to check whether   they wish to perform a mount on the physical device object;
  One of the file system drivers performs a mount operation;
  As part of the "mount" process, the FSD will create a device object of type FILE_DEVICE_DISK_FILE_SYSTEM or the network equivalent;
  Now, the DeviceObject field in the VPB will point to the logical volume device object (this is done by the FSD that performs the mount);
  When some file system has returned STATUS_SUCCESS for a mount request, the I/O Manager will set the VPB_MOUNTED flag in the Flags field for the VPB;
}
```

[Chapter discussion — VPB](../../topics/07-file-objects-volume-mounts-caching-and-oplocks/vpb.md)

**Build and component scope.** The kernel provides Cache Manager, file-system runtime and I/O routing support. NTFS on-disk allocation and file-system-specific state require the corresponding file-system evidence.
