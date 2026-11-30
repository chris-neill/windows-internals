# I/O management

[Chapter 06 — Device Stacks and the Life of an I/O Request](../../06-device-stacks-and-the-life-of-an-io-request.md)

Two structures organize the path through the I/O system. The PnP device tree expresses parent–child relationships discovered through bus enumeration. A device stack expresses the drivers layered on a particular device. A debugger's device-tree view explains how hardware was found; a stack view explains which drivers can receive a particular request.[^sym-2]

![Paths into the I/O system](../../img/io-manage.svg)

Distinguish the initiating call's return from final completion. STATUS_PENDING can return while the device operation remains outstanding. The eventual I/O status block or completion notification supplies the result and transferred length.

An [I/O ring](io-rings.md) lets the caller submit several operations together and retrieve a separate result for each one.

[^sym-2]: Implementation entry point — `nt!NtReadFile`, line 1,324,643 in `ntoskrnl.26200.8737.c`.
