# Device object

[Chapter 06 — Device Stacks and the Life of an I/O Request](../../06-device-stacks-and-the-life-of-an-io-request.md)

Drivers attach device [objects](io-manager-objects.md) to form a stack. Each layer has its own device extension and driver object, even when all layers serve the same hardware. Following the attachments reveals where a request can travel; following DriverObject reveals the [dispatch](irp-dispatch.md) routines that implement a given layer.[^sym-7]

In a dump, start with a `DEVICE_OBJECT *dev`. Follow `dev->AttachedDevice` to move up one layer or `dev->DeviceObjectExtension->AttachedTo` to move down one layer. The downward link lives in the I/O Manager’s device object extension. At each layer, `DriverObject` identifies the driver and `StackSize` gives the number of IRP stack locations needed to send a request to that device.

To reach the bottom of an attachment chain on Windows 11 build 26200.8737, `IoGetDeviceAttachmentBaseRef` takes the I/O attachment lock, follows downward links via `IopGetDeviceAttachmentBase`, and references the selected device before releasing the lock. The reference keeps the returned object alive. It does not freeze the rest of the stack. A later stack snapshot may therefore show different attachments around the same device.[^kernel-build-1]

## Which device received the IRP?

Drivers that attach their own filter device objects traditionally save the immediate lower device pointer in each filter device’s private extension. This convention appears in both device filters and legacy file-system filters that attach directly to mounted volumes. On success, `IoAttachDeviceToDeviceStack` returns the device that was at the top of the stack just before attachment. That device becomes the caller’s immediate lower neighbor, even if the caller named a device farther down the stack. With `IoAttachDeviceToDeviceStackSafe`, the caller supplies the address of its extension field and the I/O manager fills it during attachment. [IoAttachDeviceToDeviceStack](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/nf-wdm-ioattachdevicetodevicestack) · [IoAttachDeviceToDeviceStackSafe](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ntddk/nf-ntddk-ioattachdevicetodevicestacksafe)

The two downward pointers serve different readers. The I/O manager records the attachment in `dev->DeviceObjectExtension->AttachedTo`. The driver reads its private field when it forwards an IRP with `IoCallDriver`. The private field’s name and offset depend on the driver. The [filter attachment example](driver-layering.md) calls it `TargetDevice`. [IoCallDriver](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/nf-wdm-iocalldriver)

Microsoft’s SFilter sample shows the convention on a mounted file-system volume. In `SfAttachToMountedDevice`, the filter supplies its extension member `NLExtHeader.AttachedToDeviceObject` as the output of the attach operation. Its file-system-control dispatch routine uses that saved device as the argument to `IoCallDriver` when passing an IRP down. A Filter Manager minifilter has a different attachment model: its instance on a volume is managed by Filter Manager. [SFilter source listing](https://volcanohatred.github.io/2018/10/01/%E6%96%87%E4%BB%B6%E8%BF%87%E6%BB%A4%E9%A9%B1%E5%8A%A81/) · [Filter Manager concepts](https://learn.microsoft.com/en-us/windows-hardware/drivers/ifs/filter-manager-concepts)

Suppose filter A attaches to a volume, then filter B attaches above A. The solid arrows show the I/O manager’s downward attachment links. The dashed arrows follow one illustrative IRP after the I/O manager has selected B for dispatch. B forwards it to A using B’s saved lower device pointer. A completes this request locally.

```mermaid
flowchart TD
    B["Filter B device"]
    A["Filter A device"]
    V["File-system volume device"]
    D["IRP completed by A"]
    B -->|AttachedTo| A
    A -->|AttachedTo| V
    B -.->|IoCallDriver| A
    A -.->|IoCompleteRequest| D
```

In WinDbg, `!devstack` answers which devices were attached at the time of the snapshot. To establish where a particular IRP went, identify the target used by the forwarding routine for that request. If the two targets differ, the attachment listing alone cannot explain the route. A value in private memory that matches the lower device’s address is only a candidate until the driver’s type information or forwarding code identifies its role. [WinDbg device stack display](https://learn.microsoft.com/en-us/windows-hardware/drivers/debuggercmds/-devstack)

`DEVICE_OBJECT.Size` counts the device object and the driver-specified extension at `DeviceExtension`. The I/O manager’s opaque extension at `DeviceObjectExtension` is excluded. The size field alone establishes neither the layout of the driver’s private fields nor the validity of a pointer stored there. [DEVICE_OBJECT members](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/ns-wdm-_device_object)

## Where did the I/O path diverge?

A trace can show an unexpected dispatch routine even when the attachment list looks familiar. Compare the identities involved in the request. A dispatch-table hook changes which routine handles a major function for a given driver object. A driver-object swap changes which driver object the device references. A filter’s private forwarding target determines which device receives the *next* dispatch. These distinctions matter when two requests name the same file or reach the same device but execute different code. [IRP dispatch](irp-dispatch.md)

Eugene Rodionov and Aleksandr Matrosov illustrate the distinction in their TDL4 analysis. Figure 18 identifies both a changed device-to-driver association and a change involving the driver’s `StartIo` routine. `StartIo` and the major-function dispatch table are separate members of a driver object. A list of major-function addresses alone would leave part of that case unexplained. [The Evolution of TDL, §4 and figure 18](https://web-assets.esetstatic.com/wls/200x/white-papers/The_Evolution_of_TDL.pdf#page=27)

Bill Demirkapi’s Black Hat USA 2020 example concerns the device associated with an individual open. Slide 36 identifies the member as `FILE_OBJECT.DeviceObject`. In that example, inspecting the file object for the socket helps explain why I/O on that open reaches an unexpected device. [Demystifying Modern Windows Rootkits, slide 36](https://i.blackhat.com/USA-20/Wednesday/us-20-Demirkapi-Demystifying-Modern-Windows-Rootkits.pdf#page=36)

In my analysis of Windows 11 build 26200.8737, the same diagnostic question arises for the file object’s volume association. When the kernel uses `FILE_OBJECT.Vpb` to select a device, examining `FILE_OBJECT.DeviceObject` alone leaves that selection unexplained. This also applies to reads and writes issued on an existing handle. [Reads and writes after the open](../07-file-objects-volume-mounts-caching-and-oplocks/vpb.md#reads-and-writes-after-the-open)

My Texas Cyber Summit examples start one step earlier. Name lookup establishes which named object an open reaches. The volume parameter block (VPB) can participate in selecting the mounted file-system device that receives the create. By the time a driver chooses its forwarding target, those decisions have already been made for that dispatch. For an open followed in a trace, record the named object, the device that received the create, and the routine that handled it. Each answers a different question. [Object namespace](../02-the-object-manager-namespaces-and-handles/object-namespace.md) · [VPB and the Texas Cyber Summit demonstration](../07-file-objects-volume-mounts-caching-and-oplocks/vpb.md)

[^sym-7]: Implementation entry point — `nt!IoCreateDevice`, line 1,409,406 in `ntoskrnl.26200.8737.c`.

[^kernel-build-1]: Windows 11 x64 decompilation, `ntoskrnl.26200.8737.c`, `nt!IoGetDeviceAttachmentBaseRef` (line 321,059).
