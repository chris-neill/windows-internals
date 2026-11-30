# Hardware device tree

[Chapter 06 — Device Stacks and the Life of an I/O Request](../../06-device-stacks-and-the-life-of-an-io-request.md)

A bus driver reports child [devices](device-object.md) to Plug and Play. For each enumerated child, Windows maintains a device node and selects drivers using the device's identification and configuration information. A child that is itself a bus can enumerate another level. This recursive relationship explains the tree shown in the hardware diagram.[^sym-4]

![From device discovery to a started stack](../../img/hw-driver-install.svg)

![Enumeration creates a device tree](../../img/hw-dev-tree.svg)

Use the devnode parent to find the enumerating bus. Follow attached device objects to find the drivers that receive I/O for this device.

[Following an enumerated USB device to its configured pipes](usb-configuration-and-pipes.md)

[^sym-4]: Implementation entry point — `nt!IoInvalidateDeviceRelations`, line 588,302 in `ntoskrnl.26200.8737.c`.
