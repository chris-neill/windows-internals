# Unwinding and final delivery

[Field notes — Device Stacks and the Life of an I/O Request](../06-device-stacks-and-the-life-of-an-io-request.md)

In the unwind loop, follow the completion flags, callback and returned status together. The later branches handle associated requests, paging I/O and final notification differently. This listing illustrates an older implementation. The current-build counterpart is cited in the chapter.

```
{
    PIRP masterIrp;
    NTSTATUS status;
    PIO_STACK_LOCATION stackPointer;
    PIO_STACK_LOCATION bottomSp;
    PDEVICE_OBJECT deviceObject;
    PMDL mdl;
    PETHREAD thread;
    PFILE_OBJECT fileObject;
    KIRQL irql;
    PVOID saveAuxiliaryPointer = NULL;
    NTSTATUS errorStatus;
    UCHAR minorFunction;
    BOOLEAN notifyPower;
    UCHAR priorityBoost = PriorityBoost;

    if (Irp->CurrentLocation > (CCHAR) (Irp->StackCount + 1) || 
	Irp->Type != IO_TYPE_IRP) {

        KeBugCheckEx( MULTIPLE_IRP_COMPLETE_REQUESTS, (ULONG_PTR) Irp, __LINE__, 0, 0 );
    }


    stackPointer = IoGetCurrentIrpStackLocation(Irp);

    notifyPower = ((Irp->CurrentLocation <= (CCHAR)Irp->StackCount) &&
                   (stackPointer->MajorFunction == IRP_MJ_POWER));

    if (notifyPower) {

        PoDeviceReleaseIrp(Irp,
                           stackPointer->MinorFunction,
                           stackPointer->DeviceObject);
    }

    bottomSp = ((PIO_STACK_LOCATION) ((UCHAR *) (Irp) + sizeof( IRP )));

    if (bottomSp->Control & SL_ERROR_RETURNED) {
        errorStatus = (NTSTATUS)(ULONG_PTR)(bottomSp->Parameters.Others.Argument4);
    } else {
        errorStatus = STATUS_SUCCESS;
    }

    for (Irp->CurrentLocation++, Irp->Tail.Overlay.CurrentStackLocation++;
         Irp->CurrentLocation <= (CCHAR) (Irp->StackCount + 1);
         stackPointer++, Irp->CurrentLocation++, Irp->Tail.Overlay.CurrentStackLocation++) {

        Irp->PendingReturned = stackPointer->Control & SL_PENDING_RETURNED;

        if (!NT_SUCCESS(Irp->IoStatus.Status)) {

            if (Irp->IoStatus.Status != errorStatus) {
                errorStatus = Irp->IoStatus.Status;
                stackPointer->Control |= SL_ERROR_RETURNED;
                bottomSp->Parameters.Others.Argument4 = (PVOID)(ULONG_PTR)errorStatus;
                bottomSp->Control |= SL_ERROR_RETURNED;
            }
        }

        if ((NT_SUCCESS(Irp->IoStatus.Status) && stackPointer->Control & SL_INVOKE_ON_SUCCESS) ||
            (!NT_SUCCESS(Irp->IoStatus.Status) && stackPointer->Control & SL_INVOKE_ON_ERROR) ||
            (Irp->Cancel && stackPointer->Control & SL_INVOKE_ON_CANCEL)) {

            minorFunction = stackPointer->MinorFunction;
            ZeroIrpStackLocation( stackPointer );

            if (Irp->CurrentLocation == (CCHAR) (Irp->StackCount + 1)) {
                deviceObject = NULL;
            }
            else {
                deviceObject = IoGetCurrentIrpStackLocation(Irp)->DeviceObject;
            }

            if (notifyPower) {
                PoDeviceAcquireIrp(Irp, minorFunction, deviceObject);
            }

            status = stackPointer->CompletionRoutine(deviceObject, Irp, stackPointer->Context);

            if (status == STATUS_MORE_PROCESSING_REQUIRED) {
                return;
            }

            if (notifyPower) {

                PoDeviceReleaseIrp(Irp, minorFunction, deviceObject);
            }

        } else {
            if (Irp->PendingReturned && Irp->CurrentLocation <= Irp->StackCount) {
                IoMarkIrpPending( Irp );
            }
            ZeroIrpStackLocation( stackPointer );
        }

        IopEnsureBoost(Irp, priorityBoost);
    }

    if (Irp->Flags & IRP_ASSOCIATED_IRP) {
        ULONG count;

        masterIrp = Irp->AssociatedIrp.MasterIrp;
        IopFreeIrpAndMdls( Irp );
        count = InterlockedDecrement( &masterIrp->AssociatedIrp.IrpCount );

        if (count == 0) {
            IoCompleteRequest( masterIrp, priorityBoost );
        }

        return;
    }

    if ((Irp->IoStatus.Status == STATUS_REPARSE )  &&
        (Irp->IoStatus.Information > IO_REPARSE_TAG_RESERVED_RANGE)) {

        if (IopIsNameGraftTag( Irp->IoStatus.Information )) {

            saveAuxiliaryPointer = (PVOID) Irp->Tail.Overlay.AuxiliaryBuffer;
            Irp->Tail.Overlay.AuxiliaryBuffer = NULL;
        } else {

            Irp->IoStatus.Status = STATUS_IO_REPARSE_TAG_NOT_HANDLED;
        }
    }

    if (Irp->Tail.Overlay.AuxiliaryBuffer) {
        ExFreePool( Irp->Tail.Overlay.AuxiliaryBuffer );
        Irp->Tail.Overlay.AuxiliaryBuffer = NULL;
    }
    if (Irp->Flags & (IRP_PAGING_IO | IRP_CLOSE_OPERATION |IRP_SET_USER_EVENT)) {
        if (Irp->Flags & (IRP_SYNCHRONOUS_PAGING_IO | IRP_CLOSE_OPERATION |IRP_SET_USER_EVENT)) {
            ULONG flags;

            flags = Irp->Flags & (IRP_SYNCHRONOUS_PAGING_IO|IRP_PAGING_IO);
            *Irp->UserIosb = Irp->IoStatus;
            (VOID) KeSetEvent( Irp->UserEvent, priorityBoost, FALSE );
            if (flags) {
                if (IopIsReserveReadIrp(Irp)) {
                    IopFreeReserveIrp(Irp, priorityBoost);
                } else if (IopIsBackpocketIrp(Irp)) {
                    IopFreeBackpocketIrp(Irp, priorityBoost);
                } else {
                    IoFreeIrp( Irp );
                }
            }
        } else {

            thread = Irp->Tail.Overlay.Thread;
            KeInitializeApc( &Irp->Tail.Apc,
                             &thread->Tcb,
                             Irp->ApcEnvironment,
                             IopCompletePageWrite,
                             (PKRUNDOWN_ROUTINE) NULL,
                             (PKNORMAL_ROUTINE) NULL,
                             KernelMode,
                             (PVOID) NULL );
            (VOID) KeInsertQueueApc( &Irp->Tail.Apc,
                                     (PVOID) NULL,
                                     (PVOID) NULL,
                                     priorityBoost );
        }
        return;
    }

    if (Irp->MdlAddress != NULL) {

        mdl = Irp->MdlAddress;
        while (mdl != NULL) {
            MmUnlockPages( mdl );
            mdl = mdl->Next;
        }
    }

    if ( Irp->Flags & IRP_IN_FILE_OBJECT_LIST ) {
        ObDereferenceObject(Irp->Tail.Overlay.Thread);
    }

    if (Irp->Flags & IRP_DEFER_IO_COMPLETION && !Irp->PendingReturned) {

        if ((Irp->IoStatus.Status == STATUS_REPARSE )  &&
            IopIsNameGraftTag( Irp->IoStatus.Information )) {

            Irp->Tail.Overlay.AuxiliaryBuffer = saveAuxiliaryPointer;
        }

        return;
    }

    thread = Irp->Tail.Overlay.Thread;
    fileObject = Irp->Tail.Overlay.OriginalFileObject;

    if ((Irp->Flags & IRP_IN_FILE_OBJECT_LIST) &&
        IopCompleteIrpInFileObjectList(Irp, fileObject, priorityBoost) ) {

        return;
    }

    if (!Irp->Cancel) {

        KeInitializeApc( &Irp->Tail.Apc,
                         &thread->Tcb,
                         Irp->ApcEnvironment,
                         IopCompleteRequest,
                         IopAbortRequest,
                         (PKNORMAL_ROUTINE) NULL,
                         KernelMode,
                         (PVOID) NULL );

        (VOID) KeInsertQueueApc( &Irp->Tail.Apc,
                                 fileObject,
                                 (PVOID) saveAuxiliaryPointer,
                                 priorityBoost );
    } else {

        irql = KeAcquireQueuedSpinLock( LockQueueIoCompletionLock );

        thread = Irp->Tail.Overlay.Thread;

        if (thread) {

            KeInitializeApc( &Irp->Tail.Apc,
                             &thread->Tcb,
                             Irp->ApcEnvironment,
                             IopCompleteRequest,
                             IopAbortRequest,
                             (PKNORMAL_ROUTINE) NULL,
                             KernelMode,
                             (PVOID) NULL );

            (VOID) KeInsertQueueApc( &Irp->Tail.Apc,
                                     fileObject,
                                     (PVOID) saveAuxiliaryPointer,
                                     priorityBoost );

            KeReleaseQueuedSpinLock( LockQueueIoCompletionLock, irql );

        } else {

            KeReleaseQueuedSpinLock( LockQueueIoCompletionLock, irql );

            IopDropIrp( Irp, fileObject );

        }
    }
}
```

[Chapter discussion — IRP completion](../../topics/06-device-stacks-and-the-life-of-an-io-request/irp-completion.md)

**Build and component scope.** The I/O Manager supplies routing and completion machinery. A device-specific result or the behavior of an individual driver requires its own implementation or request trace.
