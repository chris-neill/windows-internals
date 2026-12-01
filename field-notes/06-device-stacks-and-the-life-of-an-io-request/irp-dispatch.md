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

The last line of the listing gives you an address to inspect in a dump. In the x64 Slingshot sample Kaspersky analyzed, the affected `null.sys` dispatch entries resolved inside the loaded `null.sys` image. The instructions at those addresses included jumps to code Kaspersky identified as part of Cahnadr. Start with the request’s major function, resolve the corresponding `DRIVER_OBJECT.MajorFunction` entry, then disassemble at that address and follow the branch. A module-range lookup alone would have attributed the entry address to `null.sys` without identifying the code that handled the request. [Slingshot analysis, p. 8](https://media.kasperskycontenthub.com/wp-content/uploads/sites/43/2018/03/09133534/The-Slingshot-APT_report_ENG_final.pdf#page=8)

[Chapter discussion — IRP dispatch](../../topics/06-device-stacks-and-the-life-of-an-io-request/irp-dispatch.md)

**Build and component scope.** The I/O Manager supplies routing and completion machinery. A device-specific result or the behavior of an individual driver requires its own implementation or request trace.
