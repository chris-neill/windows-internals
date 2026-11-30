# Advancing the current IRP stack location

[Field notes — Device Stacks and the Life of an I/O Request](../06-device-stacks-and-the-life-of-an-io-request.md)

Watch `CurrentLocation`, `CurrentStackLocation` and the device object written into the selected slot. The power branch in this historical listing has its own dispatch path.

```
{
    PIO_STACK_LOCATION irpSp;
    PDRIVER_OBJECT driverObject;

    Irp->CurrentLocation--;

    if (Irp->CurrentLocation <= 0) {
        KiBugCheck3( NO_MORE_IRP_STACK_LOCATIONS, (ULONG_PTR) Irp, 0, 0 );
    }

    irpSp = IoGetNextIrpStackLocation( Irp );
    Irp->Tail.Overlay.CurrentStackLocation = irpSp;
    irpSp->DeviceObject = DeviceObject;

    if ((irpSp->MajorFunction == IRP_MJ_POWER) &&
        ((irpSp->MinorFunction == IRP_MN_SET_POWER) ||
         (irpSp->MinorFunction == IRP_MN_QUERY_POWER))) {

        return IopPoHandleIrp(Irp);
    }

    driverObject = DeviceObject->DriverObject;
    return driverObject->MajorFunction[irpSp->MajorFunction](DeviceObject, Irp);
}
```

[Chapter discussion — IRP dispatch](../../topics/06-device-stacks-and-the-life-of-an-io-request/irp-dispatch.md)

**Build and component scope.** The I/O Manager supplies routing and completion machinery. A device-specific result or the behavior of an individual driver requires its own implementation or request trace.
