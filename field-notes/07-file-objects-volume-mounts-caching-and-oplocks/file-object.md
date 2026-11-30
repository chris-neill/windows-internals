# Selecting a device for an existing file object

[Field notes — File Objects, Volume Mounts, Caching, and Oplocks](../07-file-objects-volume-mounts-caching-and-oplocks.md)

The listing starts from an existing file object. Track the base device selected from its volume state, then the related device returned after the attachment or device-hint check.

```
  {
      PDEVICE_OBJECT deviceObject;
  
      if (FileObject->Vpb != NULL && FileObject->Vpb->DeviceObject != NULL) {

          deviceObject = FileObject->Vpb->DeviceObject;

      } else if (!(FileObject->Flags & FO_DIRECT_DEVICE_OPEN) &&
                 FileObject->DeviceObject->Vpb != NULL &&
                 FileObject->DeviceObject->Vpb->DeviceObject != NULL) {

              deviceObject = FileObject->DeviceObject->Vpb->DeviceObject;

      } else {

          deviceObject = FileObject->DeviceObject;
      }

      if (deviceObject->AttachedDevice != NULL) {
          if (FileObject->FileObjectExtension != NULL) {
              PIOP_FOEXT_DEVOBJHINT   devObjHint;
              PDEVICE_OBJECT          topDeviceObject;

              devObjHint = IopGetFileObjectExtension(FileObject, FoExtTypeDeviceObjectHint, NULL);
              if (devObjHint) {

                  topDeviceObject = devObjHint->TopDeviceObjectHint;

                  if (topDeviceObject != NULL &&
                      IopVerifyDeviceObjectOnStack(deviceObject, topDeviceObject, FALSE)) {

                      return topDeviceObject;
                  }
              }
          }

          deviceObject = IoGetAttachedDevice(deviceObject);
      }

      return deviceObject;
  }
```

[Chapter discussion — File object](../../topics/07-file-objects-volume-mounts-caching-and-oplocks/file-object.md)

**Build and component scope.** The kernel provides Cache Manager, file-system runtime and I/O routing support. NTFS on-disk allocation and file-system-specific state require the corresponding file-system evidence.
