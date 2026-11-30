# Driver types

[Chapter 06 — Device Stacks and the Life of an I/O Request](../../06-device-stacks-and-the-life-of-an-io-request.md)

A bus driver enumerates devices and represents their connection to the bus. A function driver implements the device's primary behavior. [Filter drivers](filter-drivers.md) interpose above or below that function. The roles belong to a particular stack: one driver can act as a function driver for a controller while exposing child devices as a bus driver.

![Roles in a layered device stack](../../img/driver-types.svg)

Locate the PDO supplied by the bus and the function and filter device objects above it. Follow the attachment chain on this device instance to see the order in which the drivers receive the request.
