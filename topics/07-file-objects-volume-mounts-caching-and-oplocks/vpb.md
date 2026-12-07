# VPB

[Chapter 07 — File Objects, Volume Mounts, Caching, and Oplocks](../../07-file-objects-volume-mounts-caching-and-oplocks.md)

The volume parameter block (VPB) connects the underlying volume device, `RealDevice`, to the mounted file-system endpoint, `DeviceObject`. A create directed at a mounted volume can use this association to reach the driver that understands its on-disk format. Mount and dismount can change the association, so interpret the device pointers and mount flags from the same snapshot.

In my second Texas Cyber Summit 2023 demonstration, the caller opens a named non-disk device. Which device receives the resulting create? The [namespace example](../02-the-object-manager-namespaces-and-handles/object-namespace.md) asks which object a name selects. In a trace of a successful open, three observations answer different parts of that question. [Texas Cyber Summit 2023, slides 27–37](https://github.com/chris-neill/txcyber2023/blob/3887e45b7bd7a567b01493cae1d9d54a33d6462e/slides/presentation.pdf#page=27)

| Observation | What it establishes |
| --- | --- |
| Named device reached during lookup, with the caller’s namespace context | Where parsing of the device path began for this open. |
| Returned handle resolved in the caller’s handle table | Which `FILE_OBJECT` represents the completed open. Its device and VPB fields describe the associations available at inspection time. |
| [Create dispatch](../06-device-stacks-and-the-life-of-an-io-request/irp-dispatch.md) correlated with that open, including the target `DEVICE_OBJECT` | Which device received the request at the observed layer. Additional dispatch records can show forwarding to lower layers. |

In the x64 export for build 26200.8737, `nt!ObpLookupObjectName` and `nt!IopParseDevice` are entry points for following name lookup into device parsing (lines 1,404,413 and 1,406,414 of the C export). Given an existing file object, `nt!IoGetRelatedDeviceObject` instead helps explain the related device selected from its current associations (line 120,502). Reconstructing a past dispatch requires evidence from the request’s lifetime.[^kernel-build-1]

In the mount path, `IopMountVolume` checks VPB flags, can send a request down a candidate file-system stack, and can wait for completion before finishing mount bookkeeping. A frame inside this routine marks a mount attempt. Inspect the completed request and resulting VPB association to establish which file system claimed the volume.[^nt-evidence-1]

## Which object supplies the VPB?

In build 26200.8737, one `nt!IopParseDevice` path checks the device being parsed for a VPB, verifies the mount, and takes the mounted device from the resulting VPB. A separate branch for a related file object can use that file object’s VPB. The distinction matters for relative opens: a volume association visible on an existing file object can enter device selection for a new request. The parse routine also consults the file object after create processing to reconcile VPB references. A VPB read at that later stage alone does not identify the original dispatch target.

**Pseudocode** · `nt!IopParseDevice`, `ntoskrnl.26200.8737.c`, lines 1,406,953–1,407,040. Within the related-file-object branch, after applicable security checks:

```text
vpb = relatedFileObject.Vpb
if vpb is present:
    reference vpb
if the parse options select this branch and vpb is present:
    selectedDevice = vpb.DeviceObject
```

## Reads and writes after the open

Once the caller has a handle, a later `ReadFile` or `WriteFile` on that handle starts with the existing file object. The original pathname is no longer needed. The I/O manager still has to select a device for this operation, and the file object’s VPB can supply the mounted device from which that selection begins.

On build 26200.8737, `nt!IopReadFile` calls `nt!IoGetRelatedDeviceObject` (line 1,424,897). The write path reaches `nt!IopWriteFile` from `nt!NtWriteFile`; its parameter helper contains the equivalent selection inline. The pseudocode below gives the common decision using the field names from the read-side helper. The write-side export assigns unrelated type names to the same layout.

**Pseudocode** · `nt!IoGetRelatedDeviceObject`, lines 120,502–120,544, and `nt!IopValidateAndGetWriteParameters`, lines 459,176–459,211 in `ntoskrnl.26200.8737.c`

```text
base = file.DeviceObject
if file.Vpb has a mounted device:
    base = file.Vpb.DeviceObject
else if this is not a direct device open and base.Vpb has a mounted device:
    base = base.Vpb.DeviceObject
target = resolve the applicable device in the attachment stack starting at base
```

The diagram follows a read or write on an existing handle after device selection. It shows where to look for evidence that the request reached the driver. The selection rules above and the branches below are reconstructed from my decompiler export for this build.

```mermaid
flowchart TD
    T["Resolved target device"] --> Q{"Fast I/O attempted?"}
    Q -->|Yes| F{"Read or write callback handled it?"}
    Q -->|No| I["IRP path"]
    F -->|No| I
    F -->|Yes| C["Return callback result"]
    I -->|IRP built and sent| D["Dispatch IRP_MJ_READ or IRP_MJ_WRITE"]
```

An eligible read or write can complete through the selected driver’s fast-I/O callback. On the IRP path, look for `IRP_MJ_READ` or `IRP_MJ_WRITE` and the device passed to dispatch. A create trace identifies the device that received the open. Establishing which device received a later read or write requires evidence from that operation. [IRP dispatch](../06-device-stacks-and-the-life-of-an-io-request/irp-dispatch.md)

[A mounted-volume create](../../field-notes/07-file-objects-volume-mounts-caching-and-oplocks/vpb.md)

[^kernel-build-1]: Windows 11 x64 decompilation, `ntoskrnl.26200.8737.c`, `nt!IoGetBaseFileSystemDeviceObject` (line 119,891), `nt!IoGetRelatedDeviceObject` (line 120,502). See also `ntoskrnl.exe.26300.10075.c`, `nt!IoGetBaseFileSystemDeviceObject` (lines 249,935–249,954), `nt!IoGetRelatedDeviceObject` (lines 250,606–250,649).

[^nt-evidence-1]: `ntoskrnl.26200.8737.c`, `nt!IopMountVolume` (line 1,716,099). See also `ntoskrnl.exe.26300.10075.c`, `nt!IopMountVolume` (lines 1,749,244–1,749,595).
