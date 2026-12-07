# IRP data buffering

[Chapter 06 — Device Stacks and the Life of an I/O Request](../../06-device-stacks-and-the-life-of-an-io-request.md)

For ordinary IRP-based reads and writes, the device object's buffering flags select the transfer mechanism. For an IOCTL, the low two bits of the control code select one of four methods. When examining a device-control [IRP](irp.md), decode that method before interpreting its pointers.[^sym-11]

For an `IRP_MJ_DEVICE_CONTROL` request, start at `Parameters.DeviceIoControl.IoControlCode` in the current stack location. Compare the whole value with the driver’s shared header. For a hypothetical statistics interface, take the definition `CTL_CODE(0x8000, 0x800, METHOD_BUFFERED, FILE_READ_ACCESS)`. Device type `0x8000` and function `0x800` identify the operation within this illustrative interface. The access field requires a handle opened for read access, while the method tells you where to find the buffers. In a real trace, the target driver’s interface definition supplies the meaning of its private function number. To establish what the driver returned, inspect the completion status, byte count and output.[^ioctl-definition]

For either direct method, the MDL describes the pages. If a worker thread needs to access them, its usable virtual address depends on the [MDL mapping state](../05-virtual-address-spaces-paging-and-memory-allocation/mdl-address-mapping.md).

| IOCTL method | First buffer (`lpInBuffer`) | Second buffer (`lpOutBuffer`) |
| --- | --- | --- |
| `METHOD_BUFFERED` | Input copied into `Irp->AssociatedIrp.SystemBuffer` | Output staged in the same system buffer and copied back on completion. Its allocation accommodates the larger of the two lengths. |
| `METHOD_IN_DIRECT` | Input copied into `SystemBuffer` | `Irp->MdlAddress` describes pages checked for read access. The driver can consume data from this buffer. |
| `METHOD_OUT_DIRECT` | Input copied into `SystemBuffer` | `Irp->MdlAddress` describes pages checked for write access. The driver can return data here. |
| `METHOD_NEITHER` | `Parameters.DeviceIoControl.Type3InputBuffer` in the current I/O stack location | `Irp->UserBuffer` in the IRP. Both are caller addresses supplied without I/O Manager validation or mapping. |

Suppose a buffered IOCTL takes a selector at the beginning of its input and the driver writes its reply at the beginning of `Irp->AssociatedIrp.SystemBuffer`. A dump taken after that write can still show the control code and `InputBufferLength` in the stack location. Recovering the overwritten selector requires a capture from before the write or a copy retained elsewhere.

For example, a direct-output query can carry a small selector in the system buffer and return a larger result through the [MDL](../05-virtual-address-spaces-paging-and-memory-allocation/mdl.md). The stack location records the first and second lengths in `InputBufferLength` and `OutputBufferLength`, respectively, even when the driver reads the second buffer for `METHOD_IN_DIRECT`.

![Buffered IOCTL data movement](../../img/method-buffered.svg)

![System buffer and MDL-backed second buffer for direct IOCTLs](../../img/method-direct.svg)

[Buffer descriptions for I/O control codes](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/buffer-descriptions-for-i-o-control-codes)

Queuing changes the lifetime question. A worker may run in a different process from the submitter. With METHOD_NEITHER, the original user pointers may no longer be meaningful there. The driver must establish suitable access and lifetime before deferring the work.[^source-2]

[^sym-11]: Implementation entry point — `nt!IoBuildDeviceIoControlRequest`, line 122,456 in `ntoskrnl.26200.8737.c`.

[^ioctl-definition]: The statistics query above is illustrative. The user-mode device-control service enters `nt!NtDeviceIoControlFile`, line 1,425,636 in `ntoskrnl.26200.8737.c`. [Defining I/O control codes](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/defining-i-o-control-codes)

[^source-2]: David Probert, *I/O Architecture* and *Common Coding Errors*.
