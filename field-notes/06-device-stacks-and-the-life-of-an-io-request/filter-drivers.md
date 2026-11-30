# Attaching a device under the I/O database lock

[Field notes — Device Stacks and the Life of an I/O Request](../06-device-stacks-and-the-life-of-an-io-request.md)

In the historical listing, `deviceObject` is the former top of the target stack. Watch where the routine stores that object for the caller and where it writes each direction of the attachment link.

```
{
    PDEVICE_OBJECT deviceObject;
    PDEVOBJ_EXTENSION sourceExtension;
    KIRQL irql;

    sourceExtension = SourceDevice->DeviceObjectExtension;
    irql = KeAcquireQueuedSpinLock( LockQueueIoDatabaseLock );

    deviceObject = IoGetAttachedDevice( TargetDevice );

    if ((deviceObject->Flags & DO_DEVICE_INITIALIZING ||
        deviceObject->DeviceObjectExtension->ExtensionFlags &
        (DOE_UNLOAD_PENDING | DOE_DELETE_PENDING | DOE_REMOVE_PENDING | DOE_REMOVE_PROCESSED)) ||
        ((USHORT) deviceObject->StackSize >= (USHORT) MAXCHAR - 2)) {

        deviceObject = (PDEVICE_OBJECT) NULL;

        if (AttachedToDeviceObject) {
            *AttachedToDeviceObject = NULL;
        }

    } else {

        if (AttachedToDeviceObject) {
            *AttachedToDeviceObject = deviceObject;
        }

        SourceDevice->StackSize = (UCHAR) (deviceObject->StackSize + 1);
        SourceDevice->AlignmentRequirement = deviceObject->AlignmentRequirement;
        SourceDevice->SectorSize = deviceObject->SectorSize;

        if (deviceObject->DeviceObjectExtension->ExtensionFlags & DOE_START_PENDING)  {
            SourceDevice->DeviceObjectExtension->ExtensionFlags |= DOE_START_PENDING;
        }

        InterlockedExchangePointer(&deviceObject->AttachedDevice, SourceDevice);
        deviceObject->Spare1++;

        sourceExtension->AttachedTo = deviceObject;
    }

    KeReleaseQueuedSpinLock( LockQueueIoDatabaseLock, irql );

    return deviceObject;
}
```

[Chapter discussion — Filter drivers](../../topics/06-device-stacks-and-the-life-of-an-io-request/filter-drivers.md)

**Build and component scope.** The I/O Manager supplies routing and completion machinery. A device-specific result or the behavior of an individual driver requires its own implementation or request trace.
