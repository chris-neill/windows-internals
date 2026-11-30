# VPB

[Chapter 07 — File Objects, Volume Mounts, Caching, and Oplocks](../../07-file-objects-volume-mounts-caching-and-oplocks.md)

The volume parameter block (VPB) connects the underlying volume device, `RealDevice`, to the mounted file-system endpoint, `DeviceObject`. A create directed at a mounted volume can use this association to reach the driver that understands its on-disk format. Mount and dismount can change the association, so interpret the device pointers and mount flags from the same snapshot.

In my second Texas Cyber Summit 2023 demonstration, the caller opens a named non-disk device. Which device receives the resulting create? The [namespace example](../02-the-object-manager-namespaces-and-handles/object-namespace.md) asks which object a name selects. In a trace of a successful open, three observations answer different parts of that question. [Texas Cyber Summit 2023, slides 27–37](https://github.com/chris-neill/txcyber2023/blob/3887e45b7bd7a567b01493cae1d9d54a33d6462e/slides/presentation.pdf#page=27)

| Observation | What it establishes |
| --- | --- |
| Named device reached during lookup, with the caller’s namespace context | Where parsing of the device path began for this open. |
| Returned handle resolved in the caller’s handle table | Which `FILE_OBJECT` represents the completed open. Its device and VPB fields describe the associations available at inspection time. |
| [Create dispatch](../06-device-stacks-and-the-life-of-an-io-request/irp-dispatch.md) correlated with that open, including the target `DEVICE_OBJECT` | Which device received the request at the observed layer. Additional dispatch records can show forwarding to lower layers. |

In the supplied x64 kernel, `nt!ObpLookupObjectName` and `nt!IopParseDevice` are entry points for following name lookup into device parsing (lines 1,404,413 and 1,406,414 of the C export). Given an existing file object, `nt!IoGetRelatedDeviceObject` instead helps explain the related device selected from its current associations (line 120,502). Reconstructing a past dispatch requires evidence from the request’s lifetime.[^kernel-build-1]

In the mount path, `IopMountVolume` checks VPB flags, can send a request down a candidate file-system stack, and can wait for completion before finishing mount bookkeeping. A frame inside this routine marks a mount attempt. Inspect the completed request and resulting VPB association to establish which file system claimed the volume.[^nt-evidence-1]

[A mounted-volume create](../../field-notes/07-file-objects-volume-mounts-caching-and-oplocks/vpb.md)

[^kernel-build-1]: Windows 11 x64 decompilation, `ntoskrnl.26200.8737.c`, `nt!IoGetBaseFileSystemDeviceObject` (line 119,891), `nt!IoGetRelatedDeviceObject` (line 120,502).

[^nt-evidence-1]: `ntoskrnl.26200.8737.c`, `nt!IopMountVolume` (line 1,716,099).
